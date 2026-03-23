### Домашнее задание Zabbix 1 - Князев Евгений

## Задание 1

1.Вход в админку Zabbix

![Screenshot_1](./screenshots/Screenshot_1.jpg)

2.Список использованных команд

```
sudo apt install postgresql -y
wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu24.04_all.deb
dpkg -i zabbix-release_latest_7.2+ubuntu24.04_all.deb
apt update

apt install zabbix-server-pgsql zabbix-frontend-php php8.3-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent

sudo -u postgres createuser --pwprompt zabbix
sudo -u postgres createdb -O zabbix zabbix

zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2
```

3.Так же был отредактирован файл /etc/zabbix/zabbix_server.conf


## Задание 2

1.Скриншот раздела Configuration

![Screenshot_2](./screenshots/Screenshot_2.jpg)

2. Скриншоты логов zabbix agent на хостах host1 и host2

host1

![Screenshot_3](./screenshots/Screenshot_3.jpg)

host2

![Screenshot_4](./screenshots/Screenshot_4.jpg)

3. Скриншот раздела Monitoring. Отобаражаемое имя в панели мониторинга для хостов host1 и host2 изменено на knyazevev-1 и knyazevev-2 соответвственно

![Screenshot_5](./screenshots/Screenshot_5.jpg)

4.Список использованных команд

```
wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu24.04_all.deb
dpkg -i zabbix-release_latest_7.2+ubuntu24.04_all.deb
apt update

apt install zabbix-agent2

apt install zabbix-agent2-plugin-mongodb zabbix-agent2-plugin-mssql zabbix-agent2-plugin-postgresql

systemctl restart zabbix-agent2
systemctl enable zabbix-agent2
```