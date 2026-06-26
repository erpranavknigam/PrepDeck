# Database Design

## Users

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|FirstName       | nvarchar(255) | No            |                       | Yes             |               |
|LastName        | nvarchar(255) | No            |                       | Yes             |               |
|Email           | nvarchar(255) | No            | Unique                | Yes             |               |
|PhoneNumber     | nvarchar(20)  | No            | Unique                | Yes             |               |
|Gender          | tinyint       | No            |                       | Yes             |               |
|PasswordHash    | nvarchar(500) | No            |                       | Yes             |               |
|PhotoUrl        | nvarchar(500) | yes           |                       | No              |               |
|College         | nvarchar(500) | yes           |                       | No              |               |
|Company         | nvarchar(500) | yes           |                       | No              |               |
|IsActive        | Bool          | No            |                       | Yes             | Default- True |
|IsDeleted       | Bool          | No            |                       | Yes             | Default- False|
|IsBlocked       | Bool          | No            |                       | Yes             | Default- False|
|BlockReason     | nvarchar(500) | Yes           |                       | No              |               |
|CreatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|IsEmailVerified | bit           | No            |                       | Yes             | Default-false |
|IsPhoneVerified | bit           | No            |                       | Yes             | Default-false |

## Roles

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|RoleName        | nvarchar(20)  | No            |                       | Yes             |               |
|Description     | nvarchar(500) | No            |                       | Yes             |               |

## Permissions

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|PermissionName  | nvarchar(100) | No            |                       | Yes             |               |

## RolePermissions

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|RoleId          | int           | No            | Foreign Key (PK)      | Yes             | Unique        |
|PermissionId    | int           | No            | Foreign Key (PK)      | Yes             | Unique        |

## UserRoles

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|UserId          | int           | No            | Foreign Key (PK)      | Yes             | Unique        |
|RoleId          | int           | No            | Foreign Key (PK)      | Yes             | Unique        |

## AuditLogs

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|UserId          | Int           | No            | Foreign Key           | Yes             |               |
|Action          | nvarchar(500) | No            |                       | Yes             |               |
|Entity          | nvarchar(50)  | No            |                       | Yes             |               |
|EntityId        | Int           | No            |                       | Yes             |               |
|Timestamp       | Datetime      | No            |                       | Yes             |               |
|IpAddress       | nvarchar(45)  | No            |                       | Yes             |               |

## Topics

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|TopicName       | nvarchar(50)  | No            | Unique                | Yes             |               |
|Description     | nvarchar(50)  | No            |                       | Yes             |               |
|CreatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |

## Companies

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|CompanyName     | nvarchar(100) | No            | Unique                | Yes             |               |
|CreatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |