# General Idea
Ponder is a language for specifying security and management policies for distributed systems. It is a declarative, object-oriented language for specifying different types of policies, for grouping policies into roles and relationships, and then defining configurations of roles and relationships as management structures. Ponder can be used to specify security policies with role-based access control, as well as general-purpose management policies.

# Goals
* A policy is a rule that can be used to change the behavior of a system. 
* Allowing the behavior and strategy of the management system to be changed **without re-coding the managers** (by separating policies from the managers that interpret them)
* Policies can be disabled or replaced **without shutting down the system**

# Supported Policy Types
### Authorisation
Authorisation policies are essentially security policies related to access-control and specify what activities a subject is permitted or forbidden to do, to a set of target objects. They are designed to protect target objects so are interpreted by access control agents or the run-time systems at the target system. 
### Obligation 
Obligation policies specify what activities a subject must do to a set of target objects and define the duties of the policy subject. Obligation policies are triggered by events and are normally interpreted by a manager agent at the subject. 
### Refrain 
Refrain policies specify what a subject must refrain from doing and are similar to negative authorisation policies but are interpreted by the subject. 
### Delegation
Delegation policies specify which actions subjects are allowed to delegate to others. A delegation policy thus specifies an authorisation to delegate. 
### Composite 
Composite policies are used to group a set of related policy specifications within a syntactic scope with shared declarations in order to simplify the policy specification task for large distributed systems. Four types of composite policies are provided: groups, roles, relationships and management structures. 
### Constraints
Constraints can be specified to limit the applicability of policies based on time or values of the attributes of the objects to which the policy refers. 
### Meta-policies
Meta-policies are policies about which policies can coexist in the system or what are permitted attribute values for a valid policy. For example, a semantic conflict may arise if there are two policies which increase and decrease bandwidth allocation when the same event occurs, or a conflict of duty may arise if there is a policy permitting the same manager to both sign cheques and authorise payment.

# Annotated Base-Class Diagram
![](https://github.com/29Esther/quarter-project/blob/resources/pic1.png)