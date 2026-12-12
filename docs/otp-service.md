# OTP service

OTP использует общий CI `delivery-v0.7.0`: unit → build → publish → migrate → deploy.
Репозиторий: `sellgar/sellgar.otp.service`, ветки `development` и `master`.
Helm release — `otp-service`, namespace — `sellgar-dev`, база и login-роль —
`otp_srv`. Публичного Ingress нет. HTTP `/health` служит только readiness;
бизнес-команды выдачи и проверки принимаются через RabbitMQ.
Доставка SMS/email на этом этапе не подключена.

## Подготовка

Из `ansible/` сначала выполнить check, затем apply:

```bash
.venv/bin/ansible-playbook -i inventory/dev.yml secrets.yml --tags otp --check
.venv/bin/ansible-playbook -i inventory/dev.yml secrets.yml --tags otp
```

Создаются только отсутствующие `otp-database` и `otp-auth`, существующие значения
сохраняются. Ключ HMAC и пароль не хранятся в Git. После этого опубликовать
platform-конфигурацию и дождаться согласования роли и Database CloudNativePG.
Database использует `ensure: present` и `databaseReclaimPolicy: retain`.
Существующую базу не удалять; при наличии объектов с другим владельцем сначала
проверить их назначение, а не запускать передачу всех объектов автоматически.

С разрешения владельца новый репозиторий добавлен к Selected repositories
существующей группы Default: 15 репозиториев, прежний runner `sellgar-dev`.
Остальные разрешения и обязательное одобрение внешних PR workflows сохранены.
Application values, ConfigMap и Secret refs принадлежат сервису; Argo CD управляет
только платформой, приложение доставляет Helm CI.

## Проверки

До первого rollout выполнены 27 unit и 15 PostgreSQL/RabbitMQ integration tests,
production image smoke с повторной миграцией и non-root/read-only запуском,
readiness 200 → 503 при отключении брокера, Helm strict lint/render,
Kustomize render, Ansible syntax/check и actionlint.

Prod values пока не заполнены, как у остальных сервисов. Стандартный ручной
production workflow сохранён; готовность dev не означает готовность prod.
