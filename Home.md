Asennuskansio C:\Program Files\PostgreSQL\15
Tietokannat asennetaan C:\Program Files\PostgreSQL\15\data

Pääkäyttäjätunnus | postgres
Salasana | Q2werty

Datapalvelinportti | 5432

Locale: 

Problem step recorder

Installation Directory: C:\Program Files\PostgreSQL\15
Server Installation Directory: C:\Program Files\PostgreSQL\15
Data Directory: C:\Program Files\PostgreSQL\15\data
Database Port: 5432
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-15
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\15
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\15\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\15
Installation Log: C:\Users\MikaV\AppData\Local\Temp\install-postgresql.log

Stackbuilderista valitaan seuraavat komponentit

EDB Language Pack v3.0-3
Npsql v3.2.6.3

pgAgent service tunnus | postgres
salasana | Q2werty

PostgreSQL Bouncer tunnus | postgres
salasana | Q2werty
Portti | 6432

PostGIS (paikkatieto lisäosa)
Asennetaan Spatial Database
Database Name | postgis_33_sample

Hyväksytään PROJ_LB (projektiokirjasto maapallosta) Ympäristötieto windowsiin
Hyväksytään GDAL_DATA
Otetaan RASTERI käyttöön

pgAdmin | Q2werty

"postgres" tietokantaan ei itse tehdä mitään

... on dialogin symboli

PostgreSQL tulee aina kirjoittaa pienellä

Collation = aakkostus, valitaan Finnish

Schema = nimiavaruus

Kannattaa välttää ä ja ö, tableissa
yksikössä

Listen = ollaan valmis ottamaan yhteys

pg_hba

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     scram-sha-256
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow connections from local area network
host	all		all		192.168.192.0/24	scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     scram-sha-256
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             ::1/128                 scram-sha-256

postgresql.conf

# - Connection Settings -

listen_addresses = '*'		# what IP address(es) to listen on;
					# comma-separated list of addresses;
					# defaults to 'localhost'; use '*' for all
					# (change requires restart)
port = 5432				# (change requires restart)
max_connections = 100			# (change requires restart)
superuser_reserved_connections = 3	# (change requires restart)
#unix_socket_directories = ''	# comma-separated list of directories
					# (change requires restart)
#unix_socket_group = ''			# (change requires restart)
#unix_socket_permissions = 0777		# begin with 0 to use octal notation
					# (change requires restart)
#bonjour = off				# advertise server via Bonjour
					# (change requires restart)
#bonjour_name = ''			# defaults to the computer name
					# (change requires restart)



backup
C:\Program Files\PostgreSQL\15\bin


C:\Program Files\PostgreSQL\15\data

# Allow connections from local area network
host	all		all		192.168.192.0/24	scram-sha-256