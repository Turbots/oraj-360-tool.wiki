# Project Architecture

We've decided to implement a microservices architecture for the 360 tool. This might seem like (and most probably is) overkill for an application of this size, but think of it as a nice reference implementation of a microservice architecture based on Spring Boot/Cloud and the netflix stack (http://netflix.github.io/#repo).

For the front-end of the application we've chosen to work with AngularJS and Bootstrap. The front-end uses Bower and Grunt for dependency management and build automation.

## Microservices
### What are microservices?
A great article explaining what microservices are, can be found at http://martinfowler.com/articles/microservices.html

In the second paragraph of that article the following is said:  
_the microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API. These services are built around business capabilities and independently deployable by fully automated deployment machinery. There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies._

### Our solution
#### General
In our case, the microservices architecture translates into the creation of multiple Spring boot applications which will be tackling certain business concepts. These applications will contain REST api's with support for hypermedia (level 3 in Richardson maturity level). 

Creating REST services alone however, isn't enough. Employing a microservices architecture brings along a certain level of complexity. Best practices and design patterns have been established to handle these complexities and implementations of these solutions are available nowadays. We will be relying heavily on the netflix stack for providing us with operational components to help solve this. 

The most common best practices in microservice architecture and the libraries used to implement these are listed in the table below:
<table>
<tr><th>Operational Component</th><th>Provider</th></tr>
<tr><td>Service Registry</td><td>Netflix Eureka</td></tr>
<tr><td>Edge Server</td><td>Netflix Zuul</td></tr>
<tr><td>Circuit breaker</td><td>Netflix Hystrix</td></tr>
<tr><td>Monitoring</td><td>Netflix Hystrix Dashboard and Netflix Turbine</td></tr>
<tr><td>Dynamic routing and loadbalancing</td><td>Netflix Ribbon</td></tr>
<tr><td>Centralized config</td><td>Spring cloud config</td></tr>
</table>

#### Project structure

We chosen maven as our build and dependency management tool. We've created a project with a main pom.xml file which handles our dependency management and specifies the modules that are part of the application.
Each module basically corresponds to a microservice (spring-boot application) or an operational component used to manage our microservices.
You can find this pom.xml file [here](https://github.com/Turbots/oraj-360-tool/blob/master/backend/threesixtytool/pom.xml).

At the time of writing, these are the modules currently available:
* **config-server**: Centralized config server using Spring Cloud config
* **service-registry**: Service registry using Spring Boot/Cloud and Netflix Eureka
* **zuul**: Edge server and centralized entrypoint using Netflix Zuul
* **hystrix**: Circuit breaker using Netflix Hystrix
* **turbine**: Circuit breaker streams aggregator. Basically a Dashboard where all circuit breaker monitoring data is aggregated into 1 view. Based on Netflix Turbine.
* **admin**: Central administration application allowing us to view and manage all deployed microservices using Spring Cloud Admin.
* **common-utils**: Common utils shared by all microservices.
* **common-model**: Common model objects shared by all microservices. NOTE: Normally each microservice manages it's own domain objects. It's no best practice to share domain objects between microservices as this adds a certain level of coupling to the services. However, we chose to do this anyway for simple and general objects such as Address.
* **person-service**: Microservice handling person business logic
* **timeline-service**: Microservice handling timeline events business logic.

#### Useful resources
* microservices article Martin Fowler: http://martinfowler.com/articles/microservices.html
* great series of blogposts: http://callistaenterprise.se/blogg/teknik/2015/04/10/building-microservices-with-spring-cloud-and-netflix-oss-part-1/
* Bootiful microservices with Josh Long: https://www.youtube.com/watch?v=my3yr8Arq2g
* Bootiful microservices with Josh Long (v2 VJUG webinar): https://www.youtube.com/watch?v=pMPsf9LI8kk
* Book Rest in Practice (ISBN 978-0-596-80582-1)
* Spring cloud documentation: http://projects.spring.io/spring-cloud/docs/1.0.1/spring-cloud.html
* Spring boot documentation: http://docs.spring.io/spring-boot/docs/1.2.3.RELEASE/reference/htmlsingle/

### Development environment
#### Containerization
Another complexity that is being added to the project is due to the fact that there are so many microservices with their potentially very different development environments. To prevent each developer from having to install numerous applications, we decided to use containers and virtual machines which are automatically being provisioned.
To accomplish this, we used Vagrant and Docker. 
More details on how we've applied these containerisation tools can be found in our [[Getting up and running]]

#### Useful documentation
* Vagrant documentation: https://docs.vagrantup.com/v2/
* Docker documentation: https://docs.docker.com/
* Vagrant & docker microservices example git project: https://github.com/ewolff/microservice

## Front-end
### Tech stack

#### Yeoman
The front-end application will be developed using HTML5 technologies. The front-end was generated using a Yeoman Angular generator. This generator will generate an entire angular project for you. It will also create a best practice file structure which allows for extensibility and maintainability.
After the initial project creation, Yeoman can also be used to generate additional parts of your code (controllers, routes, directives, etc...).

* Yeoman can be downloaded [here](http://yeoman.io/)
* The Yeoman Angular generator can be found [here](https://github.com/yeoman/generator-angular)

#### CSS3 & SASS
The front-end application will make extensive use of CSS3. SASS will be used as CSS pre-processor to allow us to work hierarchically, use variables in CSS, etc...

More information in SASS can be found [here](http://sass-lang.com/)

#### Bower
Bower is a Javascript package manager. It allows us to configure our dependencies (other Javascript libraries) in a json-file called `.bowerrc`. When running `bower install` these dependencies will be downloaded for us.

More information on Bower can be found [here](http://bower.io/)

#### Grunt
Grunt is a taskrunner. 
It's also very useful during development as it can serve your application on localhost. Also, all your projectfiles are being watched and in case of changes, these changes are immediately reflected in your application being served by Grunt.

More information on Grunt can be found [here](http://gruntjs.com/)