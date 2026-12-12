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

## Первый dev rollout, 2026-12-13

- Ansible check/apply создал два отсутствующих Secrets, changed=2, failed=0.
  В PostgreSQL подключённой dev-ВМ на момент проверки `otp_srv` отсутствовала.
  CNPG создал базу и роль `otp_srv` без superuser; Database applied=true,
  `dev-platform` Synced/Healthy. Другие базы и credentials не менялись.
- [CI 49028563906](https://github.com/sellgar/sellgar.otp.service/actions/runs/49028563906)
  завершён success на attempt 2. Первый migrate успел запуститься до согласования
  роли и получил authentication failed. Ожидание завершено отменой, затем повторены
  только незавершённые jobs с тем же source и опубликованными образами.
- Source `656fee27bbabc55ad1709ee34f12465dfd06c301`, application digest
  `sha256:a92cc4ba228a863dcf6eb72e0a630eec7eb22049d75db7b9707523298f4d8ee5`,
  release `49028563906-2`. Deployment 1/1, source annotation и image совпадают с CI.
- Применена `CreateOtp1797110000000`; таблицы `otp_challenges`, `otp_recipients`
  и служебная `migrations` находятся в `otp_srv`. Из runtime подтверждены
  current_database/current_user `otp_srv`, HTTP `/health` 200 и read-only RMQ
  `otp.verify` со случайным неизвестным requestId → `not_found`.
- В репозитории включена release immutability для стандартного production
  workflow. После подтверждения GitHub Confirm access владельцем сохранена
  защита обеих веток `development` и `master`: PR с одним approval, force push
  и удаление запрещены. Стандартное исключение администратора для PR сохранено,
  как в существующем процессе публикации. Наличие обоих правил и параметры
  сохранённого development проверены через GitHub UI.

В dev теперь 15 приложений под Helm CI. Доставка кодов и интеграция регистрации
остаются отдельными задачами.
