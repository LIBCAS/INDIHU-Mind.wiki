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
    - Create 2 live and 2 test cores:
        - start Solr on port: `solr start -p 8983` (the same port as declared in application property file)
        - copy these 2 folders into `{installed-solr-folder}/server/solr/configsets`:
            - `src/main/resources/index/indihu-mind-card-managed/`
            - `src/main/resources/index/indihu-mind-managed/`
        - start creating cores (2 above mentioned configsets must be in the .../solr/configsets folder)
            - `solr create -c uas -d indihu-mind-managed`
            - `solr create -c uas-test -d indihu-mind-managed`
            - `solr create -c card -d indihu-mind-card-managed`
            - `solr create -c card-test -d indihu-mind-card-managed`
        - restart Solr server to load newly created cores: `solr restart` or `solr stop -p 8983 && solr start -p 8983`

## BE Build Info:
- Once database and search-engine is set up you can move onto modifying `api/src/main/resources/application.yml`
- Application.yml contains multiple `INSERT_VALUE_HERE` entries
    - `spring.datasource` + `spring.liquibase` properties must be filled according to the created database and user
    - `security.jwt.secret` fill with a password encoded in Base64 format
        - For example, if you choose secret phrase `myStrongSecret` then set the property to Base64 encoded value `bXlTdHJvbmdTZWNyZXQ=`
    - `spring.mail` properties should be filled with credentials for SMTP server that will send automatic emails.
- Other properties, especially ports should be overwritten if necessary (e.g. PostgreSQL or Solr not running on default ports)
- Building the app can be done with maven-wrapper that is shipped with application or with installed maven.
    - `mvn clean package -DskipTests` (skipping tests because some tests are async and false negatives might occur)
- Start the app
    - `mvn spring-boot:run`
    - If application.yml contains property `env=staging` then the database with the index will be wiped and test-data will be created (might fail if Solr or DB are not set up correctly).
- Verify application is running on `localhost:8080/swagger-ui/`, Swagger UI should load if application is correctly running.
    - If test-data was created then DB should contain table `vzb_user` with some rows.
    - With Swagger, you can quickly test login phase
        - use `POST /api/login` to send Base64 encoded `Basic token` (token part is string created by encoding user credentials as `email:password` into Base64 format)
        - test data is created for testing user: `user@vzb.cz` with password `vzb` (`user@vzb.cz:vzb`), Base 64 encoded: `dXNlckB2emIuY3o6dnpi`
            - therefore, use `POST /api/login` with header `Authorization: Basic dXNlckB2emIuY3o6dnpi`. Bearer token should be returned from the server. Use this Bearer token to authorize next requests.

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
