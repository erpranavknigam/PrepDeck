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

## UserPreferences

|**Field Name**       | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|---------------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id                   | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|UserId               | Int           | No            | Foreign Key           | Yes             |                   |
|Theme                | Int           | No            |                       | Yes             | Default- 0        |
|PreferredLanguage    | nvarchar(50)  | Yes           |                       | No              |                   |
|EmailNotification    | Bool          | No            |                       | Yes             | Default- True     |
|MobileNotification   | Bool          | No            |                       | Yes             | Default- False    |
|WhatsappNotification | Bool          | No            |                       | Yes             | Default- False    |
|NotificationFrequency | Int           | No            |                       | Yes             | Default- Weekly   |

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
|Description     | nvarchar(500) | No            |                       | Yes             |               |
|CreatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |

## Tags

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|TagName         | nvarchar(50)  | No            | Unique                | Yes             |               |
|Description     | nvarchar(500) | No            |                       | Yes             |               |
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

## Questions

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionDesc    | nvarchar(max) | No            |                       | Yes             |               |
|InputFormat     | nvarchar(max) | No            |                       | Yes             |               |
|OutputFormat    | nvarchar(max) | No            |                       | Yes             |               |
|Constraints     | nvarchar(max) | No            |                       | Yes             |               |
|SampleInput     | nvarchar(max) | No            |                       | Yes             |               |
|SampleOutput    | nvarchar(max) | No            |                       | Yes             |               |
|Explanation     | nvarchar(max) | No            |                       | Yes             |               |
|Difficulty      | int           | No            |                       | Yes             | Can be 0,1,2  |
|CreatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |

## Hints

|**Field Name**  | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id              | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId      | Int           | No            | Foreign Key           | Yes             |               |
|HintText        | nvarchar(max) | No            |                       | Yes             |               |
|CreatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn       | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy       | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress| nvarchar(45)  | No            |                       | Yes             |               |

## RelatedQuestions

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |               |
|RelatedQuestionId| Int           | No            | Foreign Key           | Yes             |               |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |

## Discussion

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |               |
|Content          | nvarchar(max) | No            |                       | Yes             |               |
|ParentContentId  | int           | Yes           | Self Referencing FK   | No              |               |
|UserId           | Int           | No            | Foreign Key           | Yes             |               |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |

## Solutions

|**Field Name**     | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-------------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id                 | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId         | Int           | No            | Foreign Key           | Yes             |               |
|UserId             | Int           | No            | Foreign Key           | Yes             |               |
|Code               | nvarchar(max) | Yes           |                       | No              |               |
|ProgrammingLanguage| nvarchar(30)  | Yes           |                       | No              |               |
|HasPassed          | bit           | No            |                       | Yes             | Default- False|
|HasSubmitted       | bit           | No            |                       | Yes             | Default- False|
|SubmittedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedOn          | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy          | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress   | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn          | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy          | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress   | nvarchar(45)  | No            |                       | Yes             |               |

## SubmissionHistory

|**Field Name**     | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-------------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id                 | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId         | Int           | No            | Foreign Key           | Yes             |               |
|UserId             | Int           | No            | Foreign Key           | Yes             |               |
|Code               | nvarchar(max) | Yes           |                       | No              |               |
|ProgrammingLanguage| nvarchar(30)  | Yes           |                       | No              |               |
|HasPassed          | bit           | No            |                       | Yes             | Default- False|
|HasSubmitted       | bit           | No            |                       | Yes             | Default- False|
|SubmittedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|ExecutionTimeInMs  | BigInt        | No            |                       | Yes             | Default- Today|
|CreatedOn          | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy          | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress   | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn          | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy          | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress   | nvarchar(45)  | No            |                       | Yes             |               |

## Bookmarks

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId       | Int           | No            | Foreign Key,          | Yes             |               |
|UserId           | Int           | No            | Foreign Key,          | Yes             |               |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |

## QuestionTopics

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |               |
|TopicId          | Int           | No            | Foreign Key           | Yes             |               |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |

## QuestionTags

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |               |
|TagId            | Int           | No            | Foreign Key           | Yes             |               |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |

## QuestionCompanies

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**    |
|-----------------|---------------|---------------|-----------------------|-----------------|---------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1) |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |               |
|CompanyId        | Int           | No            | Foreign Key           | Yes             |               |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today|
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |               |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |               |

## UserQuestionAttempted

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |                   |
|UserId           | Int           | No            | Foreign Key           | Yes             |                   |
|Attempts         | Int           | No            |                       | Yes             | Default- 0        |
|TimeSpentInSec   | BigInt        | Yes           |                       | No              |                   |
|LastAttempted    | Datetime      | Yes           |                       | No              |                   |
|Status           | Int           | No            |                       | Yes             | Default- Unsolved |
|BestAttemptedId  | Int           | No            | Foreign Key           | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## DailyChallenges

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |                   |
|ChallangeDate    | DateTime      | No            |                       | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## DailyChallengesUsers

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|DailyChallengeId | Int           | No            | Foreign Key           | Yes             |                   |
|UserId           | Int           | No            | Foreign Key           | Yes             |                   |
|CompletedOn      | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## Achievements

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|Achievement      | nvarchar(250) | No            |                       | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## UserAchievements

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|AchievementId    | Int           | No            | Foreign Key           | Yes             |                   |
|UserId           | Int           | No            | Foreign Key           | Yes             |                   |
|AchievedOn       | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## Quizzes

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuizName         | nvarchar(250) | No            | Unique                | Yes             |                   |
|Description      | nvarchar(max) | No            |                       | Yes             |                   |
|DurationInMinutes| Int           | No            |                       | Yes             |                   |
|StartDate        | Datetime      | No            |                       | Yes             |                   |
|EndDate          | Datetime      | No            |                       | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## QuizQuestions

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuestionText     | nvarchar(max) | No            | Unique                | Yes             |                   |
|Type             | Int           | No            |                       | Yes             | Default- MCQ(0)   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## QuizQuestionMapping

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuizId           | Int           | No            | Foreign Key           | Yes             |                   |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## QuizQuestionOptions

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |                   |
|OptionText       | nvarchar(500) | No            |                       | Yes             |                   |
|IsCorrect        | bool          | No            |                       | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## QuizAttempts

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuizId           | Int           | No            | Foreign Key           | Yes             |                   |
|UserId           | Int           | No            | Foreign Key           | Yes             |                   |
|StartedOn        | Datetime      | No            |                       | Yes             |                   |
|CompletedOn      | Datetime      | No            |                       | Yes             |                   |
|Score            | Float         | No            |                       | Yes             |                   |
|Percentage       | Float         | No            |                       | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |

## QuizAttemptAnswers

|**Field Name**   | **Datatype**  | **Is Null**   | **Constraint**        | **Is Required** | **Others**        |
|-----------------|---------------|---------------|-----------------------|-----------------|-------------------|
|Id               | Int           | No            | Primary Key, Unique   | Yes             | Identity(1,1)     |
|QuizAttemptId    | Int           | No            | Foreign Key           | Yes             |                   |
|QuestionId       | Int           | No            | Foreign Key           | Yes             |                   |
|SelectedOptionId | int           | No            | Foreign Key           | Yes             |                   |
|CreatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|CreatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|CreatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
|UpdatedOn        | Datetime      | No            |                       | Yes             | Default- Today    |
|UpdatedBy        | nvarchar(250) | No            |                       | Yes             |                   |
|UpdatorIpAddress | nvarchar(45)  | No            |                       | Yes             |                   |
