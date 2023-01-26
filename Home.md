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
Asennettiin Spatial Database
Database Name | postgis_33_sample

# Tietokantapalvelimenhallintatyökalu

pgAdmin | Q2werty


PostgreSQL asennuksen jälkeen muutettiin kahta configuraatio tiedostoa, pg_hba ja postgresql.conf.



pg_hba lisättiin sääntö joka sallii yhteyden oton lähiverkosta.

`# TYPE  DATABASE        USER            ADDRESS                 METHOD`
`# Allow connections from local area network`
`host	all		all		192.168.192.0/24	scram-sha-256`

postgresql.conf varattiin 3 pääkäyttäjä yhteyttä.

`# - Connection Settings -`

`listen_addresses = '*'		# what IP address(es) to listen on;`
					`# comma-separated list of addresses;`
					`# defaults to 'localhost'; use '*' for all`
					`# (change requires restart)`
`port = 5432				# (change requires restart)`
`max_connections = 100			# (change requires restart)`
`superuser_reserved_connections = 3	# (change requires restart)`
`#unix_socket_directories = ''	# comma-separated list of directories`
					`# (change requires restart)`
`#unix_socket_group = ''			# (change requires restart)`
`#unix_socket_permissions = 0777		# begin with 0 to use octal notation`
					`# (change requires restart)`
`#bonjour = off				# advertise server via Bonjour`
					`# (change requires restart)`
`#bonjour_name = ''			# defaults to the computer name`
					`# (change requires restart)`



backup
C:\Program Files\PostgreSQL\15\bin


C:\Program Files\PostgreSQL\15\data

C:\Windows\system32>netstat -ab

Active Connections

  Proto  Local Address          Foreign Address        State
  TCP    0.0.0.0:135            adminws:0              LISTENING
  RpcSs
 [svchost.exe]
  TCP    0.0.0.0:445            adminws:0              LISTENING
 Can not obtain ownership information
  TCP    0.0.0.0:5040           adminws:0              LISTENING
  CDPSvc
 [svchost.exe]
  TCP    0.0.0.0:5432           adminws:0              LISTENING
 [postgres.exe]
  TCP    0.0.0.0:7680           adminws:0              LISTENING
 Can not obtain ownership information
  TCP    0.0.0.0:49664          adminws:0              LISTENING
 [lsass.exe]
  TCP    0.0.0.0:49665          adminws:0              LISTENING
 Can not obtain ownership information
  TCP    0.0.0.0:49666          adminws:0              LISTENING
  EventLog
 [svchost.exe]
  TCP    0.0.0.0:49667          adminws:0              LISTENING
  Schedule
 [svchost.exe]
  TCP    0.0.0.0:49668          adminws:0              LISTENING
 [spoolsv.exe]
  TCP    0.0.0.0:49669          adminws:0              LISTENING
 [lsass.exe]
  TCP    0.0.0.0:49673          adminws:0              LISTENING
 Can not obtain ownership information
  TCP    127.0.0.1:6432         adminws:0              LISTENING
 [pgbouncer.exe]
  TCP    127.0.0.1:49670        adminws:49671          ESTABLISHED
 [pgbouncer.exe]
  TCP    127.0.0.1:49671        adminws:49670          ESTABLISHED
 [pgbouncer.exe]
  TCP    169.254.119.22:139     adminws:0              LISTENING
 Can not obtain ownership information
  TCP    [::]:135               adminws:0              LISTENING
  RpcSs
 [svchost.exe]
  TCP    [::]:445               adminws:0              LISTENING
 Can not obtain ownership information
  TCP    [::]:5432              adminws:0              LISTENING
 [postgres.exe]
  TCP    [::]:7680              adminws:0              LISTENING
 Can not obtain ownership information
  TCP    [::]:49664             adminws:0              LISTENING
 [lsass.exe]
  TCP    [::]:49665             adminws:0              LISTENING
 Can not obtain ownership information
  TCP    [::]:49666             adminws:0              LISTENING
  EventLog
 [svchost.exe]
  TCP    [::]:49667             adminws:0              LISTENING
  Schedule
 [svchost.exe]
  TCP    [::]:49668             adminws:0              LISTENING
 [spoolsv.exe]
  TCP    [::]:49669             adminws:0              LISTENING
 [lsass.exe]
  TCP    [::]:49673             adminws:0              LISTENING
 Can not obtain ownership information
  TCP    [::1]:5432             adminws:49674          ESTABLISHED
 [postgres.exe]
  TCP    [::1]:6432             adminws:0              LISTENING
 [pgbouncer.exe]
  TCP    [::1]:49674            adminws:5432           ESTABLISHED