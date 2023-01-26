# PostgreSQL-tietokantapalvelin
**ADMINWS**-koneeseen on asennettu PostgreSQL 15 **EDB**-jakeluna. Palvelimeen tehtiin seuraavat asetukset:

Asennuskansio C:\Program Files\PostgreSQL\15
Tietokannat asennetaan C:\Program Files\PostgreSQL\15\data

* Pääkäyttäjätunnus | postgres
* Salasana | Q2werty
* TCP-portti | 5432

Stackbuilderista valitaan seuraavat komponentit

* EDB Language Pack v3.0-3
* Npsql v3.2.6.3
* pgAgent service tunnus | postgres
* salasana | Q2werty

* PostgreSQL Bouncer tunnus | postgres
* salasana | Q2werty
* Portti | 6432

* Ajurit JDBC, ODBC 64 b sekä .net

PostGIS (paikkatieto lisäosa)
Asennetaan Spatial Database
Database Name | postgis_33_sample

Hyväksytään PROJ_LB (projektiokirjasto maapallosta) Ympäristötieto windowsiin
Hyväksytään GDAL_DATA

pgAdmin | Q2werty

Palvelua varten DNS-palvelimelle luotiin aliastietue 
`postgresql.sysmaintenance.intra`

Palvelua varten DNS-palvelimelle luotiin aliastietue `192.168.192.0/24` osoitteista. Windows-palomuuriin on tehty sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osoitteista.

Yhteyksien sallimiseksi `pg_hba.conf` tiedostoon lisättiin sääntö:


`# TYPE  DATABASE        USER            ADDRESS                 METHOD`

`# Allow connections from local area network`

`host	all		all		192.168.192.0/24	scram-sha-256`