# Default Configuration
We have an exported configuration file [here](https://github.com/29Esther/quarter-project/blob/main/jwt-auth-server/src/main/resources/realm.json). 

It provides the following content:
* **a realm 'ecs235'** 
![realm](https://github.com/29Esther/quarter-project/blob/resources/realm.png?raw=true)
* **a client 'jwtClient'** 
![client](https://github.com/29Esther/quarter-project/blob/resources/clients.png?raw=true)
* **some users** 
![users](https://github.com/29Esther/quarter-project/blob/resources/users.png?raw=true)

You could alter this .json file directly or you could use the admin page provided by [KeyCloak](https://github.com/29Esther/quarter-project/wiki/Keycloak).

# Start the App
```
cd jwt-auth-server
mvn clean spring-boot:run
```
The application will start on http://localhost:8083/auth/.

# Enter the Admin Page
Click the 'Administration Console' tile on the main page or use this link http://localhost:8083/auth/admin/.
```
Username: admin
Password: admin
```
When you open the page, you should be able to see the 'ecs235' realm by default. If not, you could try to import the configuration by yourself. Detailed guides can be found [here](https://github.com/29Esther/quarter-project/wiki/Authorization-Server-Setting#export--import-the-configuration-file).

# Config the Client 
#### Check roles
![roles](https://github.com/29Esther/quarter-project/blob/resources/roles.png?raw=true)

#### See user in the role
![single role](https://github.com/29Esther/quarter-project/blob/resources/single-role.png?raw=true)

#### Assign user to a client role
![role assignment](https://github.com/29Esther/quarter-project/blob/resources/role-assignment.png?raw=true)


# Export / Import the Configuration File
#### Export
![export](https://github.com/29Esther/quarter-project/blob/resources/export.png?raw=true)

#### Import
![import](https://github.com/29Esther/quarter-project/blob/resources/import.png?raw=true)

# Getting a JWT token
In this project, you can send a Post request to http://localhost:8083/auth/realms/ecs235/protocol/openid-connect/token with an x-www-form-urlencoded in data. The form contains the following information:
```
grant_type:password
username:{{username}} // username you set in the above section
password:{{password}} // user password in the above section
client_id:jwtClient
client_secret:{{client_secret}} // Go to Client->jwtClient(Account)->Credentials and press generate secret to get one.
```
Then, a response with a token of that user will be returned. The token should be put in the HTTP header when you call the API like the following:
```
Content-Type:application/json
Authorization:bearer {{user_token}}
```
A cURL example is provided below:
```
curl --location --request POST 'http://localhost:8083/auth/realms/ecs235/protocol/openid-connect/token' \
--header 'Authorization: Basic and0Q2xpZW50OjcxZjZhMGZmLWFkNTItNGQzMy1iNDY4LWJiYzQ4Y2NlNDkzOQ==' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=password' \
--data-urlencode 'client_id=jwtClient' \
--data-urlencode 'username=admin1' \
--data-urlencode 'password=admin1'
```