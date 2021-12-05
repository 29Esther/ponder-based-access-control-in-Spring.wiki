# Prerequisite
1. start the authorization application, instructions can be found [here](https://github.com/29Esther/quarter-project/wiki/Authorization-Server-Setting).
2. start the verification application using the following command under the root folder:
```
cd jwt-resource-server 
mvn clean spring-boot:run
```
3. install the integration test tool - [Postman](https://www.postman.com/downloads/).



# Test Cases
## Validate logic diagram & Test cases overview
![validate logic](https://github.com/29Esther/quarter-project/blob/resources/validate-logic.jpg?raw=true)
![test cases overview](https://github.com/29Esther/quarter-project/blob/resources/0_general_result.png?raw=true)

## 1. Admin verification
A user with the role 'admin' is an administrator who **can** manage the system master data, and **cannot** register courses or update students' course grades.

In this part, we will play as an admin user and take the following functions:
* ✅ create / update / delete a student
* ✅ create / update / delete a lecturer
* ✅ create / update / delete a course
* ❌ register a course 

![admin verification overview](https://github.com/29Esther/quarter-project/blob/resources/1_admin_verification.png?raw=true)

## 2. Student verification
The role 'student' indicates that the current user is a student. A student **can** register courses and **cannot** manage the system master data or update students' course grades.

In this part, we will play as a student user and take the following functions:
* ✅ register / unregister a course 
* ❌ update a grade (to get a high grade or give others a bad score)
* ❌ delete a course (for any reason, e.g. they dislike the course or they have a bad grade)

![student verification overview](https://github.com/29Esther/quarter-project/blob/resources/2_student_verification.png?raw=true)

## 3. Lecturer verification
The role 'lec' indicates that the current user is a lecturer. A lecturer **can** update students' course grades and **cannot** manage the system master data or register a course.

In this part, we will play as a lecturer user and take the following functions:
* ✅ update a grade
* ❌ update a course
* ❌ update a student  
* ❌ register a course 

![lecturer verification overview](https://github.com/29Esther/quarter-project/blob/resources/3_lecturer_verification.png?raw=true)

## 4. TA verification
The role 'ta' indicates that the current user is a TA. A ta **can** update students' course grades and **cannot** manage the system master data or register a course.
However, in our scenario, the user 'ta1' is also a student. 

In this part, we will play with the user 'ta1' and take the following functions:
* ✅ update a grade
* ✅ register / unregister a course 
* ❌ create a student (try to use a mock user)
* ❌ update a course

![ta verification overview](https://github.com/29Esther/quarter-project/blob/resources/4_ta_verification.png?raw=true)

## 5. Guest verification
The role 'guest' indicates that the current user is a guest. A guest **can** only view information and **cannot** do any modification. 

In this part, we will play with the user 'guest1' and take the following functions:
* ❌ register a course 
* ❌ update a grade
* ❌ update a course

We also test the case when the user comes with no token. The user should not be able to do anything.
* ❌ register a course 
* ❌ update a grade
* ❌ update a course

![guest verification overview](https://github.com/29Esther/quarter-project/blob/resources/5_guest_verification.png?raw=true)

## 6. Clean work
We clear all the info we created.
![clean work overview](https://github.com/29Esther/quarter-project/blob/resources/6_clean_house.png?raw=true)

