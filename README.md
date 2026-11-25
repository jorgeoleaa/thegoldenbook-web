# The Golden Book · Web Store

Server-rendered online store of **The Golden Book**, a platform for selling new and antique books. Visitors can browse and search the catalogue; registered customers can manage their cart, place orders, review books and edit their profile. Built on the Jakarta EE web stack with the business logic delegated to the shared [middleware](https://github.com/jorgeoleaa/thegoldenbook-middleware).

## Highlights

- **MVC with Servlets and JSP**: servlets act as controllers, JSP/JSTL views render the pages.
- **Public and private areas**: separate controllers for anonymous and signed-in users, protected by an authentication filter.
- **Request pipeline built on servlet filters**: authentication, language selection, request logging and parameter sanitisation.
- **Internationalisation** in Spanish, English and Italian, with the language chosen per user.
- **Session and cookie management**, server-side validation and centralised error codes.
- **Continuous integration** with a Maven-based GitLab CI pipeline.

## Structure

```
src/main
├── java
│   ├── controller   servlets (public and private areas, images)
│   ├── filter       authentication, language, logging, parameters
│   └── utils        sessions, cookies, routing, validation, i18n
└── webapp
    ├── public       catalogue, book detail, login, signup
    ├── private      cart, orders, profile
    └── WEB-INF      configuration and translations
```

## Tech stack

Java · Servlets · JSP / JSTL · jQuery · MySQL · Log4j 2 · JUnit 5 · Maven · GitLab CI

## Running locally

Requirements: JDK, Maven, a servlet container (e.g. Tomcat) and MySQL.

1. Build and install the [middleware](https://github.com/jorgeoleaa/thegoldenbook-middleware) into your local Maven repository.
2. Configure the database and mail settings in `thegoldenbook-cfg.properties`.
3. Build the WAR and deploy it to your servlet container:
   ```bash
   mvn clean package
   ```

## Related repositories

- [thegoldenbook-middleware](https://github.com/jorgeoleaa/thegoldenbook-middleware): business and data-access layer
- [thegoldenbook-rest-api](https://github.com/jorgeoleaa/thegoldenbook-rest-api): REST API (JAX-RS)
- [thegoldenbook-spa](https://github.com/jorgeoleaa/thegoldenbook-spa): single-page web client (React)
- [thegoldenbook-desktop](https://github.com/jorgeoleaa/thegoldenbook-desktop): back-office desktop app (Swing)
