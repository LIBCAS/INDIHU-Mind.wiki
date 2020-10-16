# Application
## Info
Application consists of Front-End (web folder) and Back-End (api folder). FE is written in React and BE in Java (Spring Boot framework).
Third-party tools for BE are: database (PostgreSQL) and search-engine/index (Solr).
## BE Tools
- JDK/JRE 11 (JAVA_HOME in PATH)
- Latest PostgreSQL (version 13.0 at the time of writing this how-to)
- Solr 8.6.X (solr/bin in PATH)

## BE Build Prerequisites
- PostgreSQL
    - Create a database and user with a role that can create tables (user, password, database-name will be provided to app through application.yml)
- Solr
    - Create 2 cores (necessary for running the app):
        - `uas`
            - UAS core is using pre-populated managed-schema; therefore replace it with managed-schema file from app resources folder
        - `card`
            - Card core requires schema + config; therefore copy them from source code folder to folder where core is installed and remove default managed-schema.
        - Resource folder with necessary index files: `api/src/main/resources/index/`
    - Create another "test" cores (useful for testing, otherwise tests would wipe live data in cores mentioned above)
        - `uas-test`
        - `card-test`
        - Replace `schema.xml`, `solrconfig.xml` and `managed-schema` as you did with regular `uas` and `card` cores.
        - Names of cores can be different, but you must as well change them in `api/src/test/resources/application.properties`

## BE Build Info:
- Once database and search-engine is set up you can move onto modifying `api/src/main/resources/application.yml`
- Application.yml contains multiple `INSERT_VALUE_HERE` entries
    - `spring.datasource` + `spring.liquibase` properties must be filled according to the created database and user
    - `securit.jwt.secret` fill with a password encoded in Base64 format
    - `spring.mail` properties should be filled with credentials for SMTP server that will send automatic emails.
- Other properties, especially ports should be overwritten if necessary (e.g. PostgreSQL or Solr not running on default ports)
- Building the app can be done with maven-wrapper that is shipped with application or with installed maven.
    - `mvn clean package -DskipTests`
- Start the app
    - `mvn spring-boot:run`
    - If application.yml contains property `env=staging` then the database with the index will be wiped and test-data will be created (might fail if Solr or DB is not set up correctly).
- Verify app is running on `localhost:8080/swagger-ui/`, Swagger UI should load if application is correctly running.
    - If test-data was created then DB should contain table `vzb_user` with row for `user@vzb.cz`.
    - With Swagger, you can quickly test login phase
        - use `POST /api/login` to send Base64 encoded `Basic token` (token part is string created by encoding user credentials as `login:password` into Base64 format)

### Commands to alter card core as an **EXAMPLE** (modify for a targeted system)
  - `cp ./src/main/resources/index/schema.xml /solr/server/solr/card/conf/schema.xml`
  - `cp ./src/main/resources/index/solrconfig.xml /solr/server/solr/card/conf/solrconfig.xml`
  - `rm -f /solr/server/solr/card/conf/managed-schema`

# application.properties (application.yml) info
- Create application.properties file next to jar to override application.yml in src/main/resources
- add following configurations:
  - `env=deploy` set the environment to deploy
  - `spring.datasource.url= jdbc:postgresql://{$db.url}:{$db.port}/{db.name}` an appropriate url for jdbc
  - `spring.datasource.username={$db.username}` a name chosen for created db server
  - `spring.liquibase.user={$db.username}` a name chosen for created db server
  - `spring.datasource.password={$db.password}` a password for given username
  - `spring.liquibase.password={$db.password}` a password for given username
  - `spring.jpa.database-platform=org.hibernate.dialect.PostgreSQL9Dialect` dependent on db server
  - `spring.servlet.multipart.max-file-size=10MB` max file size allowed to upload to server
  - `spring.servlet.max-request-size=10250KB` max multipart/form-data request size, used to reject requests with large files (10MB from max-file-size + 10KB buffer for request fields)
  - `security.jwt.secret=` secret hash to use in security for verification
  - `vzb.index.endpoint=` url pointing to running solr (e.g. `http://localhost:8983/solr`)
  - `vzb.token.expirationTime=` number of minutes for how long is password reset token alive
  - `vzb.quota.kbPerUser=`  allowed storage per user in kilobytes, used for uploading attachments
  - `vb.marc.pdf-name=` name of generated pdf for citations, without .pdf extension
