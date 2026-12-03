# Xray на VPS через Ansible

Плейбуки устанавливают Xray на Linux-сервер с systemd и настраивают VLESS поверх TCP с TLS. Для TLS используется самоподписанный сертификат. После настройки плейбук выводит ссылку для первого клиента с SHA-256-отпечатком сертификата.

## Подготовка

На управляющей машине нужен Ansible. На VPS нужны SSH-доступ, Python 3, systemd, curl, OpenSSL, доступ к GitHub и возможность выполнять задачи с повышением привилегий. Для подключения клиентов откройте входящий TCP-порт 443.

```sh
cp inventories/example.yml inventories/local.yml
```

В `inventories/local.yml` укажите адрес VPS в `ansible_host`, пользователя SSH в `ansible_user`, имя для TLS-сертификата в `vless_sni` и новый UUID для каждого клиента в `UUIDs`. UUID можно сгенерировать командой `uuidgen`. Параметр `vless_remark` задаёт имя подключения в клиенте.

## Развёртывание

```sh
ansible-playbook -i inventories/local.yml xray-init.yml --ask-become-pass
ansible-playbook -i inventories/local.yml xray-config.yml --ask-become-pass
```

Первый плейбук устанавливает Xray через скрипт XTLS и создаёт сертификат при первичной установке. Второй применяет шаблон конфигурации и перезапускает службу при изменениях.

Клиентская ссылка содержит UUID. Передавайте её только получателю и храните рабочий inventory локально. В Git включён только `inventories/example.yml` с демонстрационными значениями.

## Блокировка российских ресурсов

Чтобы включить блокировку для VLESS, задайте `xray_block_ru: true` в разделе `all.vars` вашего inventory и запустите `xray-config.yml`. Xray блокирует домены в зонах `.ru`, `.su`, `.рф` и IP-адреса из категории `ru` в установленном `geoip.dat`.

Для сервисов в других доменных зонах перечислите имена без схемы и пути в `xray_block_ru_domains`. Правило охватывает указанное имя и его поддомены. В Shadowrocket задайте правила `DIRECT` для ресурсов, которые должны открываться через интернет-подключение устройства.

## Форматы ссылок

### Shadowrocket

```text
vless://<base64>?hpkp=<cert>&remarks=xray&tls=1&xtls=2
```

В `<base64>` передаётся строка `:<uuid>@<host>:<port>`, закодированная в Base64.

### Happ

```text
vless://<uuid>@<host>:<port>?pcs=<cert>&security=tls&encryption=none&echfq=none&headerType=none&fp=chrome&allowinsecure=0&type=tcp&flow=xtls-rprx-vision#xray
```
