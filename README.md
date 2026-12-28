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

## Развёртывание OpenVPN

Для отдельного развёртывания OpenVPN на VPS с Debian или Ubuntu запустите из корня репозитория:

```sh
ansible-playbook -i ~/.config/vps-ansible/4vps-nl.yml openvpn.yml \
  -e openvpn_output_dir="$HOME/.config/vps-ansible/openvpn-profiles"
```

Для другого VPS передайте свой инвентарь с адресом `ansible_host` и пользователем SSH `ansible_user`. Для входа по паролю SSH добавьте `-k`. Если sudo на VPS запрашивает пароль, добавьте `--ask-become-pass`.

Плейбук устанавливает OpenVPN, включает IPv4-маршрутизацию и настраивает NAT. Если UFW активен, плейбук разрешает входящий трафик на порт OpenVPN и пересылку трафика из VPN-подсети. Если у провайдера есть отдельный файрвол, откройте в нём `1194/udp`. Чтобы сменить порт, передайте, например, `-e openvpn_port=1195`.

После запуска Ansible выведет путь к профилю на управляющей машине. Для команды выше это `~/.config/vps-ansible/openvpn-profiles/xray-client.ovpn`. Импортируйте файл в OpenVPN-клиент. Профиль содержит закрытый ключ и исключён из Git. Чтобы создать отдельный профиль для другого устройства, повторите запуск с `-e openvpn_client=laptop`.

Для проверки подключения поверх TCP добавьте `-e openvpn_transport=tcp -e openvpn_port=1194`. Это переключит существующую службу OpenVPN на `1194/tcp`. Если у провайдера есть файрвол, разрешите этот порт и заново импортируйте обновлённый профиль. Запуск без параметров транспорта вернёт OpenVPN на `1194/udp`.

## Проверка OpenVPN с отдельной Ubuntu-машины

Укажите SSH-адрес Ubuntu-клиента вне России. Запятая после адреса обязательна для такого формата инвентаря.

```sh
ansible-playbook -i 'CLIENT_IP,' -u SSH_USER openvpn-client.yml \
  -e ansible_port=2234 \
  -e openvpn_client_profile="$HOME/.config/vps-ansible/openvpn-profiles/xray-client.ovpn" \
  -e openvpn_expected_egress=VPS_PUBLIC_IP
```

Для входа по паролю добавьте `-k`. Если sudo на клиенте требует пароль, добавьте `-K`. Замените `VPS_PUBLIC_IP` фактическим публичным адресом VPN-сервера. Отключите другие устройства, использующие тот же профиль, на время теста.

На Ubuntu создаётся служба `openvpn-client@vps-test.service`. Через туннель идут VPN-подсеть и диагностический адрес `1.1.1.1`. Маршрут по умолчанию сохраняется. Плейбук проверяет маршрут через TUN, ICMP до шлюза `10.8.0.1`, DNS и пять HTTPS-запросов примерно за 40 секунд. Он сверяет внешний IP с `openvpn_expected_egress`, если параметр задан, и выводит журнал клиента при сбое.

Чтобы остановить клиент и отключить автозапуск, выполните:

```sh
ansible-playbook -i 'CLIENT_IP,' -u SSH_USER openvpn-client.yml \
  -e ansible_port=2234 --tags openvpn_stop -k
```

Для повторной проверки уже запущенного клиента используйте отдельный плейбук. Он не переустанавливает пакеты и не перезапускает службу.

```sh
ansible-playbook -i 'CLIENT_IP,' -u SSH_USER openvpn-client-check.yml \
  -e ansible_port=2234 -e openvpn_expected_egress=VPS_PUBLIC_IP -k
```

## Настройка и проверка OpenVPN на Mac

Локальный плейбук проверяет наличие OpenVPN CLI, при необходимости устанавливает его через Homebrew и сохраняет профиль с правами `0600`. Для установки через Homebrew запускайте Ansible от своего пользователя.

```sh
ansible-playbook -i 'localhost,' openvpn-mac-client.yml
```

Источник по умолчанию — `~/.config/vps-ansible/openvpn-profiles/xray-client.ovpn`. Если нужен другой файл, передайте `-e openvpn_client_profile=/путь/к/профилю.ovpn`. Повторите настройку после обновления исходного профиля, чтобы обновить его локальную копию.

### Ручное подключение

Отключите Shadowrocket и OpenVPN Connect. Если Ubuntu использует тот же сертификат, сначала остановите её клиент через `--tags openvpn_stop`.

```sh
sudo /opt/homebrew/sbin/openvpn \
  --config "$HOME/.config/vps-ansible/openvpn-client/client.ovpn"
```

Введите пароль локального `sudo` и дождитесь сообщения `Initialization Sequence Completed`. Оставьте терминал открытым. Чтобы отключиться, нажмите `Ctrl+C` в этом терминале.

