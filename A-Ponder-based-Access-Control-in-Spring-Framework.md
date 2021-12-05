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
* [A controller class](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/src/main/java/com/ucd/ecs235/client/controller/CourseRegistrationController.java)
* [A service class](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/src/main/java/com/ucd/ecs235/client/service/CourseRegistrationService.java#L23)
* [A repo class](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/src/main/java/com/ucd/ecs235/client/repo/CourseRepo.java#L10)
* [A repositoryEventHandler](https://github.com/29Esther/quarter-project/blob/main/jwt-resource-server/src/main/java/com/ucd/ecs235/client/repo/service/UserEventHandler.java#L17)
* Other beans may also be supported

## Comparison
Using the service class as an example, we could see the difference with and without the Ponder library.
![comparison](https://github.com/29Esther/quarter-project/blob/resources/comparasion.png?raw=true)

# Implementation
## The Ponder “Compiler”

This Ponder compiler supports three kinds of access control policies: the authentication policies, the information filtering policies, and the refrain policies. The compiler first gets the Ponder specifications from a text file, builds a grammar tree, and then converts the tree to Data Transfer Objects (DTOs).

#### Syntax checking and tree building

In this project, the ponder compiler is developed based on JavaCC and JJTree, which are the parser generator tools and tree-building tools. Skip words and tokens are defined like the following:

```Java
SKIP :
{
  " "
| "\t"
| "\n"
| "\r"
| <"//" (~["\n","\r"])* ("\n"|"\r"|"\r\n")>
| <"/*" (~["*"])* "*" (~["/"] (~["*"])* "*")* "/">
}

TOKEN :
{
  < INSTANCE: "inst">
| < AUTHPlUS: "auth+">
| < AUTHMINUS: "auth-">
| < SUBJECT: "subject">
| < ACTION: "action">
| < ACTIONITEM: ((<STRING>)+("."(<STRING>)+)*"()")>
| < DOMAIN: ("/"(<STRING>)*("/" <STRING>)*)(("+"|"-")"/"(<STRING>)*("/" <STRING>)*)*>
/** more tokens... **/
}
```

Listing 1. Skip words and Tokens.

Java CC supports part of regular expressions and the BNF specifications, it can convert the specifications to a basic compiler, which can perform the semantic checking.  After defining the grammar specifications, JJTree along with Java CC helped parse the specifications into a compiler purely in Java. One example of grammar specifications is shown in Listing 2. The compiler generated by JJTree only has the basic features to print out the grammar tree. The node class of the tree and several syntax classes were modified to convey more information than the syntax name. The node class was also modified to generate lists of policy objects during the recursive traversing of the grammar tree, which is mentioned in the next section.

```Java
/** ... **/
void DomainScopeExpression():
{
    Token t;
}
{
   t = <DOMAIN>
   {
     jjtThis.setName(t.image);
   }
}

void Type():
{
    Token t;
}
{
   t = <TYPE>
   {
     jjtThis.setName(t.image);
   }
}

void Subject():
{}
{
    "subject" [Type()] DomainScopeExpression() ";"
}
/** ... **/
```

Listing 2. Example of the BNF specifications in the project.

#### Converting Ponder Specifications to DTOs

The specifications are defined in a .txt file and in the first step the compiler reads from the .txt file and converted each of the policies into a DTO. Each item in the policy is converted into an attribute of the policy object. The following shows the mapping from the policies to Java Classes:

```Ponder
inst ( auth+ | auth– ) policyName {
    subject [<type>] domain-Scope-Expression ;
    target [<type>] domain-Scope-Expression ;
    action action-list ; 
}
```

```java
public class AuthPolicy {
    private String policyName;
    private boolean authPlus;
    private String subjectType;
    private String subjectDomain;
    private String targetType;
    private String targetDomain;
    private List<String> action;
    
    /** setters **/
    /** getters **/
}
```

Listing 3. Ponder Expression of Authentication Policy and its DTO.

```Ponder
inst ( auth+ | auth– ) policyName {
    subject [<type>] domain-Scope-Expression ;
    target [<type>] domain-Scope-Expression ;
    action actionName { filter }
    filter = [ if condition ] “{” { ( in parameterName = expression ; |
    out parameterName = expression ; |
    result = expression ; ) } “}”
}
```

```Java
public class ActionFilter {
    private String filterName;
    private String subjectType;
    private String subjectDomain;
    private String targetType;
    private String targetDomain;
    private String actionName;
    private String condition;
    private Map<String, String> defaultIn;
    private Map<String, String> in;
    private Map<String, String> out;
    private String result;
    
    /** setters **/
    /** getters **/
}
```

Listing 4. Ponder Expression of Information Filter Policy and its DTO.

```Ponder
inst refrain policyName {
    subject [<type>] domain-Scope-Expression ;
    target [<type>] domain-Scope-Expression ;
    action action; 
}
```

```Java
public class RefrainPolicy {
    private String policyName;
    private String subjectType;
    private String subjectDomain;
    private String targetType;
    private String targetDomain;
    private String action;
    
    /** setters **/
    /** getters **/
}
```

Listing 5. Ponder Expression of Refrain Policy and its DTO.

#### Permission Checking

In the second step, the EnablePonderCheck service gets a list of authentication policy DTOs, a list of information filter policy and a list of refrain policy DTOs. By default, there is no access permission for any target objects to perform the actions. In the init state, the service instantiates two "target&action" to "subject list" maps to store the authorization permissions and refrain permissions in the memory. The service traverses the authentication policy DTOs first and adds and deletes the corresponding permissions to the map. Another map is also generated for refrained actions and subject lists. Then, each time a user performs an action, the system will check whether the user's subject is one of the refrained subjects of the action first. If so, it will deny access. Otherwise, the system will check whether the user is one of the subjects that can perform the action. If not, the system will also deny access to the target's action.

## The Validation App
We used spring boot + PostgreSQL + spring MVC + spring data rest to build the validation app. The main purpose of the app is to validate the library, so we minimized the logic part and emphasis on the different main usage support exploration parts.
#### Class Diagram
![class diagram](https://github.com/29Esther/quarter-project/blob/resources/class-diagram.png?raw=true)
#### Users, Roles, and Actions Mapping
![validate logic](https://github.com/29Esther/quarter-project/blob/resources/validate-logic.jpg?raw=true)

# Test Steps & Results
1. The library will compile the policy configuration into Java Classes, as indicated in [this file](https://github.com/29Esther/quarter-project/blob/main/output.txt).
2. The user obtains a JWT token. You could use any user [mentioned in the above section](https://github.com/29Esther/quarter-project/wiki/A-Ponder-based-Access-Control-in-Spring-Framework#users-roles-and-actions-mapping). And you will get a token with role information claimed(marked in the red box below). Other information can be configured on the KeyCloak admin page.
![jwt](https://github.com/29Esther/quarter-project/blob/resources/jwt.png?raw=true)
3. Using the token to call some APIs. The application will reject/accept the user's requests based on the policy configurations.
#### A successful call
![a successful call](https://github.com/29Esther/quarter-project/blob/resources/a-successful-call.png?raw=true)
#### A forbidden call
![a forbidden call](https://github.com/29Esther/quarter-project/blob/resources/a-forbidden-call.png?raw=true)

[Here for more information on the setting of the authentication server.](https://github.com/29Esther/quarter-project/wiki/Authorization-Server-Setting)
[Here to read all testing cases.](https://github.com/29Esther/quarter-project/wiki/Test-Document)

