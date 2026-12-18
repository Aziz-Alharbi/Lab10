# Job application API

A Spring Boot lab for job posts, users and job applications.

The three controllers use `/api/v1/post`, `/api/v1/application` and `/api/v1/user`.

## Local development

Use Java 17+ and Maven. Create a disposable MySQL database and set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` before testing. Hibernate updates the schema. Run `mvn test` and `mvn spring-boot:run` from the module directory.

- [Lab10](Lab10/src/main/java)

[Java coursework index](https://github.com/Aziz-Alharbi/Tuwaiq)
