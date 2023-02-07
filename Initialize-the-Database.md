Before you can run the ADempiere application, you have to initialize the database with a seed data:
- see [Overview (wiki)](https://wiki.adempiere.net/Installation_Steps)
- see [DB Setup (wiki)](https://wiki.adempiere.net/Database_Server_Installation_%26_Setup)
- see [Michael McKay's AD docu](https://docs.mckayerp.com/system-administration/installation/installing-adempiere-manually/initialize-the-database)

# here an example how to init postgresql DB on Win10

## Seed

The seed data are zip-packed in ``data\seed\Adempiere_pg.jar``. Unzip it!

## Scripts

You can find shell scripts in, f.i. `utils\PostgreSQL\ImportAdempiere.bat`.

## Postgres example

1. Create a login user/role, f.i. "adempiere" %2
2. Create a database named "ad394"
3. Populate the database

```sql
>psql --host=localhost --port=5432 --username=postgres
sql> CREATE ROLE %2 SUPERUSER LOGIN PASSWORD '%3'

>createdb --host=localhost --port=5432 --encoding=UNICODE --owner=%2 --username=%2 ad394

>psql --host=localhost --port=5433 --username=%2--dbname=ad394 --file=ad394_seed.dmp
```