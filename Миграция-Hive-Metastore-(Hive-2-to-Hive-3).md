Сначала необходимо перенести данные в /apps/hive/warehouse на новый кластер, например так:
```
hadoop distcp -m 200 hdfs://old-cluster-nn:8020/apps/hive/warehouse hdfs://new-cluster-nn:8020/apps/hive/warehouse
```
Тк на старом кластере для metastore использовался MySQL на новом кластере необходимо установить MySQL (Из коробки установили Postgres).
Можно попробовать использовать **mysqldump --compatible=postgresql** https://en.wikibooks.org/wiki/Converting_MySQL_to_PostgreSQL но сходу не получилось.

### Установка MySQL
Есть вариант не устанавливать MySQL а поставить просто mariadb
Скачиваем rpm (https://downloads.mysql.com/archives/community/ выбираем нужные Product Version, Operating System, OS Version)
```
# Add '-x socks5h://socks5_proxy_server:22020' if needed
[root@prd ~]# curl -L -O -k https://downloads.mysql.com/archives/get/file/mysql-5.7.26-1.el7.x86_64.rpm-bundle.tar
```
Разжимаем tar
```
[root@prd ~]# tar xvf mysql-5.7.26-1.el7.x86_64.rpm-bundle.tar -C mysql_rpms
```
Устанавливаем скачанные rpm
```
[root@prd mysql_rpms]# yum localinstall *.rpm
```
Удаляем старые mariadb-libs
```
rpm --nodeps -e mariadb-libs
```
Запускаем сервис
```
[root@prd]# service mysqld start
```
Смотрим пароль
```
[root@prd ~]# grep 'temporary password' /var/log/mysqld.log
```
Меняем рутовый пароль и настройки 
```
[root@prd ~]# mysql_secure_installation
```
Создаём пользователя hive
```
mysql -p
 
mysql> CREATE USER 'hive'@'%' IDENTIFIED BY 'user_password';
mysql> CREATE DATABASE hive;
mysql> GRANT ALL PRIVILEGES ON hive.* TO 'hive'@'%';
```
Делаем dump базы данных которую собираемся переносить и копируем на наш сервер
```
[admin@old-prd ~]$ sudo mysqldump hive > mysql_hive_database_dump_20190913.sql
[admin@old-prd ~]$ scp mysql_hive_database_dump_20190913.sql root@prd:~/
```
Необходимо поменять имя Namenode в дампе, например через vi (Esc :%s/hdfscluster/mlk-prd/g) меняем все old-cluster на new-cluster
Имя кластера можно посмотреть в Ambari: HDFS → HDFS config в поиске ищем defaultFS
![alt text](https://github.com/akalinovskiy/tips/blob/master/imgs/hm1.png?raw=true)

Накатываем изменённый дамп
```
[root@prd ~]# mysql -u hive -p hive < mysql_hive_database_dump_20190913.sql
```
Находим ссылку на JDBC driver https://dev.mysql.com/downloads/connector/j/ для 5.7

<img src="https://github.com/akalinovskiy/tips/blob/master/imgs/hm2.png?raw=true" width="300"/>
<br/>
<img src="https://github.com/akalinovskiy/tips/blob/master/imgs/hm2_2.png?raw=true" width="50%"/>