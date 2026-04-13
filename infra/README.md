# Инфраструктура (шаблоны)

Скопируйте каталог `infra/` на сервер или используйте как репозиторий для CI.

## Перед запуском

1. Скопируйте `xray/config.json.example` → `xray/config.json`, подставьте UUID, Reality keys, shortIds.
2. Выпустите TLS-сертификаты для **fallback**-домена (отдельный FQDN) в `./certs/` (`fullchain.pem`, `privkey.pem`).
3. Отредактируйте `nginx/stream.conf`: SNI в `map`, при необходимости порт upstream xray.
4. Создайте пустой или заполненный `nginx/graylist.conf` (формат см. [docs/SERVER.md](../docs/SERVER.md)).
5. **Не** коммитьте `config.json` с секретами и каталог `certs/`.

## Запуск

```bash
cd infra
docker compose up -d
```

Полная процедура: [docs/SERVER.md](../docs/SERVER.md).
