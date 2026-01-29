# Cisco Config Manager 

Простой проект на Ansible для автоматизации базовых задач на оборудовании Cisco.

# Структура проекта
backup.yml - Бэкап конфигураций
check.yml -проверка состояния
deploy_vlan.yml - Создание VLAN
inventory.ini - Инвентарь устройств
ansible.cfg - Настройки Ansible

# Установка зависимостей
pip install -r requirements.txt

# Полезные команды для тестирования:
# Проверить подключение
ansible cisco_devices -m ping

# Выполнить команду на устройствах
ansible cisco_devices -m cisco.ios.ios_command -a "commands='show version'"

# Проверить синтаксис плейбука
ansible-playbook --syntax-check backup.yml