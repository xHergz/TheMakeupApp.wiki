# Table of Contents
1. [Documentation Templates](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#documentation-templates)
    - [Function/Stored Procedure Documentation](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#functionstored-procedure-documentation)
    - [Table/View Documentation](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#tableview-documentation)
    - [Data/Test Data Documentation](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#datatest-data-documentation)
2. [Data](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#data)
    - [System_Configuration Data](#system_configuration-data)
    - [Session_Action Data](#session_action-data)
    - [User_Action Data](#user_action-data)
3. [Functions](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#functions)
    - [DoesSessionOwnUser](#doessessionownuser)
    - [IsUserDisplayNameAvailable]()
    - [IsUserEmailAvailable](#isuseremailavailable)
4. [Stored Procedures](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#stored-procedures)
    - [CreateSession](#createsession)
    - [CreateUser](#createuser)
    - [DeactivateSession](#deactivatesession)
    - [DeactivateUser](#deactivateuser)
    - [UpdateUser](#updateuser)
    - [LogSessionCreation](#logsessioncreation)
    - [LogSessionDeactivation](#logsessiondeactivation)
    - [LogUserCreation](#logusercreation)
    - [LogUserDeactivation](#loguserdeactivation)
    - [LogUserUpdate](#loguserupdate)
5. [Tables](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#tables)
    - [Session](#session)
    - [Session_Action](#session_action)
    - [Session_Log](#session_log)
    - [System_Configuration](#system_configuration)
    - [User](#user)
    - [User_Action](#user_action)
    - [User_Log](#user_log)
6. [Test Data](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#test-data)
7. [Views](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#views)
    - [FullSessionLog](#fullsessionlog)
    - [FullUserLog](#fulluserlog)
# Documentation Templates
## Function/Stored Procedure Documentation
```
## Function/Stored Procedure Name
##### Parameters:
Name|Type|Required
----|----|--------
_paramName|VARCHAR(50)|yes
##### Returns:
Name|Type
----|----
returnValue|INT
```
## Table/View Documentation
```
## Table/View Name
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
Table_Id|INT|No|Yes|No|No
```
## Data/Test Data Documentation
```
## Table for Data Name
##### Data:
Column1|Column2|Column3|Column4
-------|-------|-------|-------
Hello|Some|Test|Data
```
# Data
Static Data to be included in a fresh deployment of the database.
## System_Configuration Data
##### Data:
Config_Key|Config_Value
----------|------------
DefaultDaysUntilSessionExpires|1
## Session_Action Data
##### Data:
Session_Action_Id|Description
-----------------|------------
1|Create
2|Deactivate
## User_Action Data
##### Data:
User_Action_Id|Description
--------------|------------
1|Create
2|Update
3|Deactivate
# Functions
Functions of the database.
## DoesSessionOwnUser
##### Parameters:
Name|Type|Required
----|----|--------
_sessionKey|VARCHAR(256)|yes
_userId|INT|yes
##### Returns:
Name|Type
----|----
returnValue|BOOLEAN
## IsUserDisplayNameAvailable
##### Parameters:
Name|Type|Required
----|----|--------
_displayName|VARCHAR(50)|yes
##### Returns:
Name|Type
----|----
returnValue|BOOLEAN
## IsUserEmailAvailable
##### Parameters:
Name|Type|Required
----|----|--------
_email|VARCHAR(256)|yes
##### Returns:
Name|Type
----|----
returnValue|BOOLEAN
# Stored Procedures
Stored Procedures of the database.
## CreateSession
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_userId|INT|yes
IN|_ipAddress|VARCHAR(45)|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
New_Session_Key|VARCHAR(256)
## CreateUser
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_email|VARCHAR(256)|yes
IN|_passwordHash|VARCHAR(256)|yes
IN|_displayName|VARCHAR(50)|yes
IN|_firstName|VARCHAR(100)|yes
IN|_lastName|VARCHAR(100)|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
New_User_Id|INT
## DeactivateSession
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionKey|VARCHAR(256)|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## DeactivateUser
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionKey|VARCHAR(256)|yes
IN|_userId|VARCHAR(256)|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## CreateUser
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionKey|VARCHAR(256)|yes
IN|_userId|INT|yes
IN|_email|VARCHAR(256)|yes
IN|_passwordHash|VARCHAR(256)|yes
IN|_displayName|VARCHAR(50)|yes
IN|_firstName|VARCHAR(100)|yes
IN|_lastName|VARCHAR(100)|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## LogSessionCreation
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionId|INT|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## LogSessionDeactivation
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionId|INT|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## LogUserCreation
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionId|INT|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## LogUserDeactivation
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionId|INT|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
## LogUserUpdate
##### Parameters:
Direction|Name|Type|Required
---------|----|----|--------
IN|_sessionId|INT|yes
IN|_columnName|VARCHAR(100)|yes
IN|_oldValue|VARCHAR(256)|yes
IN|_newValue|VARCHAR(256)|yes
##### Returns:
Name|Type
----|----
Result|SMALLINT
# Tables
Tables of the database.
## Session
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
Session_Id|INT|No|Yes|No|No
User_Id|INT|No|No|Yes (User -> User_Id)|No
Session_Key|VARCHAR(256)|No|No|No|Yes
Created|DATETIME|No|No|No|No
Expires|DATETIME|Yes|No|No|No
Ip_Address|VARCHAR(45)|No|No|No|No
Active|BOOLEAN|No|No|No|No
## Session_Action
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
Session_Action_Id|SMALLINT|No|Yes|No|No
Description|VARCHAR(100)|No|No|No|No
## Session_Log
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
Session_Log_Id|INT|No|Yes|No|No
Session_Id|INT|No|No|Yes (Session -> Session_Id)|No
Session_Action_Id|SMALLINT|No|No|Yes (Session_Action -> Session_Action_Id)|No
Timestamp|DATETIME|No|No|No|No
## System_Configuration
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
System_Configuration_Id|INT|No|Yes|No|No
Config_Key|VARCHAR(100)|No|No|No|Yes
Config_Value|VARCHAR(50)|No|No|No|No
## User
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
User_Id|INT|No|Yes|No|No
Email|VARCHAR(256)|No|No|No|Yes
Password_Hash|VARCHAR(256)|No|No|No|No
Display_Name|VARCHAR(50)|No|No|No|Yes
First_Name|VARCHAR(100)|No|No|No|No
Last_Name|VARCHAR(100)|No|No|No|No
Active|BOOLEAN|No|No|No|No
## User_Action
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
User_Action_Id|SMALLINT|No|Yes|No|No
Description|VARCHAR(100)|No|No|No|No
## User_Log
##### Schema:
Column|Type|Null|Primary Key|Foreign Key|Unique
------|----|----|-----------|-----------|------
User_Log_Id|INT|No|Yes|No|No
Session_Id|INT|No|No|Yes (Session -> Session_Id)|No
User_Action_Id|SMALLINT|No|No|Yes (User_Action -> User_Action_Id)|No
Timestamp|DATETIME|No|No|No|No
Message|VARCHAR(500)|No|No|No|no
# Test Data
Test data that can be added to the database to run testing.
# Views
Views of the database.
## Full_Session_Log
##### Schema:
Column|Type|Origin Table
------|----|------------
Session_Log_Id|INT|Session_Log
Timestamp|DATETIME|Session_Log
Session_Id|INT|Session_Log
User_Id|INT|Session
Display_Name|VARCHAR(50)|User
Session_Action_Id|SMALLINT|Session_Log
Description|VARCHAR(100)|Session_Action
Session_Key|VARCHAR(256)|Session
Ip_Address|VARCHAR(45)|Session
## Full_User_Log
##### Schema:
Column|Type|Origin Table
------|----|------------
User_Log_Id|INT|User_Log
Timestamp|DATETIME|User_Log
User_Id|INT|Session
Display_Name|VARCHAR(50)|User
User_Action_Id|SMALLINT|User_Log
Description|VARCHAR(100)|User_Action
Message|VARCHAR(500)|User_Log
Session_Key|VARCHAR(256)|Session
Ip_Address|VARCHAR(45)|Session