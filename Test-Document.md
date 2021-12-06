# Prerequisite
1. start the authorization application, instructions can be found [here](https://github.com/29Esther/quarter-project/wiki/Authorization-Server-Setting).
2. start the verification application using the following command under the root folder:
```
cd jwt-resource-server 
mvn clean spring-boot:run
```
3. install the integration test tool - [Postman](https://www.postman.com/downloads/).

# Policy config file
The security policy config file is "policies.txt" under the resource folder of the application. Once the security service is active, the config file will be loaded and converted to policy maps. The intermediate parse tree and the maps are also output to a file "output.txt". The content of the two files is shown in the following.
```
inst refrain GradeManagementRefPolicy {
    subject <Authentication> /student;
    target <Class> /CourseRegistrationService;
    action updateGrade();
}

inst auth+ GradeManagementPolicy0{
    subject <Authentication> /lec;
    target <Class> /CourseRegistrationService;
    action updateGrade();
}

inst auth+ GradeManagementPolicy1{
    subject <Authentication> /ta;
    target <Class> /CourseRegistrationService;
    action updateGrade();
}

inst auth+ GradeManagementPolicy2{
    subject <Authentication> /student;
    target <Class> /CourseRegistrationService;
    action updateGrade();
}

inst auth+ GradeManagementPolicy3{
    subject <Authentication> /admin;
    target <Class> /CourseRegistrationService;
    action updateGrade();
}

inst auth+ courseManagementPolicy{
    subject <Authentication> /admin;
    target <Class> /CourseRegistrationService;
    action createCourse(), updateCourse(), deleteCourse();
}

inst auth+ courseRegistrationPolicy{
    subject <Authentication> /student;
    target <Class> /CourseRegistrationService;
    action createCourseRegistration(), deleteCourseRegistration();
}

inst auth+ userManagementPolicy{
    subject <Authentication> /admin;
    target <Class> /UserEventHandler;
    action modify();
}

inst auth- GradeManagementPolicy4{
    subject <Authentication> /admin;
    target <Class> /CourseRegistrationService;
    action updateGrade();
}

inst auth+ filter1 {
    subject <Authentication> /lec;
    target <Class> /CourseRegistrationService;
    action VideoConf(BW, Priority)
    { in BW=2 ; in Priority=3 ;}
    if (inUCDavis()) {in BW=3; in Priority = 1;}
}
```
Listing x. The input policies.
```
Start
 PolicyStatement
  Instance
  RefrainPolicy
   Refrain
   PolicyName:GradeManagementRefPolicy
   Subject
    Type:<Authentication>
    Domain:/guest
   Target
    Type:<Class>
    Domain:/CourseRegistrationService
   Action:createCourseRegistration()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:GradeManagementPolicy0
    Subject
     Type:<Authentication>
     Domain:/lec
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    ActionList
     Action:updateGrade()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:GradeManagementPolicy1
    Subject
     Type:<Authentication>
     Domain:/ta
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    ActionList
     Action:updateGrade()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:GradeManagementPolicy3
    Subject
     Type:<Authentication>
     Domain:/admin
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    ActionList
     Action:updateGrade()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:courseManagementPolicy
    Subject
     Type:<Authentication>
     Domain:/admin
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    ActionList
     Action:createCourse()
     Action:updateCourse()
     Action:deleteCourse()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:courseRegistrationPolicy
    Subject
     Type:<Authentication>
     Domain:/student
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    ActionList
     Action:createCourseRegistration()
     Action:deleteCourseRegistration()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:userManagementPolicy
    Subject
     Type:<Authentication>
     Domain:/admin
    Target
     Type:<Class>
     Domain:/UserEventHandler
    ActionList
     Action:modify()
 PolicyStatement
  Instance
  AuthPolicy
   AuthMinusPolicyContent
    AuthMinus
    PolicyName:GradeManagementPolicy4
    Subject
     Type:<Authentication>
     Domain:/admin
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    Action
     ActionList
      Action:updateGrade()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:courseRegistrationPolicy
    Subject
     Type:<Authentication>
     Domain:/student
    Target
     Type:<Class>
     Domain:/CourseRegistrationController
    ActionList
     Action:createCourseRegistration()
     Action:deleteCourseRegistration()
 PolicyStatement
  Instance
  AuthPolicy
   AuthPlusPolicyContent
    AuthPlus
    PolicyName:filter1
    Subject
     Type:<Authentication>
     Domain:/lec
    Target
     Type:<Class>
     Domain:/CourseRegistrationService
    ActionFilter
     ActionName:VideoConf
     ActionIn
      ParameterName:BW
      ParameterValue:2
      ParameterName:Priority
      ParameterValue:3
     ActionCondition
      Action:inUCDavis()
     ActionIn
      ParameterName:BW
      ParameterValue:3
      ParameterName:Priority
      ParameterValue:1
Authorization Map: 
{CourseRegistrationService#_#createCourse: [admin]}
{UserEventHandler#_#modify: [admin]}
{CourseRegistrationService#_#updateCourse: [admin]}
{CourseRegistrationController#_#createCourseRegistration: [student]}
{CourseRegistrationService#_#updateGrade: [lec,ta]}
{CourseRegistrationService#_#deleteCourseRegistration: [student]}
{CourseRegistrationService#_#deleteCourse: [admin]}
{CourseRegistrationController#_#deleteCourseRegistration: [student]}
{CourseRegistrationService#_#createCourseRegistration: [student]}
Refrain Map: 
{CourseRegistrationService#_#createCourseRegistration: [guest]}
```
Listing x. The intermediate parse tree and the permission maps.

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

