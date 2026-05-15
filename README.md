# Ansible роль: Grafana в Docker
Роль разворачивает Grafana в Docker через docker compose на Linux-хосте.

## Требования
- Ansible 2.9+
- Ubuntu на целевом хосте
- SSH-доступ к хосту

## Переменные

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| http_port | 3000 | Порт Grafana |
| domain | localhost | Домен |
| root_url | http://localhost:3000 | Корневой URL |
| grafana_dir | /home/ansible/grafana | Корневая папка |


## Запуск

Полная установка:
```
ansible-playbook playbook.yml -i inventory.ini
```

Только подготовка (каталоги, Docker):
```
ansible-playbook playbook.yml -i inventory.ini --tags prepare
```

Только конфигурирование:
```
ansible-playbook playbook.yml -i inventory.ini --tags configure
```

Только запуск:
```
ansible-playbook playbook.yml -i inventory.ini --tags start
```

Проверка работы Grafana:
```
ansible-playbook playbook.yml -i inventory.ini --tags check
```
