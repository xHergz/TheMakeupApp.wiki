# Table of Contents
1. [Documentation Templates](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#documentation-templates)
    - [Function/Stored Procedure Documentation](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#functionstored-procedure-documentation)
    - [Table/View Documentation](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#tableview-documentation)
    - [Data/Test Data Documentation](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#datatest-data-documentation)
2. [Data](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#data)
    - [System_Configuration Data](#system_configuration-data)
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
5. [Tables](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#tables)
    - [Session](#session)
    - [System_Configuration](#system_configuration)
    - [User](#user)
6. [Test Data](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#test-data)
7. [Views](https://github.com/xHergz/TheMakeupApp/wiki/Database-Documentation#views)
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
# Test Data
Test data that can be added to the database to run testing.
# Views
Views of the database.