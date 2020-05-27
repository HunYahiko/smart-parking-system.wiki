# Getting started

***
# Back-end application
## 1. Install the database
1. Install PostgreSQL 10.
2. Create a database using pgAdmin tool included with PostgreSQL or DBeaver which is more user-friendly and quite versatile.
3. Create a schema in your database called <b>smart_parking</b>.

## 2. Run the project.
1. Install IntelliJ IDEA, any version.
2. Make sure Maven will resolve and download all of the dependencies.
3. Make some adjustments to <b>application.properties</b> file regarding database connection configuration, which is located in <b>..sps-backend\\src\\main\\resources</b>
    - Set connection URL to match your created database and schema: `spring.datasource.url=jdbc:postgresql://localhost:5432/<your database name>?currentSchema=smart_parking`
    - Set your database username and password <br>
`spring.datasource.username=<your database username>` <br>
`spring.datasource.password=<your database password>`
4. For the logging to run, you must set a System Environment Variable named <b>SPS_DIR</b>, otherwise a default path is set which could make things go wrong. After the variable is set, <b>restart</b> the IDE, or the variable will not be seen.
5. Run the project.
6. To test some of the REST API endpoints, you can navigate to http://localhost:8080/swagger-ui.html and enter into search field "/v3/api-docs", all the other endpoints are blocked. You will need a token for most of endpoints, so generate yourself one using a default user: "username: user, password: user". In the right corner, you will find authentication button, where you should input the returned token.


# Front-end application.
## Run the project.
1. You can use an IDE if you want (WebStorm), but you can do just fine without one.
2. Install latest version of NodeJS and npm.
3. Install latest version of Angular CLI (latest version is 9.1.x)
4. Go to sps-frontend directory, and open a CMD.
5. Run command "npm install" to install all the required libraries locally.
6. Run command "ng serve" to run the application. When it is up, navigate to <b>localhost:4200/</b>
7. Since front-end is for administrators only, please log in with <b> u:admin p:admin</b>
