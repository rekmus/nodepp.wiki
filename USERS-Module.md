## Database

### SQL script

In order to use USERS module, you need to have a MySQL database and the following tables in it:

```sql
-- ----------------------------------------------------------------------------
-- User tables
-- ----------------------------------------------------------------------------

-- users

create table users (
    id integer auto_increment primary key,
    login char(30) character set utf8 not null,
    login_u char(30) character set utf8 not null,  -- uppercase version
    email char(120) character set utf8,
    email_u char(120) character set utf8,  -- uppercase version
    name char(60) character set utf8,
    passwd1 char(30) not null,
    passwd2 char(30) not null,
    about char(250) character set utf8,
    status tinyint not null,    -- 0 = created, 1 = mail sent, 2 = mail confirmed, 3 = locked, 4 = pswd reset link sent
    created datetime not null,
    last_login datetime,
    visits integer not null,
    settings integer not null,
    ula_time datetime,          -- unsuccessful login attempt time
    ula_cnt integer not null,   -- and count
    deleted char(1) not null    -- 'Y' / 'N'
);

create index users_login on users (login_u);
create index users_email on users (email_u);


-- user settings

create table users_settings (
    user_id integer,
    us_key char(15),
    us_val char(60) character set utf8,
    primary key (user_id, us_key)
);


-- user logins

create table users_logins (
    ip char(15),
    uagent char(120),
    sesid char(15),
    user_id integer not null,
    created datetime not null,
    last_used datetime not null,
    primary key (ip, uagent, sesid)
);


-- account activations

create table users_activations (
    linkkey char(30) primary key,
    user_id integer,
    created datetime not null,
    tries integer not null
);

create index users_activations_uid on users_activations (user_id);


-- password resets

create table users_p_resets (
    linkkey char(30) primary key,
    user_id integer,
    created datetime not null,
    tries integer not null
);

create index users_p_resets_uid on users_p_resets (user_id);


-- messages

create table users_messages (
    user_id integer,
    msg_id integer,
    email char(120) character set utf8,
    message text character set utf8,    -- 64 kB limit
    created datetime not null,
    primary key (user_id, msg_id)
);
```

### How to create a database in MySQL

Let's suppose we want to create a database for [Toy Facebook](https://github.com/silgy/tfb).

1. You need to have the path to MySQL bin added to your environment. In the command line you need to be able to invoke `mysql` command.
2. Log in to mysql command line tool:
```
mysql -u root --password=mysqlrootpassword
```
3. Create user:
```sql
create user 'tfb'@'localhost' identified by 'tfb';
grant all privileges on * . * to 'tfb'@'localhost';
quit
```
4. Go to mysql again, as tfb user:
```
mysql -u tfb --password=tfb
```
5. Create database:
```sql
create database tfb;
quit
```
6. Create tables. Save the SQL script from above to users_tables.sql file, and:
```
mysql -u tfb --password=tfb tfb < users_tables.sql
```

## Compilation script
Both [DBMYSQL](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#dbmysql) and [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switches must be present. Also, you need to add [silgy_usr.c](https://github.com/silgy/silgy/blob/master/src/silgy_usr.c) to compilation, and MySQL library path and name, so your [m](https://github.com/silgy/silgy/blob/master/src/m) script would look like this:
```sh
#!/bin/sh

echo Making silgy_app...

g++ silgy_app.cpp silgy_eng.c silgy_lib.c silgy_usr.c \
-s -O3 \
-D DBMYSQL -D USERS \
-I/usr/include/mysql55 \
-L/usr/lib64/mysql -lmysqlclient \
-o ../bin/silgy_app
```
At least this script works on AWS AMI distro, you may need to verify your paths if using something else.

## Sample code
You can download [Toy Facebook project](https://github.com/silgy/tfb) as a template for a typical web application with users.

## Logged in user sessions in Silgy
Successful [silgy_usr_login()](https://github.com/silgy/silgy/wiki/silgy_usr_login) call does the following:
* Sets the **uses** array record values (accessible via US macro),
* Adds record to users_logins table,
* Adds **ls** cookie to the response,
* Updates users.visits and users.last_login.
### Keep Me Logged In
Adding *keep=on* to the login request will set **ls** cookie expiration to date to +30 days. Therefore — until you call [silgy_usr_logout()](https://github.com/silgy/silgy/wiki/silgy_usr_logout) — every subsequent request with valid **ls** cookie and the same User Agent as in the initial request, will automatically mark session as "logged in". Note that silgy_usr_logout() removes all records that belong to the user so it will log them out from every device.
### Otherwise
Without *keep=on* cookie does not have expiration time, so by default it will expire by the end of the current browser session.
### Caching
Logged in sessions are cached for 30 minutes after last activity. Within this range there is no need to query users_logins table.
### Unsuccessful logins
Unsuccessful login count and time is stored in `users.ula_cnt` and `users.ula_time`. User can try 3 times without negative consequences. Then, to prevent brute-force attacks, the fourth attempt requires waiting for 1 minute, fifth — for 10 minutes, sixth — for 1 hour.