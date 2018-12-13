## pom.xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>com.microsoft.sqlserver</groupId>
            <artifactId>mssql-jdbc</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency> 

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>


## application.properties

### mysql

`spring.datasource.url=jdbc:mysql://localhost:3306/db_example`

`spring.datasource.username=springuser`

`spring.datasource.password=ThePassword`

`spring.jpa.hibernate.ddl-auto=create`

### postgres

`spring.datasource.url=jdbc:postgresql://localhost:5433/sbapp_db`

`spring.datasource.username=springuser`

`spring.datasource.password=ThePassword`

`spring.jpa.hibernate.ddl-auto=create`

### ms sql server

`spring.datasource.url=jdbc:sqlserver://localhost;databaseName=springbootdb`

`spring.datasource.username=springuser`

`spring.datasource.password=ThePassword`

`spring.jpa.hibernate.ddl-auto=create`