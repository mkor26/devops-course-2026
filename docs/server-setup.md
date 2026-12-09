# Настройка учебного сервера

## 10. Ansible

Проект находится в каталоге `ansible/`. Управляющий узел — Linux или Ubuntu в WSL. В WSL рабочая копия размещается в домашнем каталоге. Управляемый узел — отдельная лабораторная VM Ubuntu Server 24.04 amd64 с доступом по SSH через host-only сеть.

Файл `inventory/bootstrap.ini` использует учётную запись `student`. Файл `inventory/prod.ini` использует `devops` и ключ `~/.ssh/devops_vm`. Адрес в обоих inventory следует сверить с IP лабораторной VM. Перед bootstrap нужно проверить ключ хоста по консоли VM и сохранить его в `known_hosts`. Открытый пользовательский ключ должен быть доступен как `~/.ssh/devops_vm.pub`.

| Роль | Ответственность |
| --- | --- |
| base | Пакеты Ubuntu, официальный репозиторий Docker и служба Docker |
| ssh | Пользователь и ключ автоматизации, проверка sudoers и sshd, UFW |
| nginx | Reverse proxy на 80/TCP, проверка конфигурации перед reload |
| app | Загрузка образа, запуск контейнера и проверка HTTP |

Образ `ghcr.io/mkor26/devops-ci-app:bedb305b9dc8464049535d14d6ea4536dcd34914` публикует порт контейнера 5000 только на `127.0.0.1:5000` VM. Из host-only сети запросы передаются через Nginx на 80/TCP. Health endpoint — `/health`. Публичный пакет GHCR доступен для чтения без учётных данных.

Из каталога `ansible/`:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory --graph
ansible-playbook -i inventory/bootstrap.ini site.yml --syntax-check
ansible-playbook site.yml --syntax-check
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ansible all -m ping
ansible-playbook site.yml
ansible-playbook verify.yml
```

Для первого входа используется пароль на интерактивном запросе. После установки ключа, проверки sudoers и применения конфигурации SSH повторные запуски используют prod inventory. После обработчиков `site.yml` ждёт HTTP 200 и JSON со статусом `ok` через Nginx. Аудит проверяет эффективную конфигурацию SSH, состояние контейнера и JSON ответа без изменения конфигурации.
