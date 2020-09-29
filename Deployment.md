# Prerequsities
- JRE 8 (JAVA_HOME in PATH)
- PostgreSQL installed
  - Create an database and user with role that can create tables (user, password, databse name will be provided to app through application.yml)
- Solr 7.7.X (solr/bin in PATH)
  - create two cores:
    - 'uas'
    - 'card'
      - Card core requires schema + config; therefore copy them from source code folder to folder where core is installed and remove default managed-schema

### Commands to alter card core as an **EXAMPLE** (modify for a targeted system)
  - `cp ./src/main/resources/index/schema.xml /solr/server/solr/card/conf/schema.xml`
  - `cp ./src/main/resources/index/solrconfig.xml /solr/server/solr/card/conf/solrconfig.xml`
  - `rm -f /solr/server/solr/card/conf/managed-schema`

# Application.properties configuration
- Create application.properties file next to jar
- add following configurations:
  - `env=deploy` set the environment to deploy
  - `spring.datasource.url= jdbc:postgresql://{$db.url}:{$db.port}/{db.name}` an appropriate url for jdbc
  - `spring.datasource.username={$db.username}` a name chosen for created db server
  - `spring.datasource.password={$db.password}` a password for given username
  - `spring.jpa.database-platform=org.hibernate.dialect.PostgreSQL9Dialect` dependent on db server
  - `spring.servlet.multipart.max-file-size=10MB` max file size allowed to upload to server
  - `spring.servlet.max-request-size=10250KB` max multipart/form-data request size, used to reject requests with large files (10MB from max-file-size + 10KB buffer for request fields)
  - `security.jwt.secret=` secret hash to use in security for verification
  - `vzb.index.endpoint=` url pointing to running solr (e.g. `http://localhost:8983/solr`)
  - `vzb.token.expirationTime=` number of minutes for how long is password reset token alive
  - `vzb.quota.kbPerUser=`  allowed storage per user in kilobytes, used for uploading attachments
  - `vb.marc.pdf-name=` name of generated pdf for citations, without .pdf extension
