# Аудит репозитория (по правилам [.cursor/rules/vpn-infra.mdc](../.cursor/rules/vpn-infra.mdc))

Дата: 2026-04-13. Цель — проверка согласованности документации, границ содержания и гигиены секретов.

## 1. Секреты и артефакты

| Проверка | Статус |
|----------|--------|
| `infra/xray/config.json`, `infra/certs/`, `.env`, `*.pem` в [.gitignore](../.gitignore) | OK |
| В репозитории только `config.json.example` без реальных ключей | OK |
| В документах нет хардкода UUID/ключей | OK (плейсхолдеры) |

## 2. Границы содержания (vpn-infra)

| Проверка | Статус |
|----------|--------|
| Нет инструкций по RE сторонних VPN-детекторов / обходу проверок приложений | OK |
| PoC [per-app-split-bypass-poc](https://github.com/runetfreedom/per-app-split-bypass-poc) упомянут как контекст угрозы ([THREAT_MODEL.md](THREAT_MODEL.md), [MOBILE_QUICKSTART.md](MOBILE_QUICKSTART.md)), не как руководство по атаке | OK |

## 3. Согласованность документов

| Тема | Замечание |
|------|-----------|
| «Чистый» стек ([SERVER.md](SERVER.md), [infra/](../infra/)) vs прод **AmneziaWG + 3x-ui** ([OPERATIONS_DUAL_STACK.md](OPERATIONS_DUAL_STACK.md)) | Оба пути явно разведены; путаница снижена ссылками в [SERVER.md](SERVER.md) и [USER_PLAYBOOK.md](USER_PLAYBOOK.md). |
| Маршрутизация RU / ACL | [ROUTING.md](ROUTING.md) согласован с пользовательскими [USER_PLAYBOOK.md](USER_PLAYBOOK.md) / [MOBILE_QUICKSTART.md](MOBILE_QUICKSTART.md). |
| Белые списки / TCP-freeze | [CENSORSHIP_CONTEXT.md](CENSORSHIP_CONTEXT.md) ↔ [ROADMAP.md](ROADMAP.md). |

## 4. Деидентификация геолокации в публичных текстах

Упоминания конкретной юрисдикции размещения узла в публичных текстах **убраны** из документации и описания правил; везде используется нейтральная формулировка «выходной VPS / выходной узел». Страну, ASN и договор с провайдером администратор ведёт **вне** этого репозитория (инвентарь, биллинг).

## 5. Зазоры и рекомендации

1. **`infra/docker-compose.yml`** описывает nginx stream + xray, **не** отражает установку 3x-ui и AmneziaWG — для прод-аудита опираться на [OPERATIONS_DUAL_STACK.md](OPERATIONS_DUAL_STACK.md) и фактический `ss` на сервере.
2. **Детектор graylist** из [SERVER.md](SERVER.md) в `infra/` не автоматизирован — приоритет по желанию; до появления скрипта вести graylist вручную.
3. **Периодически** сверять внешние ссылки Habr/issue на актуальность (версии Xray, обсуждения DPI).

## 6. Следующий аудит

Повторять после существенных изменений инфраструктуры или политики клиентов; минимальный чеклист — разделы 1–2 этого файла.
