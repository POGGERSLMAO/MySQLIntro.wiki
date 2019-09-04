* MySQL
* MariaDB

# Server
Ligger på port 3306 som standard

# Klient
Pratar med servern.
Servern skickar tillbaka till klienten 

* mysql klient
* webbserver, phpscript
* program

För att skapa tables

create table tweet (id int unsigned auto_increment, body varchar(140) not null, primary key(id)) engine=innodb;
alter table tweet add created_At timestamp NULL, add update_at timestamp NULL;