# System Requirements Specification

## 1. Introduction
This document describes the requirements for development of a system to manage investigation cases for a bureau of paranormal events.
 
## 2. Scope
The System Will be a complete tool for all members of this bureau, offering functionalities for agents, departments, cases, persons of interest in cases, and field reports, along others that can be added to project along the development.
 
## 3. Functional Requirements
The funcional requirements describes the main functionalities that the system will offer to users. 
* For all data stored in database, created by users, if a wrong register needs to be removed permanently, it will need a direct request to database administrator, with approval from the director of the bureau.

Here are the features of the system: 

### 3.1. Agents Management
* The user can create, edit and search agents of the bureau;
* Personal and professional data of the agent need to be stored in database; 

### 3.2. Departments Management
* The user can create, edit and search departments of the bureau;
* data to bê stored in database needs to involve department history, geographical location, members (active or not, within positions at department), hierarchy among other departments;
* The System cannot remove an department, instead, the department will be marked as inactive

### 3.3. Persons of Interest
* The user can create, edit and search persons of interest of the bureau, with any involvement at any investigation case. One person of interest can appear in more than one case;
* data to bê stored in database needs to involve personal and professional data, criminal records (need to inform in case of none), photo files, and current status of the person (free, jailed, death, missing, etc;
* Geolocation data of current address of person, work and home needs to be stored, along other geopoints.

### 3.4. Investigation Cases (a.k.a. Cases)
* The user can create, edit and search cases of the bureau;
* data to be stored in database needs to involve initial motivation of the case, designated agents, know victims (if any), perpetrator (if any), a list of know damages of public property (if any), along estimated financial ammount of all of these damages (just the total, not by every property);
* Geolocation data of any coordinates of interest in case;
* System needs to dispose a way of only the agents inside the case create history notes of the case, along field reports, both with possibility to attach photos at every note/report.

## 4. Non-Functional Requirements 
Beyond functional requirements there are non-functional requirements to be considerate:
### 4.1. Security
The System need to ensure the security of user data, implementing cryptography and authentication. Only the principal director and the department director and it’s associates can access all personal data of an agent.
Only the department director (and not the associates) can start as investigation case. At start, the department director need to choose which agents will be designated to the case, and an email will be send to the agent acknowledgment. After started, principal director of the bureau, the department director, the associates and designated agents can search, read and change it’s contents.
Close a investigation case can be executed by any agent in bureau, an email will be send to principal and department director about it’s close. if the principal or department director thinks the investigation needs to continue, they can reopen the investigation. At this possibility, an email needs to be send to designated agents. 
The case can show a person status for every person involved into case, from bureau or external (person of interest)
### 4.2. Performance
* The System interface needs to be responsive, with minimum load times to ensure to user a fluid experience.
### 4.3. Reliability
The System needs to be robusta and fail resistant, minimizing the risk of data loss. 
### 4.4. Scalability
* The System must be capable of scale for a crescent number of users and data along the development and use, since the bureau are constantly increasing the agents quantities.
## 5. Final Considerations 
This requirements document will serve as a guide for the development of the X-Files cases management system. It is essential that all the features described are implemented in order to meet the needs of users and provide a satisfactory experience for the person assisted.