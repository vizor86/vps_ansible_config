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

Если Ansible сообщает `Permission denied (publickey,password)`, проверьте вход командой `ssh <пользователь>@<адрес-vps>` с теми же значениями, что в `ansible_user` и `ansible_host`. Если вход под `root` запрещён, укажите в `ansible_user` пользователя, которому разрешён вход по SSH и доступ к sudo.

- Если SSH принимает пароль, добавьте `--ask-pass`. Параметр `--ask-become-pass` запрашивает пароль для sudo.
- Если вход работает с конкретным ключом, передайте тот же ключ Ansible через `--private-key ~/.ssh/<имя-ключа>`.
- При входе под `root` или при sudo без пароля уберите `--ask-become-pass`.

Клиентская ссылка содержит UUID. Передавайте её только получателю и храните рабочий inventory локально. В Git включён только `inventories/example.yml` с демонстрационными значениями.

s## Развёртывание OpenVPN

Для отдельного развёртывания OpenVPN на VPS с Debian или Ubuntu запустите из корня репозитория:

```sh
ansible-playbook -i inventories/4vps-nl.yml openvpn.yml
```

Для другого VPS передайте свой инвентарь с адресом `ansible_host` и пользователем SSH `ansible_user`. Для входа по паролю SSH добавьте `-k`. Если sudo на VPS запрашивает пароль, добавьте `--ask-become-pass`.

Плейбук устанавливает OpenVPN, включает IPv4-маршрутизацию и настраивает NAT. Если UFW активен, плейбук разрешает входящий трафик на порт OpenVPN и пересылку трафика из VPN-подсети. Если у провайдера есть отдельный файрвол, откройте в нём `1194/udp`. Чтобы сменить порт, передайте, например, `-e openvpn_port=1195`.

После запуска Ansible выведет путь к профилю на управляющей машине. Для инвентаря `4vps-nl.yml` это `openvpn-profiles/xray-client.ovpn`. Импортируйте файл в OpenVPN-клиент. Профиль содержит закрытый ключ и исключён из Git. Чтобы создать отдельный профиль для другого устройства, повторите запуск с `-e openvpn_client=laptop`.

Для проверки подключения поверх TCP добавьте `-e openvpn_transport=tcp -e openvpn_port=1194`. Это переключит существующую службу OpenVPN на `1194/tcp`. Если у провайдера есть файрвол, разрешите этот порт и заново импортируйте обновлённый профиль. Запуск без параметров транспорта вернёт OpenVPN на `1194/udp`.

## Блокировка российских ресурсов

Чтобы включить блокировку для VLESS, задайте `xray_block_ru: true` в разделе `all.vars` вашего inventory и запустите `xray-config.yml`. Xray блокирует домены в зонах `.ru`, `.su`, `.рф` и IP-адреса из категории `ru` в установленном `geoip.dat`.

Для сервисов в других доменных зонах перечислите имена без схемы и пути в `xray_block_ru_domains`. Правило охватывает указанное имя и его поддомены. В Shadowrocket задайте правила `DIRECT` для ресурсов, которые должны открываться через интернет-подключение устройства.

В профиле Shadowrocket `sr.conf` хосты `dev.local` и его поддомены идут напрямую. Xray отклоняет VLESS-запросы к этим именам независимо от настройки `xray_block_ru`. Для доступа к ним устройство должно разрешать их имена и иметь доступ к локальной сети.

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
