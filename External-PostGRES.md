The Alert Manager and Alert Logger store data in the PostgreSQL database.  By default the Alerts Service system installs a Postgres instance as a Docker container as part of the base composition.  Customers may want to use a different Postgres database server, such as the one used to store the Zoomdata metadata.  Perhaps the external database is configured for high availability, has periodic backup already configured, or the system administrator wants one less system to maintain.

Alerts Services can use any available Postgres server.  It will create a new database and associated user and tables.  To make this change you will need the following information:

* Server name or IP address for the Postgres server
* Password for the postgres user on the database, this will be used to create the new database and associated user for alerts
* Terminal access to the postgres server to run the database setup steps

The initial installation instructions in the [[Administrator Guide]] describe how to create the configuration files.  To externalize PostGRESQL you will make additional changes to docker-compose.override.yml to disable the postgres container and to shared.yml to set the host, port, and password for the database server.

**If you have any existing alert configuration and logs, back them up first**

If the alert services are already running, stop them.  Open a command line terminal, change to the directory containing the docker configuration files, and enter:
`docker-compose down`

This command will stop the containers and remove them from the system.

**Note** that YAML files have specific indentation requirements, maintain the number of spaces at the start of each line

Using your preferred text editor open docker-compose.override.yml.  Find the postgres service definition section and add a new line to force a new entrypoint that will do nothing.  The section should look like:

```
postgres:
  extends:
    file: shared.yml
    service: base
  volumes:
    - ./postgres:/docker-entrypoint-initdb.d
    - /data/alert_db:/var/lib/postgresql/data
  entrypoint: /bin/true
```

This entrypoint will override the Postgres startup command and cause the container to stop.  The container will still be built, but will not run.

Next, set the environment to point to the desired database server.  Edit the shared.yml file and add two new properties to the end of the `environment:` section:

```
      - PG_HOST=<network name or IP address of the Postgres database server>
      - PG_PORT=<port number for Postgres, default 5432
```

In shared.yml find the variable for `POSTGRES_PASSWORD` and set it to the desired password for the Postgres user.

Log in to the server running the Zoomdata Postgres instance and create the "alerts" user in PostgreSQL, where "db_password" is the same as defined in the POSTGRES_PASSWORD variable in shared.yml:

```
sudo -u postgres -H psql -c "CREATE USER alerts WITH PASSWORD 'db_password'"
sudo -u postgres -H psql -c "CREATE DATABASE \"alerts\" WITH OWNER alerts"

Start the containers
`docker-compose up -d`

The containers will re-build and start.  The services that use the database will perform the migration to create the required tables.
