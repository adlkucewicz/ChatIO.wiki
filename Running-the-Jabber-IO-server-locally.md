# Prerequisites
1. Java 11 must be installed and configured in your chosen IDE.
2. You must have an instance of [MySQL](https://dev.mysql.com/downloads/workbench/) configured. I'd advise creating a local schema for development. There's no need to populate any tables or other constraints - Spring will do this automatically at runtime.

# Setup
In `src/resources/application.properties`, inject the settings for your local MySQL instance here. **Make sure you never commit these changes to the repository.** Example shown below:

```
spring.jpa.database-platform=org.hibernate.dialect.MySQL5InnoDBDialect
spring.jpa.hibernate.ddl-auto=update
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/jabber-io-dev
spring.datasource.username=root
spring.datasource.password=[redacted]
```

Make sure your MySQL instance is running. You can check this in MySQL workbench or check for a `mysqld.exe` program running on your computer (assuming you're using Windows).

You should then be free to run `JabberApp`. Spring should handle the rest for you.