## :white_check_mark: Requirements

* Git 
* Java JDK 17 
* Maven 
* [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
* [NodeJS 16.x](https://nodejs.org/en/download/)
* Yarn 

> See [installations guide](https://github.com/devsuperior/sds-dsmeta/tree/main/_instalacao)

## :checkered_flag: Starting

* Clone this project\
`git clone https://github.com/jocile/dsmeta`

### Access Front-end

1 Access the terminal\
`cd dsmeta/frontend`

2 Install dependencies\
`yarn`

3 Run the project front-end\
`yarn dev`

> The local frontend server will initialize in the browser: <http://localhost:3000>

## Access Back-end

1 Access the terminal\
`cd catalog/backend`

2 Run the project backend\
`./mvnw spring-boot:run`

> and in-memory H2 database will be initialized in http://localhost:8080/h2-console