### Проверка через Ansible

Понадобится OpenVPN CLI из Homebrew. Перед тестом отключите OpenVPN Connect и Shadowrocket. Если Ubuntu-клиент подключён с тем же сертификатом, сначала остановите его или выпустите отдельный профиль для Mac.

```sh
ansible-playbook -i 'localhost,' openvpn-mac-check.yml -K \
  -e openvpn_client_profile="$HOME/.config/vps-ansible/openvpn-client/client.ovpn" \
  -e openvpn_expected_egress=VPS_PUBLIC_IP
```

Флаг `-K` запрашивает пароль локального sudo. По умолчанию используется `~/.config/vps-ansible/openvpn-profiles/xray-client.ovpn`. Параметр `openvpn_client_profile` задаёт путь к другому профилю, а `openvpn_mac_binary` — путь к OpenVPN CLI, если он установлен вне `/opt/homebrew/sbin`.

Плейбук временно поднимает туннель, проверяет маршрут к VPN-шлюзу, ICMP, DNS и пять HTTPS-запросов примерно за 40 секунд. Через туннель идут VPN-подсеть и диагностический адрес. После теста клиент завершает работу и снимает свои маршруты.

## Развёртывание L2TP/IPsec

```sh
ansible-playbook -i ~/.config/vps-ansible/4vps-nl.yml l2tp-ipsec.yml -k
```

Флаг `-k` запрашивает пароль SSH. Затем плейбук отдельно запросит общий ключ IPsec (PSK) и пароль VPN-пользователя. Оба вводятся скрыто, с подтверждением. Используйте разные значения. Допустимы латинские буквы, цифры и символы `_+=.@/-`. Длина PSK — 24–128 символов, пароля — 12–128. При повторном запуске вводите те же значения, если не хотите менять учётные данные.

В настройках VPN на Mac или роутере выберите тип **L2TP over IPsec**, сервер из поля `ansible_host`, имя учётной записи `vpn` и пароль VPN. В поле **Shared Secret** введите PSK. Чтобы задать другое имя пользователя, добавьте `-e l2tp_username=router`.

Для внешнего файрвола VPS разрешите входящие `500/udp` и `4500/udp`. Порт `1701/udp` используется внутри IPsec. Плейбук настраивает NAT для отдельной подсети `10.77.0.0/24` и обновляет правила активного UFW.

## Блокировка российских ресурсов

Чтобы включить блокировку для VLESS, задайте `xray_block_ru: true` в разделе `all.vars` вашего inventory и запустите `xray-config.yml`. Xray блокирует домены в зонах `.ru`, `.su`, `.рф` и IP-адреса из категории `ru` в установленном `geoip.dat`.

Для сервисов в других доменных зонах перечислите имена без схемы и пути в `xray_block_ru_domains`. Правило охватывает указанное имя и его поддомены. В Shadowrocket задайте правила `DIRECT` для ресурсов, которые должны открываться через интернет-подключение устройства.

В профиле Shadowrocket `sr.conf` хосты `dev.local` и его поддомены идут напрямую. Xray отклоняет VLESS-запросы к этим именам независимо от настройки `xray_block_ru`. Для доступа к ним устройство должно разрешать их имена и иметь доступ к локальной сети.

## Журналы Xray

После развёртывания выберите одну команду для нужного inventory.

```sh
ansible-playbook -i inventories/hostsvds-2.yml xray-logging.yml --tags enable -k
ansible-playbook -i inventories/hostsvds-2.yml xray-logging.yml --tags disable -k
```

При смене режима Xray перезапускается. Обычный запуск `xray-config.yml`
сохраняет секцию `log` с сервера. Включение заменяет её настройками для
`/var/log/xray/access.log` и `/var/log/xray/error.log`. Журнал подключений
содержит имена клиентов и адреса назначения. Ротация ежедневная, до трёх архивов.
Отключение удаляет секцию `log` и возвращает штатный вывод службы в journald.
Существующие файлы и правило ротации сохраняются.

## Сохранение журнала Ansible

Чтобы сохранить результаты проверки в репозитории и передать их по имени файла, запустите из его корня:

```sh
mkdir -p ansible-logs
ANSIBLE_LOG_PATH="$PWD/ansible-logs/openvpn-mac-check.log" \
  ansible-playbook -i 'localhost,' openvpn-mac-check.yml -K \
  -e openvpn_client_profile="$HOME/.config/vps-ansible/openvpn-client/client.ovpn" \
  -e openvpn_expected_egress=VPS_PUBLIC_IP
```

Для другого плейбука добавьте `ANSIBLE_LOG_PATH` перед своей командой и выберите имя файла. При повторном запуске Ansible дописывает вывод в тот же файл. Папка `ansible-logs/` исключена из Git.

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
