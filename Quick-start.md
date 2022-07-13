## Necessary tools

* Curl \
`sudo apt-get install -y curl`
* Git  \
`sudo apt-get install -y git`
* Java JDK 17  \
`sudo apt install openjdk-17-jdk`
* Maven       \
 `sudo apt-get install maven`
* [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
* [NodeJS 16.x](https://nodejs.org/en/download/)
* Yarn \
 `curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -`\
 `sudo apt-get install nodejs`

## Create ReactJS project

`yarn create vite frontend --template react-ts`

:memo: [Datepicker](https://github.com/Hacker0x01/react-datepicker)

`yarn add react-datepicker@4.8.0 @types/react-datepicker@4.4.2`

```
import DatePicker from "react-datepicker";
import "react-datepicker/dist/react-datepicker.css";
```

```
<DatePicker
    selected={new Date()}
    onChange={(date: Date) => {}}
    className="dsmeta-form-control"
    dateFormat="dd/MM/yyyy"
/>
```

> React Hook useState to keep date state

`const date = new Date(new Date().setDate(new Date().getDate() - 365));`

## Create Spring Boot project

Create Spring Boot project in Spring Initializr with the following dependencies:
* Web
* JPA
* H2
* Security

Adjust in the pom.xml file:

```
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-resources-plugin</artifactId>
	<version>3.1.0</version><!--$NO-MVN-MAN-VER$ -->
</plugin>
```

