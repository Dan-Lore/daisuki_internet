# Сервер: один выходной VPS, фаза 1

Цель фазы 1 — один публичный узел с **VLESS + Reality**, фронтом **nginx stream** (SNI + graylist + fallback) по идеям [1022494](https://habr.com/ru/articles/1022494/) и базовой гигиеной из [1021160](https://habr.com/ru/articles/1021160/). Многоузловые схемы (`MY → F1 → F2`) описаны в [ROADMAP.md](ROADMAP.md), не на одной машине.

**Прод (текущая эксплуатация):** если на том же VPS уже работают **AmneziaWG 2.0** (телефоны) и **3x-ui / VLESS+Reality** (ПК), зафиксируйте порты, firewall и роли клиентов в [OPERATIONS_DUAL_STACK.md](OPERATIONS_DUAL_STACK.md). Далее по тексту — эталон **«чистого»** стека (nginx stream + xray) для новой установки или миграции.

## 1. Инвентарь (зафиксировать при деплое)

- Провайдер, регион деплоя (для внутреннего учёта; в публичных текстах репозитория геолокацию узла не фиксировать), тариф, публичные IPv4/IPv6.
- ОС (рекомендуется актуальный LTS Debian/Ubuntu), версия ядра.
- Hostname, часовой пояс (часто `UTC` для логов).
- Наличие панели (3X-UI и т.п.) — если используется, описать отдельно; ниже — «чистый» стек compose.

## 2. Логическая схема

```
Клиент --TLS443--> nginx stream (ssl_preread)
                         |-- SNI ожидаемый + не graylist --> xray (Reality), внутренний порт
                         |-- иначе --> fallback:443 (легитимный сайт)
```

Второй слой: внутри **xray** настроить Reality fallback на легитимный сайт (defence in depth, см. [1022494](https://habr.com/ru/articles/1022494/)).

## 3. Порты и firewall

| Назначение | Порт | Примечание |
|------------|------|-------------|
| SSH | 22/tcp | По возможности ограничить по IP; ключи только ED25519 |
| Публичный вход VPN | 443/tcp | Слушает **только** nginx stream |
| xray inbound | внутренний | Например `127.0.0.1:10000` или docker-сеть, **не** публиковать наружу |

IPv6: либо настроить зеркально, либо явно отключить на этапе MVP — зафиксировать решение.

## 4. Производительность

- Включить **BBR** ([1021160](https://habr.com/ru/articles/1021160/)): `net.core.default_qdisc=fq`, `net.ipv4.tcp_congestion_control=bbr` в `sysctl.d`, при необходимости лимиты буферов.
- Лимиты открытых файлов для nginx и xray (`LimitNOFILE` / `ulimit`).

## 5. Стек развёртывания (рекомендация: Docker Compose)

Сервисы:

1. **fallback** — nginx (или другой TLS-терминатор) с валидным сертификатом Let's Encrypt для «маскировочного» домена; отдаёт статику или простую заглушку.
2. **xray** — образ или бинарник с монтированием `config.json`.
3. **nginx_stream** — nginx с модулем stream: `ssl_preread`, `geo`/`map` для graylist, `proxy_pass` на xray или fallback.
4. **detector** (опционально) — скрипт на хосте или контейнер: читает access log stream + опционально pcap, обновляет `graylist.conf`, выполняет `nginx -s reload`.

Шаблоны конфигов можно положить в `infra/` (см. раздел в конце документа) — не включать секреты.

### 5.1. Ключевые фрагменты nginx stream

Идея из [1022494](https://habr.com/ru/articles/1022494/):

- `ssl_preread on` и извлечение `$ssl_preread_server_name`.
- `geo $suspicious` с `include` файла graylist (монтируется с хоста для reload без пересборки образа).
- `map` SNI → upstream xray; `map` suspicious + backend → финальный upstream.
- Логформат с полями: client IP, SNI, backend, `bytes_sent`/`bytes_received`, `session_time` (для детектора).

### 5.2. xray (инварианты)

- Inbound: VLESS, security **Reality**; `dest` / `serverNames` согласованы с публичным SNI и сертификатом реального сайта-донора.
- **Не** включать неаутентифицированный API на `0.0.0.0`.
- Хранить `privateKey`, shortIds, UUID вне git; права на файлы `0600`.

Конкретные поля `config.json` зависят от версии Xray — сверять с официальной документацией на момент установки.

## 6. Выдача клиенту

- Одна **VLESS**-ссылка или подписка (JSON/base64) для клиентов с поддержкой подписок.
- В подписке или сопроводительном README указать рекомендуемый **routing preset** (RU → direct) — согласовать с [ROUTING.md](ROUTING.md).
- Напоминание про уязвимость класса localhost SOCKS на стороне **клиентских** приложений ([1020080](https://habr.com/ru/articles/1020080/)) — в [USER_PLAYBOOK.md](USER_PLAYBOOK.md).

## 7. Наблюдаемость и логи

- Хранить **метаданные** (IP, SNI, длительность, объёмы), не payload TLS.
- Ротация логов (logrotate или драйвер Docker с лимитом размера).
- Алерты (Telegram-бот, почта) — опционально, как в [1022494](https://habr.com/ru/articles/1022494/).

## 8. Детектор зондов (поведенческий)

Принципы scoring (примерные веса — настраиваются):

- Короткая сессия + только handshake.
- Частые подключения с одного IP.
- Корреляция по времени сразу после легитимного клиента.
- Нетипичные TCP-параметры (если есть pcap).

Действие: добавить IP в graylist, **не** `iptables DROP` для зонда (чтобы не сигналить «здесь что-то прячут»).

## 9. Порядок первичного деплоя (чеклист)

1. Обновить систему, создать непривилегированного пользователя для деплоя (опционально).
2. Настроить firewall (22 ограниченно, 443 открыт).
3. Получить сертификаты для fallback-домена (ACME на отдельном HTTP :80 или DNS challenge — см. compose с `nginx-proxy` + companion в оригинальной статье).
4. Поднять xray с Reality, проверить локально `curl` через внутренний порт (с клиентского профиля).
5. Поднять nginx stream, проверить с внешней сети: правильный SNI → туннель; неправильный → fallback.
6. Включить detector в режиме «только лог» → затем авто-graylist.
7. Выдать пользователю ссылку/QR; прогнать тесты из [USER_PLAYBOOK.md](USER_PLAYBOOK.md).

## 10. Каталог `infra/` (опционально)

Рекомендуется добавить в репозиторий без секретов:

- `infra/docker-compose.yml` — сервисы `nginx_stream`, `fallback`, `xray`, опционально `detector`.
- `infra/nginx/stream.conf` — шаблон с плейсхолдерами.
- `infra/xray/config.json.example` — копировать в `config.json` на сервере.

Секреты: только через `.env` на сервере или секреты CI, **не** коммитить.

## Связанные документы

- [PROJECT_AUDIT.md](PROJECT_AUDIT.md) — последний аудит репозитория по правилам vpn-infra.
- [OPERATIONS_DUAL_STACK.md](OPERATIONS_DUAL_STACK.md) — два сервиса на одном VPS (AmneziaWG + 3x-ui).
- [ROUTING.md](ROUTING.md) — исходящий трафик с VPS.
- [THREAT_MODEL.md](THREAT_MODEL.md) — угрозы.
- [ROADMAP.md](ROADMAP.md) — фазы 2–4.
