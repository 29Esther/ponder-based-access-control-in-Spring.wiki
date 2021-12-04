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

# Reference
* N. Damianou, N. Dulay, E. Lupu, and M. Slo-man, *“The ponder Policy specification Language”*, Proceedings of Int’l Wksp on Policies for Distributed systems and networks, UK, 2001, pp 88-106.
* Damianou, N., N. Dulay, E. Lupu, and M. Sloman, *“Ponder: A Language for Specifying Security and Management Policies for Distributed Systems”*, The Language Specification - Version 2.2. Research Report DoC 2000/1, Imperial College of Science Technology and Medicine, Department of Computing, London, 3 April, 2000.
* Tonti, G., Bradshaw, J. M., Jeffers, R., Montanari,R., Suri, N., Uszok, A.: *Semantic web languages for policy representation and reasoning: A comparison of KAoS, Rei and Ponder*. In: The Semantic Web – ISWC 2003. Vol LNCS 2870/2003.419-437