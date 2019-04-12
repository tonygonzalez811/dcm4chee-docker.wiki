
## Use [Docker Compose](https://docs.docker.com/compose)

Alternatively to [Docker Command Line](#use-docker-commandline) one may use
[Docker Compose](https://docs.docker.com/compose/) to take care for starting all 3 containers:

1. ##### (Optional) Create system groups and users with particular group and user IDs used by the archive services as descripted [above](#optional-create-system-groups-and-users-with-particular-group-and-user-ids-used-by-the-archive-services-on-the-host).

2. ##### Specify the services in a configuration file `docker-compose.yml` (e.g.):

    ```yaml
    version: "3"
    services:
      ldap:
        image: dcm4che/slapd-dcm4chee:2.4.44-16.0
        logging:
          driver: json-file
          options:
            max-size: "10m"
        ports:
          - "389:389"
        env_file: docker-compose.env
        volumes:
          - /etc/localtime:/etc/localtime:ro
          - /etc/timezone:/etc/timezone:ro
          - /var/local/dcm4chee-arc/ldap:/var/lib/ldap
          - /var/local/dcm4chee-arc/slapd.d:/etc/ldap/slapd.d
      db:
        image: dcm4che/postgres-dcm4chee:11.2-16
        logging:
          driver: json-file
          options:
            max-size: "10m"
        ports:
          - "5432:5432"
        env_file: docker-compose.env
        volumes:
          - /etc/localtime:/etc/localtime:ro
          - /etc/timezone:/etc/timezone:ro
          - /var/local/dcm4chee-arc/db:/var/lib/postgresql/data
      arc:
        image: dcm4che/dcm4chee-arc-psql:5.16.0
        logging:
          driver: json-file
          options:
            max-size: "10m"
        ports:
          - "8080:8080"
          - "8443:8443"
          - "9990:9990"
          - "11112:11112"
          - "2575:2575"
        env_file: docker-compose.env
        environment:
          WILDFLY_CHOWN: /opt/wildfly/standalone /storage
          WILDFLY_WAIT_FOR: ldap:389 db:5432
        depends_on:
          - ldap
          - db
        volumes:
          - /etc/localtime:/etc/localtime:ro
          - /etc/timezone:/etc/timezone:ro
          - /var/local/dcm4chee-arc/wildfly:/opt/wildfly/standalone
          - /var/local/dcm4chee-arc/storage:/storage
    ```

3. ##### Specify the environment variables in the referenced file `docker-compose.env` (e.g.):
    ```INI
    STORAGE_DIR=/storage/fs1
    POSTGRES_DB=pacsdb
    POSTGRES_USER=pacs
    POSTGRES_PASSWORD=pacs
    ```

4. ##### Create and start the 3 containers by invoking
    ```console
    $ docker-compose -p dcm4chee up -d
    Creating network "dcm4chee_default" with the default driver
    Creating dcm4chee_ldap_1 ... 
    Creating dcm4chee_db_1 ... 
    Creating dcm4chee_ldap_1
    Creating dcm4chee_db_1 ... done
    Creating dcm4chee_arc_1 ... 
    Creating dcm4chee_arc_1 ... done
    ```
    in the directory containing `docker-compose.yml` and `docker-compose.env`.

5. ##### You may stop all 3 containers by:

    ```console
    $ docker-compose -p dcm4chee stop
    Stopping dcm4chee_arc_1  ... done
    Stopping dcm4chee_db_1   ... done
    Stopping dcm4chee_ldap_1 ... done
    ```

    and start all 3 containers again by:

    ```console
    $ docker-compose -p dcm4chee start
    Starting db   ... done
    Starting ldap ... done
    Starting arc  ... done
    ```

6. ##### You may stop and delete all 3 containers by
    ```console
    $ docker-compose -p dcm4chee down
    Stopping dcm4chee_arc_1  ... done
    Stopping dcm4chee_db_1   ... done
    Stopping dcm4chee_ldap_1 ... done
    Removing dcm4chee_arc_1  ... done
    Removing dcm4chee_db_1   ... done
    Removing dcm4chee_ldap_1 ... done
    Removing network dcm4chee_default
    ```