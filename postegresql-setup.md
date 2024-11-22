C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries>initdb -D C:\Users\C0299479\Downloads\pgdata
The files belonging to this database system will be owned by user "C0299479".
This user must also own the server process.

The database cluster will be initialized with locale "English_United Kingdom.1252".
The default database encoding has accordingly been set to "WIN1252".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory C:/Users/C0299479/Downloads/pgdata ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... windows
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Asia/Calcutta
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.

Success. You can now start the database server using:

    pg_ctl -D ^"C^:^\Users^\C0299479^\Downloads^\Postgresql^_data^" -l logfile start


C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries>

To start the service:

C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries>pg_ctl start -D C:\Users\C0299479\Downloads\pgdata
waiting for server to start....2024-02-02 17:23:10.679 IST [6560] LOG:  starting PostgreSQL 16.1, compiled by Visual C++ build 1937, 64-bit
2024-02-02 17:23:10.693 IST [6560] LOG:  listening on IPv4 address "127.0.0.1", port 5432
2024-02-02 17:23:10.693 IST [6560] LOG:  listening on IPv6 address "::1", port 5432
2024-02-02 17:23:10.867 IST [2788] LOG:  database system was shut down at 2024-02-02 17:19:07 IST
2024-02-02 17:23:10.955 IST [6560] LOG:  database system is ready to accept connections
 done
server started

C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries\pgsql\bin>createuser --superuser --username=C0299479 --pwprompt
Enter password for new role:
Enter it again:
createuser: error: creation of new role failed: ERROR:  role "C0299479" already exists

C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries\pgsql\bin>createuser --superuser --username=super --pwprompt
Enter password for new role:
Enter it again:
createuser: error: connection to server at "localhost" (127.0.0.1), port 5432 failed: FATAL:  role "super" does not exist

C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries\pgsql\bin>createuser --superuser --username=299479 --pwprompt
Enter password for new role:
Enter it again:
createuser: error: connection to server at "localhost" (127.0.0.1), port 5432 failed: FATAL:  role "299479" does not exist

C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries\pgsql\bin>psql -U C0299479 -d postgres
psql (15.3, server 16.1)
WARNING: psql major version 15, server major version 16.
         Some psql features might not work.
WARNING: Console code page (850) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
Type "help" for help.

postgres=# -l
postgres-# \l
                                                                 List of databases
   Name    |  Owner   | Encoding |           Collate           |            Ctype            | ICU Locale | Locale Provider |   Access privileges
-----------+----------+----------+-----------------------------+-----------------------------+------------+-----------------+-----------------------
 postgres  | C0299479 | WIN1252  | English_United Kingdom.1252 | English_United Kingdom.1252 |            | libc            |
 template0 | C0299479 | WIN1252  | English_United Kingdom.1252 | English_United Kingdom.1252 |            | libc            | =c/C0299479          +
           |          |          |                             |                             |            |                 | C0299479=CTc/C0299479
 template1 | C0299479 | WIN1252  | English_United Kingdom.1252 | English_United Kingdom.1252 |            | libc            | =c/C0299479          +
           |          |          |                             |                             |            |                 | C0299479=CTc/C0299479
		   
		   
		   
		   
C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries\pgsql\pgAdmin 4\runtime>pgAdmin4.exe

