# Introduction
We are building **A Ponder-based Access Control in Spring Framework**.

With the advent of cloud computing technology, security has become increasingly important. There is a booming demand for security experts to guarantee the security of business applications. In the commercial world, a security expert defines the security policy and access control matrix of the different end-users to protect the application from various attacks. Developers focus on the business code to guarantee the functionality of the application. The separation of their job duties posed a new issue in their cooperation.  

# Components Involved
* [Ponder](https://github.com/29Esther/quarter-project/wiki/Ponder)
* [Keycloak](https://github.com/29Esther/quarter-project/wiki/Keycloak)
* [Spring](https://github.com/29Esther/quarter-project/wiki/Spring-Framework)

# Deliverables
Our core delivery is a library. It adopts AOP(*Aspect-oriented programming*) to inject to put an additional security check layer on the existing application. 
There are several advantages over this implementation:
1. It will not affect the original code. With AOP, we could add the extra layer with little cost into the existing application, which supports the reality in Agile Software Development where security is considered after the implementation.
2. Although we call it 'an additional security check layer' as it is out of the programming logic, the code is compiled into the application package, which provides attackers no space to attack. Actually, there is no difference in the run time.
3. It supports flexibility. As the configuration file is separated from the core code, the configuration can be changed anytime with requirements change. In the design, we also leave some space for users to insect their customized checking logic, which provides more convenience and utilization.
4. Policy configurations can be changed without shutting down the service.

## Usage
1. Claim the dependency in the [pom.xml](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/pom.xml#L20)
```
<dependency>
	<groupId>com.ucd.ecs235</groupId>
	<artifactId>ponder-library</artifactId>
	<version>0.1.0-SNAPSHOT</version>
</dependency>
```
2. Provide defined policies in plain text, [an example here](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/src/main/resources/policies.txt)
3. Claim the client id and file name in the [application.properties](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/src/main/resources/application.properties#L23)
```
spring.security.oauth2.resourceserver.jwt.client-id=jwtClient

#error will occur if not defined or wrongly defined with a non-existing file name
ponder.config.file.name=policies.txt
```
4. Add the following annotation to the file that you would like to check
The annotation support the following file type, please check the link to find the usage example:
* Controller class
* Service class
* Repo class
* RepositoryEventHandler class
* Other beans may also be supported

# Implementation

### The Validation App
We used spring boot + PostgreSQL + spring MVC + spring data rest to build the validation app. The main purpose of the app is to validate the library, so we minimized the logic part and emphasis on the different main usage support exploration parts.
#### Class Diagram
![class diagram](https://github.com/29Esther/quarter-project/blob/resources/class-diagram.png?raw=true)
#### Users, Roles, and Actions Mapping
![validate logic](https://github.com/29Esther/quarter-project/blob/resources/validate-logic.png?raw=true)

# Test Steps & Results
1. The library will compile the policy configuration into Java Classes, as indicated in [this file](<tbu:some-link-here>).
2. The user obtains a JWT token. You could use any user [mentioned in the above section](https://github.com/29Esther/quarter-project/wiki/A-Ponder-based-Access-Control-in-Spring-Framework#users-roles-and-actions-mapping). And you will get a token with role information claimed(marked in the red box below). Other information can be configured on the KeyCloak admin page.
![jwt](https://github.com/29Esther/quarter-project/blob/resources/jwt.png?raw=true)
3. Using the token to call some APIs. The application will reject/accept the user's requests based on the policy configurations.
#### A successful call
![a successful call](https://github.com/29Esther/quarter-project/blob/resources/a-successful-call.png?raw=true)
#### A forbidden call
![a forbidden call](https://github.com/29Esther/quarter-project/blob/resources/a-forbidden-call.png?raw=true)

[Here for more information on the setting of the authentication server.](https://github.com/29Esther/quarter-project/wiki/Authorization-Server-Setting)

[Here for more information on the testing cases of the authentication server.](https://github.com/29Esther/quarter-project/wiki/Test-Document)

