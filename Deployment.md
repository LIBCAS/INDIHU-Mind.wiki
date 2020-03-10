# Deployment

## Prerequsities:

  - JRE 8, JAVA_HOME environment variable set to the JRE root folder
  - Database server
  - Solr

## Server configuration

### Steps before first run:

  - Create an database and user with role that can create tables
  - Start Solr
  - Create application.properties file next to jar
  
### add following configurations:

  - `spring.datasource.url= jdbc:postgresql://{$db.url}:{$db.port}/{db.name}` an appropriate url for jdbc
  - `spring.datasource.username={$db.username}` a name chosen for created db server
  - `spring.datasource.password={$db.password}` a password for given username
  - `spring.datasource.driver-class-name= org.postgresql.Driver` driver for given db server communication
  - `spring.jpa.database-platform= cz.inqool.uas.db.org.hibernate.dialect.PostgreSQL9Dialect` dependent on db server
  - `security.jwt.secret=` secret hash to use in security for verification
  - `file.path=` folder to save local attachment files
  - `spring.servlet.multipart.max-file-size= 10240KB` maximum allowed file size of local attachment
  - `spring.servlet.multipart.max-request-size= 10250KB` max allowed size + buffer for API requests
  - `vzb.index.endpoint=` url with port of running Solr
  - `vzb.quota.kbPerUser=` max allowed quota for local attachment files of one user in total