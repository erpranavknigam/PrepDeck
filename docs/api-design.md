# API Design

## Authentication

1. ### Register User

   #### Endpoint

   **POST** `/api/v1/auth/register`

   ***

   #### Description

   Registers a new user in the PREP DECK platform.

   A successful registration creates a new user account with the **Student** role and stores the password securely using a hashing algorithm.

   ***

   #### Authentication Required

   **No**

   ***

   #### Request Body

   ```json
   {
       "firstName": "Pranavkant",
       "lastName": "Nigam",
       "email": "pranav@example.com",
       "phoneNumber": "9876543210",
       "gender": 1,
       "password": "Password@123",
       "college": "VEC Ambikapur",
       "company": "NTPC"
   }
   ```

   #### Request Body Fields

   | Field       | Type    | Required | Description                     |
   | ----------- | ------- | -------- | ------------------------------- |
   | firstName   | string  | Yes      | User's first name               |
   | lastName    | string  | Yes      | User's last name                |
   | email       | string  | Yes      | Unique email address            |
   | phoneNumber | string  | Yes      | Unique mobile number            |
   | gender      | integer | Yes      | 0 = Female, 1 = Male, 2 = Other |
   | password    | string  | Yes      | User password                   |
   | college     | string  | No       | College name                    |
   | company     | string  | No       | Company name                    |

   ***

   #### Success Response

   **HTTP Status:** `201 Created`

   ```json
   {
       "success": true,
       "message": "User registered successfully."
   }
   ```

   ***

   #### Error Responses

   ##### Email Already Exists

   **HTTP Status:** `409 Conflict`

   ```json
   {
       "success": false,
       "message": "Email already exists."
   }
   ```

   ***

   #### Phone Number Already Exists

   **HTTP Status:** `409 Conflict`

   ```json
   {
       "success": false,
       "message": "Phone number already exists."
   }
   ```

   ***

   #### Validation Failed

   **HTTP Status:** `400 Bad Request`

   ```json
   {
       "success": false,
       "message": "Validation failed.",
       "errors": {
           "email": [
               "Email format is invalid."
           ],
           "password": [
               "Password does not meet security requirements."
           ]
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description                          |
   | ----------- | ------------------------------------ |
   | 201         | User registered successfully         |
   | 400         | Invalid request or validation failed |
   | 409         | Email or phone number already exists |
   | 500         | Internal server error                |

   ***

   #### Validation Rules

   | Field        | Validation                                                                                         |
   | ------------ | -------------------------------------------------------------------------------------------------- |
   | First Name   | Required, maximum 255 characters                                                                   |
   | Last Name    | Required, maximum 255 characters                                                                   |
   | Email        | Required, valid email format, must be unique                                                       |
   | Phone Number | Required, valid phone number, must be unique                                                       |
   | Gender       | Required, valid enum value                                                                         |
   | Password     | Minimum 8 characters, one uppercase letter, one lowercase letter, one digit, one special character |
   | College      | Optional, maximum 500 characters                                                                   |
   | Company      | Optional, maximum 500 characters                                                                   |

2. ### Login User

   #### Endpoint

   **POST** `/api/v1/auth/login`

   ***

   #### Description

   Let a user login in the PREP DECK platform.

   A successful login gives **Student** / **Admin** access to the different features of the platform based on their role.

   ***

   #### Authentication Required

   **No**

   ***

   #### Request Body

   ```json
   {
       "email": "pranav@example.com",
       "password": "9876543210"
   }
   ```

   #### Request Body Fields

   | Field    | Type   | Required | Description              |
   | -------- | ------ | -------- | ------------------------ |
   | email    | string | Yes      | Registered email address |
   | password | string | Yes      |                          |

   ***

   #### Success Response

   **HTTP Status:** `200 OK`

   ```json
       {
       "success": true,
       "accessToken": "...",
       "refreshToken": "..."
       }
   ```

   ***

   #### Error Responses

   ##### Invalid Credentials

   **HTTP Status:** `401 Unauthorized`

   ```json
   {
       "success": false,
       "message": "Validation failed.",
       "errors": {
               "Email or Password is incorrect."
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description                          |
   | ----------- | ------------------------------------ |
   | 200         | User loggedin successfully           |
   | 400         | Invalid request or validation failed |
   | 401         | Invalid email or password            |
   | 500         | Internal server error                |

   ***

   #### Validation Rules

   | Field    | Validation                             |
   | -------- | -------------------------------------- |
   | Email    | Required, must be a valid email format |
   | Password | Required                               |

3. ### Forgot Password

   #### Endpoint

   **POST** `/api/v1/auth/forgotpassword`

   ***

   #### Description

   Sends user a password reset link to their email id if it exists in the system.

   ***

   #### Authentication Required

   **No**

   ***

   #### Request Body

   ```json
   {
       "email": "pranav@example.com"
   }
   ```

   #### Request Body Fields

   | Field    | Type   | Required | Description              |
   | -------- | ------ | -------- | ------------------------ |
   | email    | string | Yes      | Registered email address |
   | password | string | Yes      |                          |

   ***

   #### Success Response

   **HTTP Status:** `200 OK`

   ```json
       {
       "success": true,
       "message": "Password reset link has been sent to your registered email id."
       }
   ```

   ***

   #### Error Responses

   ##### Invalid Credentials

   **HTTP Status:** `400 Bad Request`

   ```json
   {
       "success": false,
       "message": "Validation failed.",
       "errors": {
               "Invalid request"
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description                          |
   | ----------- | ------------------------------------ |
   | 200         | User loggedin successfully           |
   | 400         | Invalid request or validation failed |
   | 500         | Internal server error                |

   ***

   #### Validation Rules

   | Field | Validation                             |
   | ----- | -------------------------------------- |
   | Email | Required, must be a valid email format |

4. ### Reset Password

   #### Endpoint

   **POST** `/api/v1/auth/resetpassword`

   ***

   #### Description

   Let a user change their password using link provided in their email.

   ***

   #### Authentication Required

   **No**

   ***

   #### Request Body

   ```json
   {
       "token": "...",
       "password": "..."
   }
   ```

   #### Request Body Fields

   | Field    | Type   | Required | Description |
   | -------- | ------ | -------- | ----------- |
   | token    | string | Yes      |             |
   | password | string | Yes      |             |

   ***

   #### Success Response

   **HTTP Status:** `200 OK`

   ```json
       {
       "success": true,
       "message": "Password changed successfully"
       }
   ```

   ***

   #### Error Responses

   ##### Invalid Credentials

   **HTTP Status:** `401 Unauthorized`

   ```json
   {
       "success": false,
       "message": "Invalid token.",
       "errors": {
               "Invalid token"
       }
   }
   ```

   ***

   ##### Invalid Credentials

   **HTTP Status:** `400 Bad Request`

   ```json
   {
       "success": false,
       "message": "Validation failed.",
       "errors": {
               "Invalid token"
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description                          |
   | ----------- | ------------------------------------ |
   | 200         | Password Changed successfully        |
   | 400         | Invalid request or validation failed |
   | 401         | Invalid token                        |
   | 500         | Internal server error                |

   ***

   #### Validation Rules

   | Field | Validation                             |
   | ----- | -------------------------------------- |
   | Email | Required, must be a valid email format |

5. ### Logout

   #### Endpoint

   **POST** `/api/v1/auth/logout`

   ***

   #### Description

   User gets logged out.

   ***

   #### Authentication Required

   **Yes**

   ***

   #### Request Body

   **None**

   ***

   #### Success Response

   **HTTP Status:** `200 OK`

   ```json
       {
       "success": true,
       "message": "Logged Out Successfully"
       }
   ```

   ***

   #### Error Responses

   ##### Invalid Credentials

   **HTTP Status:** `401 Unauthorized`

   ```json
   {
       "success": false,
       "message": "Invalid or Expired token.",
       "errors": {
               "Invalid or Expired token"
       }
   }
   ```

   ***

   ##### Invalid Credentials

   **HTTP Status:** `400 Bad Request`

   ```json
   {
       "success": false,
       "message": "Invalid Request.",
       "errors": {
               "Invalid Request"
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description              |
   | ----------- | ------------------------ |
   | 200         | Successfully Logged Out  |
   | 400         | Invalid request          |
   | 401         | Invalid or Expired token |
   | 500         | Internal server error    |

6. ### Refresh Token

   #### Endpoint

   **POST** `/api/v1/auth/refresh-token`

   ***

   #### Description

   Generates a new access token using a valid refresh token, allowing the user to continue using the application without logging in again.

   ***

   #### Authentication Required

   **No**

   ***

   #### Request Body

   ```json
    {
        "refreshToken": "..."
    }
   ```

   ***

   #### Success Response

   **HTTP Status:** `200 OK`

   ```json
       {
           "success": true,
           "accessToken": "...",
           "refreshToken": "..."
       }
   ```

   ***

   #### Error Responses

   ##### Invalid Credentials

   **HTTP Status:** `401 Unauthorized`

   ```json
   {
       "success": false,
       "message": "Invalid or Expired token."
   }
   ```

   ***

   ##### Invalid Credentials

   **HTTP Status:** `400 Bad Request`

   ```json
   {
       "success": false,
       "message": "Invalid Request.",
       "errors": {
               "Invalid Request"
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description                  |
   | ----------- | ---------------------------- |
   | 200         | Token generated successfully |
   | 400         | Invalid request              |
   | 401         | Invalid or Expired token     |
   | 500         | Internal server error        |

7. ### Get User

   #### Endpoint

   **GET** `/api/v1/auth/me`

   ***

   #### Description

   Retrieves the profile details of the currently authenticated user.

   ***

   #### Authentication Required

   **Yes**

   ***

   #### Request Body

   **None**

   ***

   #### Request Header

   Authorization: Bearer `<access_token>`

   ***

   #### Success Response

   **HTTP Status:** `200 OK`

   ```json
       {
           "success": true,
           "message": "User details fetched successfully",
           "data": {
               "id": "1",
               "firstName": "...",
               "lastName": "...",
               "email": "...",
               "role": "..."
           }
       }
   ```

   ***

   #### Error Responses

   ##### Unauthorized

   **HTTP Status:** `401 Unauthorized`

   ```json
   {
       "success": false,
       "message": "Invalid or Expired token."
   }
   ```

   ***

   ##### Invalid Credentials

   **HTTP Status:** `400 Bad Request`

   ```json
   {
       "success": false,
       "message": "Invalid Request.",
       "errors": {
               "Invalid Request"
       }
   }
   ```

   ***

   #### Internal Server Error

   **HTTP Status:** `500 Internal Server Error`

   ```json
   {
       "success": false,
       "message": "An unexpected error occurred."
   }
   ```

   ***

   #### HTTP Status Codes

   | Status Code | Description                       |
   | ----------- | --------------------------------- |
   | 200         | User details fetched successfully |
   | 400         | Invalid request                   |
   | 401         | Invalid or Expired token          |
   | 500         | Internal server error             |

## User Profile

8.  ### View Profile

    #### Endpoint

    **GET** `/api/v1/users/profile`

    ***

    #### Description

    Provides user details to be shown on frontend like First Name, Last Name, Email etc.

    ***

    #### Authentication Required

    **YES**

    ***

    #### Request Body

    **NONE**

    ***

    #### Request Header

    Authorization: Bearer `<access_token>`

    ***

    #### Success Response

    **HTTP Status**: `200 OK`

    ```json
        {
            "success": true,
            "message": "User details fetched successfully",
            "data": {
                "id": "1",
                "firstName": "...",
                "lastName": "...",
                "email": "...",
                "phoneNumber": "...",
                "gender": "...",
                "photoUrl": "...",
                "college": "...",
                "company": "...",
                "role": "...",
            }
        }
    ```

    ***

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or Expired token."
    }
    ```

    ***

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid Request.",
        "errors": {
                "Invalid Request"
        }
    }
    ```

    ***

    #### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ***

    #### HTTP Status Codes

    | Status Code | Description                       |
    | ----------- | --------------------------------- |
    | 200         | User details fetched successfully |
    | 400         | Invalid request                   |
    | 401         | Invalid or Expired token          |
    | 500         | Internal server error             |

9.  ### Update Profile

    #### Endpoint

    **PUT** `/api/v1/users/profile`

    ***

    #### Description

    Let user update their first name, last name, college, company or photo.

    ***

    #### Authentication Required

    **YES**

    ***

    #### Request Body

    ```json
        {
            "firstName": "...",
            "lastName": "...",
            "college": "...",
            "company": "...",
            "photoUrl": "..."
        }
    ```

    ***

    #### Request Header

    Authorization: Bearer `<access_token>`

    ***

    #### Success Response

    **HTTP Status**: `200 OK`

    ```json
        {
            "success": true,
            "message": "User details updated successfully",
        }
    ```

    ***

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or Expired token."
    }
    ```

    ***

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid Request.",
        "errors": {
                "Invalid Request"
        }
    }
    ```

    ***

    #### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ***

    #### HTTP Status Codes

    | Status Code | Description                       |
    | ----------- | --------------------------------- |
    | 200         | User details updated successfully |
    | 400         | Invalid request                   |
    | 401         | Invalid or Expired token          |
    | 500         | Internal server error             |

10. ### Change Password

    #### Endpoint

    **PUT** `/api/v1/users/change-password`

    ***

    Let user change their existing password with a new one.

    ***

    #### Authentication Required

    **YES**

    ***

    #### Request Header

    Authorization: Bearer `<access_token>`

    ***

    #### Request Body

    ```json
        {
            "oldPassword": "...",
            "newPassword": "...",
            "confirmNewPassword": "..."
        }
    ```

    ***

    #### Success Response

    **HTTP Status**: `200 OK`

    ```json
        {
            "success": true,
            "message": "User password updated successfully",
        }
    ```

    ***

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or Expired token."
    }
    ```

    ***

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid old password."
    }
    ```

    ***

    #### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ***

    #### HTTP Status Codes

    | Status Code | Description                        |
    | ----------- | ---------------------------------- |
    | 200         | User password updated successfully |
    | 400         | Invalid old password               |
    | 401         | Invalid or Expired token           |
    | 500         | Internal server error              |

11. ### Update User Preferences

    #### Endpoint

    **PUT** `/api/v1/users/preferences`

    ***

    #### Description

    Updates the authenticated user's application preferences including theme, preferred language, notification channels, and notification frequency.

    ***

    #### Authentication Required

    **YES**

    ***

    #### Request Header

    Authorization: Bearer `<access_token>`

    ***

    #### Request Body

    ```json
    {
        "theme": "dark",
        "preferredLanguage": "English",
        "emailNotification": true,
        "mobileNotification": true,
        "whatsappNotification": false,
        "notificationFrequency": "weekly"
    }
    ```

    ***

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "User preferences updated successfully."
    }
    ```

    ***

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ***

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid preference details."
    }
    ```

    ***

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ***

    #### HTTP Status Codes

    | Status Code | Description                           |
    | ----------- | ------------------------------------- |
    | 200         | User preferences updated successfully |
    | 400         | Invalid preference details            |
    | 401         | Invalid or expired token              |
    | 500         | Internal server error                 |

12. ### Disable Account

    #### Endpoint

    **PUT** `/api/v1/users/account/status`

    ***

    #### Description

    Temporarily disables the authenticated user's account. The account can be reactivated by logging in again.

    ***

    #### Authentication Required

    **YES**

    ***

    #### Request Header

    Authorization: Bearer `<access_token>`

    ***

    #### Request Body

    ```json
        {
            "isActive": false,
            "password": "currentPassword"
        }
    ```

    ***

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Account disabled successfully."
    }
    ```

    ***

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ***

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid Password."
    }
    ```

    ***

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ***

    #### HTTP Status Codes

    | Status Code | Description                   |
    | ----------- | ----------------------------- |
    | 200         | Account disabled successfully |
    | 400         | Invalid password              |
    | 401         | Invalid or expired token      |
    | 500         | Internal server error         |

13. ### Delete Account

    #### Endpoint

    **DELETE** `/api/v1/users/account`

    ***

    #### Description

    Soft deletes the authenticated user's account by marking it as deleted. The user's data remains in the database for auditing and recovery purposes.

    ***

    #### Authentication Required

    **YES**

    ***

    #### Request Header

    Authorization: Bearer `<access_token>`

    ***

    #### Request Body

    ```json
        {
            "password": "..."
        }
    ```

    ***

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Account deleted successfully."
    }
    ```

    ***

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ***

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid Password."
    }
    ```

    ***

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ***

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | ---------------------------- |
    | 200         | Account deleted successfully |
    | 400         | Invalid password             |
    | 401         | Invalid or expired token     |
    | 500         | Internal server error        |

## Questions

14. ### Get Questions

    #### Endpoint

    **GET** ```/api/v1/questions```

    ---

    #### Description

    Retrieves a paginated list of coding questions with support for searching, filtering, and sorting.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter  | Required | Description                              |
    | ---------- | -------- | ---------------------------------------- |
    | page       | No       | Page number (Default: 1)                 |
    | pageSize   | No       | Number of records per page (Default: 10) |
    | search     | No       | Search by question title                 |
    | topic      | No       | Filter by topic                          |
    | company    | No       | Filter by company                        |
    | difficulty | No       | Easy / Medium / Hard                     |
    | status     | No       | Solved / Unsolved                        |
    | bookmarked | No       | true / false                             |
    | sortBy     | No       | popularity / newest / difficulty         |
    | sortOrder  | No       | asc / desc                               |


    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
        {
            "success": true,
            "message": "Questions fetched successfully.",
            "data": {
                "questions": [
                    {
                    "id": 101,
                    "title": "Two Sum",
                    "difficulty": "Easy",
                    "topic": "Arrays",
                    "company": "Amazon",
                    "isSolved": true,
                    "isBookmarked": false
                    }
                ],
                "page": 1,
                "pageSize": 10,
                "totalRecords": 245,
                "totalPages": 25
            }
        }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid query parameters."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                    |
    | ----------- | -------------------------------|
    | 200         | Questions fetched successfully |
    | 400         | Invalid query parameters       |
    | 401         | Invalid or expired token       |
    | 500         | Internal server error          |

15. ### Get Question

    #### Endpoint

    **GET** ```/api/v1/questions/{id}```

    ---

    #### Description

    Retrieves the complete details of a specific coding question, including its description, constraints, examples, hints, related questions, and editorial.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | --------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
        {
            "success": true,
            "message": "Question fetched successfully.",
            "data": {
                
                    "id": 101,
                    "title": "Two Sum",
                    "description": "...",
                    "difficulty": "Easy",
                    "topic": "Arrays",
                    "company": [],
                    "isSolved": true,
                    "isBookmarked": false,
                    "constraints": "",
                    "inputFormat": "",
                    "outputFormat": "",
                    "examples":[
                                    {
                                        "input":"nums=[2,7,11,15], target=9",
                                        "output":"[0,1]",
                                        "explanation":"Because nums[0] + nums[1] == 9."
                                    }
                            ],
                    "editorial": "..."
            }
        }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Invalid Request

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Invalid request."
    }
    ```

    ---

    ##### Invalid Question

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                    |
    | ----------- | -------------------------------|
    | 200         | Question fetched successfully  |
    | 400         | Invalid request                |
    | 404         | Question not found             |
    | 401         | Invalid or expired token       |
    | 500         | Internal server error          |

16. ### Get Hints

    #### Endpoint

    **GET** `/api/v1/questions/{id}/hints`

    ---

    #### Description

    Retrieves all available hints for a specific coding question.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | --------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question |

    ---

    #### Query Parameters

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Hints fetched successfully.",
        "data": {
            "questionId": 101,
            "hints": [
                {
                    "id": 1,
                    "text": "Try using a HashMap."
                },
                {
                    "id": 2,
                    "text": "Store visited numbers while iterating."
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                |
    | ----------- | -------------------------- |
    | 200         | Hints fetched successfully |
    | 401         | Invalid or expired token   |
    | 404         | Question not found         |
    | 500         | Internal server error      |

    ---

17. ### Get Related Questions

    #### Endpoint

    **GET** `/api/v1/questions/{id}/related`

    ---

    #### Description

    Retrieves all coding questions related to the specified question.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | --------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question |

    ---

    #### Query Parameters

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Related questions fetched successfully.",
        "data": {
            "questionId": 101,
            "relatedQuestions": [
                {
                    "id": 102,
                    "title": "Three Sum",
                    "difficulty": "Medium",
                    "topic": "Arrays"
                },
                {
                    "id": 103,
                    "title": "Contains Duplicate",
                    "difficulty": "Easy",
                    "topic": "HashMap"
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                            |
    | ----------- | -------------------------------------- |
    | 200         | Related questions fetched successfully |
    | 401         | Invalid or expired token               |
    | 404         | Question not found                     |
    | 500         | Internal server error                  |


18. ## Get Discussions

    #### Endpoint

    **GET** `/api/v1/questions/{id}/discussions`

    ---

    #### Description

    Retrieves all discussions for a specific coding question with pagination.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | --------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question |

    ---

    #### Query Parameters

    | Parameter | Required | Description                                  |
    | --------- | -------- | -------------------------------------------- |
    | page      | No       | Page number (Default: 1)                     |
    | pageSize  | No       | Number of discussions per page (Default: 10) |
    | sortBy    | No       | newest / oldest                              |
    | sortOrder | No       | asc / desc                                   |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Discussions fetched successfully.",
        "data": {
            "questionId": 101,
            "discussions": [
                {
                    "id": 1,
                    "content": "I solved this using a HashMap.",
                    "user": {
                        "id": 12,
                        "name": "Pranav Nigam",
                        "photoUrl": "profile.png"
                    },
                    "createdOn": "2026-07-09T10:15:00Z",
                    "replyCount": 2
                },
                {
                    "id": 2,
                    "content": "Can anyone explain the time complexity?",
                    "user": {
                        "id": 15,
                        "name": "John Doe",
                        "photoUrl": "john.png"
                    },
                    "createdOn": "2026-07-08T14:30:00Z",
                    "replyCount": 0
                }
            ],
            "page": 1,
            "pageSize": 10,
            "totalRecords": 25,
            "totalPages": 3
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                      |
    | ----------- | -------------------------------- |
    | 200         | Discussions fetched successfully |
    | 401         | Invalid or expired token         |
    | 404         | Question not found               |
    | 500         | Internal server error            |

19. ### Submit Solution

    #### Endpoint

    **POST** `/api/v1/questions/{id}/submit`

    ---

    #### Description

    Submits code for a coding question, executes it against the test cases, and records the result in the submission history. Also auto-saves the code as a draft on each submission attempt.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ---------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question  |

    ---

    #### Request Body

    ```json
    {
        "code": "class Solution { ... }",
        "programmingLanguage": "Java"
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Solution submitted successfully.",
        "data": {
            "submissionId": 501,
            "questionId": 101,
            "hasPassed": true,
            "executionTimeInMs": 42,
            "testCasesPassed": 15,
            "totalTestCases": 15,
            "submittedOn": "2026-07-31T10:15:00Z"
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "code": [
                "Code cannot be empty."
            ],
            "programmingLanguage": [
                "Programming language is required."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                     |
    | ----------- | -------------------------------- |
    | 200         | Solution submitted successfully  |
    | 400         | Validation failed                |
    | 401         | Invalid or expired token          |
    | 404         | Question not found                |
    | 500         | Internal server error             |

20. ### Toggle Bookmark

    #### Endpoint

    **POST** `/api/v1/questions/{id}/bookmark`

    ---

    #### Description

    Bookmarks or removes the bookmark for a coding question for the authenticated user.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ---------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question  |

    ---

    #### Request Body

    ```json
    {
        "isBookmarked": true
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Question bookmarked successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                       |
    | ----------- | ----------------------------------|
    | 200         | Bookmark updated successfully     |
    | 401         | Invalid or expired token          |
    | 404         | Question not found                |
    | 500         | Internal server error             |

21. ### Post Discussion Comment

    #### Endpoint

    **POST** `/api/v1/questions/{id}/discussions`

    ---

    #### Description

    Adds a new discussion comment or a reply to an existing comment on a coding question.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ---------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question  |

    ---

    #### Request Body

    ```json
    {
        "content": "I solved this using a HashMap.",
        "parentCommentId": null
    }
    ```

    #### Request Body Fields

    | Field           | Type    | Required | Description                                    |
    | --------------- | ------- | -------- | ----------------------------------------------- |
    | content         | string  | Yes      | Text content of the comment                     |
    | parentCommentId | integer | No       | Id of the parent comment, if this is a reply     |

    ---

    #### Success Response

    **HTTP Status:** `201 Created`

    ```json
    {
        "success": true,
        "message": "Comment posted successfully.",
        "data": {
            "id": 26,
            "questionId": 101,
            "content": "I solved this using a HashMap.",
            "parentCommentId": null,
            "user": {
                "id": 12,
                "name": "Pranav Nigam",
                "photoUrl": "profile.png"
            },
            "createdOn": "2026-07-31T10:15:00Z"
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "content": [
                "Content cannot be empty."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | ----------------------------- |
    | 201         | Comment posted successfully   |
    | 400         | Validation failed             |
    | 401         | Invalid or expired token      |
    | 404         | Question not found             |
    | 500         | Internal server error          |

## Dashboard

22. ### Get Dashboard Stats

    #### Endpoint

    **GET** `/api/v1/dashboard/stats`

    ---

    #### Description

    Retrieves the summary statistics cards shown on the student dashboard.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Dashboard stats fetched successfully.",
        "data": {
            "totalSolved": 128,
            "currentStreak": 7,
            "mockInterviewsCount": 4,
            "averageScorePercentage": 78.5,
            "totalQuizzesAttempted": 12
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                       |
    | ----------- | -----------------------------------|
    | 200         | Dashboard stats fetched successfully |
    | 401         | Invalid or expired token             |
    | 500         | Internal server error                |

23. ### Get Skill Progress

    #### Endpoint

    **GET** `/api/v1/dashboard/skill-progress`

    ---

    #### Description

    Retrieves the authenticated user's progress broken down by topic, shown as the Skill Progress widget on the dashboard.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Skill progress fetched successfully.",
        "data": {
            "skills": [
                {
                    "topic": "Arrays",
                    "solved": 40,
                    "total": 60,
                    "masteryPercentage": 66.7
                },
                {
                    "topic": "Dynamic Programming",
                    "solved": 12,
                    "total": 50,
                    "masteryPercentage": 24.0
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Skill progress fetched successfully   |
    | 401         | Invalid or expired token              |
    | 500         | Internal server error                 |

24. ### Get Next Practice Questions

    #### Endpoint

    **GET** `/api/v1/dashboard/next-questions`

    ---

    #### Description

    Retrieves the next set of recommended practice questions for the authenticated user, shown on the dashboard.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter | Required | Description                    |
    | --------- | -------- | -------------------------------|
    | count     | No       | Number of questions (Default: 3) |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Recommended questions fetched successfully.",
        "data": {
            "questions": [
                {
                    "id": 104,
                    "title": "Longest Substring Without Repeating Characters",
                    "difficulty": "Medium",
                    "topic": "Strings"
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                              |
    | ----------- | ------------------------------------------|
    | 200         | Recommended questions fetched successfully |
    | 401         | Invalid or expired token                   |
    | 500         | Internal server error                      |

25. ### Get Recent Activities

    #### Endpoint

    **GET** `/api/v1/dashboard/recent-activities`

    ---

    #### Description

    Retrieves a paginated list of the authenticated user's most recent activities (submissions, quiz attempts, achievements unlocked, bookmarks) for the dashboard.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter | Required | Description                              |
    | --------- | -------- | ------------------------------------------|
    | page      | No       | Page number (Default: 1)                  |
    | pageSize  | No       | Number of records per page (Default: 5)   |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Recent activities fetched successfully.",
        "data": {
            "activities": [
                {
                    "type": "SolutionSubmitted",
                    "description": "Solved \"Two Sum\"",
                    "timestamp": "2026-07-31T09:00:00Z"
                },
                {
                    "type": "QuizAttempted",
                    "description": "Scored 80% in \"Arrays Basics Quiz\"",
                    "timestamp": "2026-07-30T18:20:00Z"
                }
            ],
            "page": 1,
            "pageSize": 5,
            "totalRecords": 32,
            "totalPages": 7
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Recent activities fetched successfully |
    | 401         | Invalid or expired token               |
    | 500         | Internal server error                  |

26. ### Get Today's Challenge

    #### Endpoint

    **GET** `/api/v1/dashboard/daily-challenge`

    ---

    #### Description

    Retrieves today's daily challenge question along with the authenticated user's completion status for it.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Today's challenge fetched successfully.",
        "data": {
            "challengeId": 9,
            "challengeDate": "2026-07-31",
            "question": {
                "id": 118,
                "title": "Merge Intervals",
                "difficulty": "Medium",
                "topic": "Arrays"
            },
            "isCompleted": false
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Challenge Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "No challenge configured for today."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Today's challenge fetched successfully |
    | 401         | Invalid or expired token               |
    | 404         | No challenge configured for today      |
    | 500         | Internal server error                  |

## My Progress

27. ### Get Progress Overview

    #### Endpoint

    **GET** `/api/v1/progress/overview`

    ---

    #### Description

    Retrieves the authenticated user's overall score, this month's score increase, and total practice hours shown at the top of the My Progress page.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Progress overview fetched successfully.",
        "data": {
            "overallScore": 812,
            "scoreIncreasedThisMonth": 46,
            "totalPracticeHours": 63.5
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Progress overview fetched successfully |
    | 401         | Invalid or expired token               |
    | 500         | Internal server error                  |

28. ### Get Weekly Score Trend

    #### Endpoint

    **GET** `/api/v1/progress/weekly-trend`

    ---

    #### Description

    Retrieves the authenticated user's score trend over recent weeks, shown as a line chart on the My Progress page.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter | Required | Description                       |
    | --------- | -------- | -----------------------------------|
    | weeks     | No       | Number of weeks to include (Default: 12) |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Weekly score trend fetched successfully.",
        "data": {
            "trend": [
                { "week": "2026-W28", "score": 60 },
                { "week": "2026-W29", "score": 68 },
                { "week": "2026-W30", "score": 74 }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                            |
    | ----------- | -----------------------------------------|
    | 200         | Weekly score trend fetched successfully  |
    | 401         | Invalid or expired token                 |
    | 500         | Internal server error                    |

29. ### Get Practice Activity Heatmap

    #### Endpoint

    **GET** `/api/v1/progress/heatmap`

    ---

    #### Description

    Retrieves the authenticated user's daily practice activity counts for a given year, shown as a heatmap on the My Progress page.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter | Required | Description                        |
    | --------- | -------- | ------------------------------------|
    | year      | No       | Year to fetch (Default: current year) |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Practice heatmap fetched successfully.",
        "data": {
            "year": 2026,
            "heatmap": [
                { "date": "2026-07-29", "count": 3 },
                { "date": "2026-07-30", "count": 1 },
                { "date": "2026-07-31", "count": 5 }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Practice heatmap fetched successfully |
    | 401         | Invalid or expired token              |
    | 500         | Internal server error                 |

30. ### Get Topic Mastery

    #### Endpoint

    **GET** `/api/v1/progress/topic-mastery`

    ---

    #### Description

    Retrieves the authenticated user's mastery percentage for each topic, shown on the My Progress page.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Topic mastery fetched successfully.",
        "data": {
            "topics": [
                { "topic": "Arrays", "masteryPercentage": 82.0 },
                { "topic": "Graphs", "masteryPercentage": 35.5 }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                       |
    | ----------- | ------------------------------------|
    | 200         | Topic mastery fetched successfully  |
    | 401         | Invalid or expired token            |
    | 500         | Internal server error               |

31. ### Get Achievements

    #### Endpoint

    **GET** `/api/v1/progress/achievements`

    ---

    #### Description

    Retrieves all achievements along with whether the authenticated user has unlocked each one, including streak and milestone achievements.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Achievements fetched successfully.",
        "data": {
            "achievements": [
                {
                    "id": 1,
                    "achievement": "7 Day Streak",
                    "isUnlocked": true,
                    "achievedOn": "2026-07-20T00:00:00Z"
                },
                {
                    "id": 2,
                    "achievement": "100 Questions Solved",
                    "isUnlocked": false,
                    "achievedOn": null
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                        |
    | ----------- | -------------------------------------|
    | 200         | Achievements fetched successfully   |
    | 401         | Invalid or expired token            |
    | 500         | Internal server error               |

## Quiz Module

32. ### Start Quiz

    #### Endpoint

    **POST** `/api/v1/quizzes/attempts`

    ---

    #### Description

    Starts a new quiz attempt for the authenticated user based on the selected topic, difficulty, and number of questions, and returns the quiz questions along with the timer duration.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    ```json
    {
        "topic": "Arrays",
        "difficulty": "Medium",
        "numberOfQuestions": 10
    }
    ```

    #### Request Body Fields

    | Field             | Type    | Required | Description                          |
    | ----------------- | ------- | -------- | -------------------------------------|
    | topic             | string  | Yes      | Topic to generate the quiz from      |
    | difficulty        | string  | Yes      | Easy / Medium / Hard                 |
    | numberOfQuestions | integer | Yes      | Number of questions in the quiz      |

    ---

    #### Success Response

    **HTTP Status:** `201 Created`

    ```json
    {
        "success": true,
        "message": "Quiz started successfully.",
        "data": {
            "attemptId": 77,
            "quizId": 5,
            "durationInMinutes": 15,
            "startedOn": "2026-07-31T10:00:00Z",
            "questions": [
                {
                    "id": 201,
                    "questionText": "What is the time complexity of binary search?",
                    "type": "MCQ",
                    "options": [
                        { "id": 1, "optionText": "O(n)" },
                        { "id": 2, "optionText": "O(log n)" },
                        { "id": 3, "optionText": "O(n^2)" }
                    ]
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "numberOfQuestions": [
                "Not enough questions available for the selected topic and difficulty."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                 |
    | ----------- | ------------------------------|
    | 201         | Quiz started successfully     |
    | 400         | Validation failed             |
    | 401         | Invalid or expired token      |
    | 500         | Internal server error         |

33. ### Get Quiz Attempt

    #### Endpoint

    **GET** `/api/v1/quizzes/attempts/{attemptId}`

    ---

    #### Description

    Retrieves the current state of an in-progress quiz attempt, including remaining time and previously saved answers. Used to resume a paused quiz.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                     |
    | --------- | ------- | -------- | ---------------------------------|
    | attemptId | integer | Yes      | Unique identifier of the attempt |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz attempt fetched successfully.",
        "data": {
            "attemptId": 77,
            "quizId": 5,
            "status": "Paused",
            "remainingTimeInSeconds": 540,
            "questions": [
                {
                    "id": 201,
                    "questionText": "What is the time complexity of binary search?",
                    "type": "MCQ",
                    "options": [
                        { "id": 1, "optionText": "O(n)" },
                        { "id": 2, "optionText": "O(log n)" }
                    ],
                    "selectedOptionId": 2
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Attempt Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz attempt not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                       |
    | ----------- | ------------------------------------|
    | 200         | Quiz attempt fetched successfully   |
    | 401         | Invalid or expired token            |
    | 404         | Quiz attempt not found              |
    | 500         | Internal server error               |

34. ### Save Quiz Answer

    #### Endpoint

    **PUT** `/api/v1/quizzes/attempts/{attemptId}/answers`

    ---

    #### Description

    Saves or updates the selected answer for a question within an in-progress quiz attempt.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                     |
    | --------- | ------- | -------- | ---------------------------------|
    | attemptId | integer | Yes      | Unique identifier of the attempt |

    ---

    #### Request Body

    ```json
    {
        "questionId": 201,
        "selectedOptionId": 2
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Answer saved successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Attempt Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz attempt not found."
    }
    ```

    ---

    ##### Attempt Already Submitted

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Quiz attempt has already been submitted."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Answer saved successfully             |
    | 400         | Quiz attempt has already been submitted |
    | 401         | Invalid or expired token              |
    | 404         | Quiz attempt not found                |
    | 500         | Internal server error                 |

35. ### Pause Quiz

    #### Endpoint

    **PUT** `/api/v1/quizzes/attempts/{attemptId}/pause`

    ---

    #### Description

    Pauses an in-progress quiz attempt and stores the remaining time.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                     |
    | --------- | ------- | -------- | ---------------------------------|
    | attemptId | integer | Yes      | Unique identifier of the attempt |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz paused successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Attempt Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz attempt not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | -------------------------------|
    | 200         | Quiz paused successfully       |
    | 401         | Invalid or expired token       |
    | 404         | Quiz attempt not found         |
    | 500         | Internal server error          |

36. ### Resume Quiz

    #### Endpoint

    **PUT** `/api/v1/quizzes/attempts/{attemptId}/resume`

    ---

    #### Description

    Resumes a previously paused quiz attempt.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                     |
    | --------- | ------- | -------- | ---------------------------------|
    | attemptId | integer | Yes      | Unique identifier of the attempt |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz resumed successfully.",
        "data": {
            "remainingTimeInSeconds": 540
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Attempt Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz attempt not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | -------------------------------|
    | 200         | Quiz resumed successfully      |
    | 401         | Invalid or expired token       |
    | 404         | Quiz attempt not found         |
    | 500         | Internal server error          |

37. ### Submit Quiz

    #### Endpoint

    **POST** `/api/v1/quizzes/attempts/{attemptId}/submit`

    ---

    #### Description

    Finalizes a quiz attempt, evaluates all saved answers, calculates the score, and marks the attempt as completed.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                     |
    | --------- | ------- | -------- | ---------------------------------|
    | attemptId | integer | Yes      | Unique identifier of the attempt |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz submitted successfully.",
        "data": {
            "attemptId": 77,
            "score": 8,
            "percentage": 80.0,
            "completedOn": "2026-07-31T10:15:00Z"
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Attempt Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz attempt not found."
    }
    ```

    ---

    ##### Attempt Already Submitted

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Quiz attempt has already been submitted."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                          |
    | ----------- | --------------------------------------|
    | 200         | Quiz submitted successfully           |
    | 400         | Quiz attempt has already been submitted |
    | 401         | Invalid or expired token              |
    | 404         | Quiz attempt not found                |
    | 500         | Internal server error                 |

38. ### Get Quiz Result

    #### Endpoint

    **GET** `/api/v1/quizzes/attempts/{attemptId}/result`

    ---

    #### Description

    Retrieves the detailed result of a completed quiz attempt, including topic-wise performance and a full review of answers.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                     |
    | --------- | ------- | -------- | ---------------------------------|
    | attemptId | integer | Yes      | Unique identifier of the attempt |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz result fetched successfully.",
        "data": {
            "attemptId": 77,
            "score": 8,
            "correct": 8,
            "incorrect": 1,
            "skipped": 1,
            "percentage": 80.0,
            "timeTakenInSeconds": 620,
            "topicWisePerformance": [
                { "topic": "Arrays", "correct": 5, "total": 6 },
                { "topic": "Strings", "correct": 3, "total": 4 }
            ],
            "reviewAnswers": [
                {
                    "questionId": 201,
                    "questionText": "What is the time complexity of binary search?",
                    "selectedOptionId": 2,
                    "correctOptionId": 2,
                    "isCorrect": true
                }
            ]
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Attempt Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz attempt not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                     |
    | ----------- | -----------------------------------|
    | 200         | Quiz result fetched successfully   |
    | 401         | Invalid or expired token           |
    | 404         | Quiz attempt not found             |
    | 500         | Internal server error              |

## Admin

> Admins authenticate using the same [Login](#login-user) endpoint used by students; the returned token carries the **Admin** role, which grants access to all endpoints below. Every endpoint in this section requires an `Admin` role token — a valid **Student** token receives a `403 Forbidden` response.

39. ### Get Admin Dashboard Stats

    #### Endpoint

    **GET** `/api/v1/admin/dashboard/stats`

    ---

    #### Description

    Retrieves platform-wide statistics shown on the admin dashboard.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Admin dashboard stats fetched successfully.",
        "data": {
            "totalUsersRegistered": 3421,
            "totalQuestions": 540,
            "questionsByDifficulty": { "Easy": 210, "Medium": 230, "Hard": 100 },
            "questionsByTopic": [
                { "topic": "Arrays", "count": 80 },
                { "topic": "Graphs", "count": 55 }
            ],
            "totalQuestionsSolved": 18420,
            "totalQuizzes": 64,
            "totalQuizzesSolved": 5210
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                                |
    | ----------- | ---------------------------------------------|
    | 200         | Admin dashboard stats fetched successfully   |
    | 401         | Invalid or expired token                     |
    | 403         | Insufficient permissions                     |
    | 500         | Internal server error                        |

40. ### Get Users

    #### Endpoint

    **GET** `/api/v1/admin/users`

    ---

    #### Description

    Retrieves a paginated, searchable list of registered users for administration.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter | Required | Description                              |
    | --------- | -------- | ------------------------------------------|
    | search    | No       | Search by name or email                   |
    | status    | No       | Active / Disabled / Blocked               |
    | page      | No       | Page number (Default: 1)                  |
    | pageSize  | No       | Number of records per page (Default: 10)  |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Users fetched successfully.",
        "data": {
            "users": [
                {
                    "id": 12,
                    "firstName": "Pranavkant",
                    "lastName": "Nigam",
                    "email": "pranav@example.com",
                    "isActive": true,
                    "isBlocked": false,
                    "createdOn": "2026-01-15T10:00:00Z"
                }
            ],
            "page": 1,
            "pageSize": 10,
            "totalRecords": 3421,
            "totalPages": 343
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                 |
    | ----------- | ------------------------------|
    | 200         | Users fetched successfully    |
    | 401         | Invalid or expired token      |
    | 403         | Insufficient permissions      |
    | 500         | Internal server error         |

41. ### Block / Unblock User

    #### Endpoint

    **PUT** `/api/v1/admin/users/{id}/block`

    ---

    #### Description

    Blocks or unblocks a user's account, preventing them from logging in while blocked.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                   |
    | --------- | ------- | -------- | -------------------------------|
    | id        | integer | Yes      | Unique identifier of the user  |

    ---

    #### Request Body

    ```json
    {
        "isBlocked": true,
        "blockReason": "Violation of community guidelines."
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "User blocked successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### User Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "User not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description               |
    | ----------- | ----------------------------|
    | 200         | User blocked successfully   |
    | 401         | Invalid or expired token    |
    | 403         | Insufficient permissions    |
    | 404         | User not found              |
    | 500         | Internal server error       |

42. ### Disable / Enable User

    #### Endpoint

    **PUT** `/api/v1/admin/users/{id}/status`

    ---

    #### Description

    Disables or re-enables a user's account.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                   |
    | --------- | ------- | -------- | -------------------------------|
    | id        | integer | Yes      | Unique identifier of the user  |

    ---

    #### Request Body

    ```json
    {
        "isActive": false
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "User disabled successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### User Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "User not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | -------------------------------|
    | 200         | User disabled successfully     |
    | 401         | Invalid or expired token       |
    | 403         | Insufficient permissions       |
    | 404         | User not found                 |
    | 500         | Internal server error          |

43. ### Create Question

    #### Endpoint

    **POST** `/api/v1/admin/questions`

    ---

    #### Description

    Creates a new coding question along with its topics, tags, and companies.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    ```json
    {
        "title": "Two Sum",
        "description": "Given an array of integers, return indices of the two numbers such that they add up to a specific target.",
        "inputFormat": "An array of integers and a target integer.",
        "outputFormat": "An array of two indices.",
        "constraints": "2 <= nums.length <= 10^4",
        "sampleInput": "nums=[2,7,11,15], target=9",
        "sampleOutput": "[0,1]",
        "explanation": "Because nums[0] + nums[1] == 9.",
        "difficulty": "Easy",
        "topics": ["Arrays", "HashMap"],
        "tags": ["Two Pointers"],
        "companies": ["Amazon", "Google"]
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `201 Created`

    ```json
    {
        "success": true,
        "message": "Question created successfully.",
        "data": {
            "id": 541
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "title": [
                "Title is required."
            ],
            "difficulty": [
                "Difficulty must be one of Easy, Medium, Hard."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | -------------------------------|
    | 201         | Question created successfully  |
    | 400         | Validation failed              |
    | 401         | Invalid or expired token       |
    | 403         | Insufficient permissions       |
    | 500         | Internal server error          |

44. ### Update Question

    #### Endpoint

    **PUT** `/api/v1/admin/questions/{id}`

    ---

    #### Description

    Updates the details, topics, tags, or companies of an existing coding question.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ------------------------------------|
    | id        | integer | Yes      | Unique identifier of the question   |

    ---

    #### Request Body

    ```json
    {
        "title": "Two Sum",
        "description": "Updated description.",
        "difficulty": "Medium",
        "topics": ["Arrays"],
        "tags": ["Two Pointers"],
        "companies": ["Amazon"]
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Question updated successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "difficulty": [
                "Difficulty must be one of Easy, Medium, Hard."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | -------------------------------|
    | 200         | Question updated successfully  |
    | 400         | Validation failed              |
    | 401         | Invalid or expired token       |
    | 403         | Insufficient permissions       |
    | 404         | Question not found             |
    | 500         | Internal server error          |

45. ### Delete Question

    #### Endpoint

    **DELETE** `/api/v1/admin/questions/{id}`

    ---

    #### Description

    Soft-deletes a coding question so it no longer appears in the Question Bank.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ------------------------------------|
    | id        | integer | Yes      | Unique identifier of the question   |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Question deleted successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                  |
    | ----------- | -------------------------------|
    | 200         | Question deleted successfully  |
    | 401         | Invalid or expired token       |
    | 403         | Insufficient permissions       |
    | 404         | Question not found             |
    | 500         | Internal server error          |

46. ### Create Quiz

    #### Endpoint

    **POST** `/api/v1/admin/quizzes`

    ---

    #### Description

    Creates a new quiz and associates it with a set of quiz questions.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    ```json
    {
        "quizName": "Arrays Basics Quiz",
        "description": "A quiz covering fundamental array concepts.",
        "durationInMinutes": 15,
        "startDate": "2026-08-01T00:00:00Z",
        "endDate": "2026-12-31T23:59:59Z",
        "questionIds": [201, 202, 203]
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `201 Created`

    ```json
    {
        "success": true,
        "message": "Quiz created successfully.",
        "data": {
            "id": 65
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "quizName": [
                "Quiz name must be unique."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description               |
    | ----------- | -----------------------------|
    | 201         | Quiz created successfully    |
    | 400         | Validation failed             |
    | 401         | Invalid or expired token     |
    | 403         | Insufficient permissions     |
    | 500         | Internal server error        |

47. ### Update Quiz

    #### Endpoint

    **PUT** `/api/v1/admin/quizzes/{id}`

    ---

    #### Description

    Updates an existing quiz's details or its associated questions.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                   |
    | --------- | ------- | -------- | -------------------------------|
    | id        | integer | Yes      | Unique identifier of the quiz  |

    ---

    #### Request Body

    ```json
    {
        "quizName": "Arrays Basics Quiz",
        "description": "Updated description.",
        "durationInMinutes": 20,
        "questionIds": [201, 202, 203, 204]
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz updated successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Quiz Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description              |
    | ----------- | ----------------------------|
    | 200         | Quiz updated successfully   |
    | 401         | Invalid or expired token    |
    | 403         | Insufficient permissions    |
    | 404         | Quiz not found              |
    | 500         | Internal server error       |

48. ### Delete Quiz

    #### Endpoint

    **DELETE** `/api/v1/admin/quizzes/{id}`

    ---

    #### Description

    Deletes a quiz so it is no longer available for students to attempt.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                   |
    | --------- | ------- | -------- | -------------------------------|
    | id        | integer | Yes      | Unique identifier of the quiz  |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Quiz deleted successfully."
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Quiz Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Quiz not found."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description              |
    | ----------- | ----------------------------|
    | 200         | Quiz deleted successfully   |
    | 401         | Invalid or expired token    |
    | 403         | Insufficient permissions    |
    | 404         | Quiz not found              |
    | 500         | Internal server error       |

49. ### Manage Topics

    #### Description

    Provides full CRUD access over the master list of Topics used to categorize questions and quizzes.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Endpoints

    | Method     | Endpoint                     | Description         |
    | ---------- | ----------------------------- | -------------------- |
    | **GET**    | `/api/v1/admin/topics`        | List all topics      |
    | **POST**   | `/api/v1/admin/topics`        | Create a new topic   |
    | **PUT**    | `/api/v1/admin/topics/{id}`   | Update an existing topic |
    | **DELETE** | `/api/v1/admin/topics/{id}`   | Delete a topic        |

    ---

    #### Request Body (Create / Update)

    ```json
    {
        "topicName": "Dynamic Programming",
        "description": "Questions involving overlapping subproblems and optimal substructure."
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK` / `201 Created`

    ```json
    {
        "success": true,
        "message": "Topic created successfully.",
        "data": {
            "id": 18,
            "topicName": "Dynamic Programming",
            "description": "Questions involving overlapping subproblems and optimal substructure."
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Topic Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Topic not found."
    }
    ```

    ---

    ##### Topic Already Exists

    **HTTP Status:** `409 Conflict`

    ```json
    {
        "success": false,
        "message": "Topic name already exists."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                     |
    | ----------- | ----------------------------------|
    | 200         | Topic updated / deleted successfully |
    | 201         | Topic created successfully      |
    | 401         | Invalid or expired token         |
    | 403         | Insufficient permissions         |
    | 404         | Topic not found                  |
    | 409         | Topic name already exists        |
    | 500         | Internal server error            |

50. ### Manage Tags

    #### Description

    Provides full CRUD access over the master list of Tags used to categorize questions, following the same request/response pattern as [Manage Topics](#manage-topics).

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Endpoints

    | Method     | Endpoint                   | Description        |
    | ---------- | ---------------------------| ------------------- |
    | **GET**    | `/api/v1/admin/tags`       | List all tags       |
    | **POST**   | `/api/v1/admin/tags`       | Create a new tag    |
    | **PUT**    | `/api/v1/admin/tags/{id}`  | Update an existing tag |
    | **DELETE** | `/api/v1/admin/tags/{id}`  | Delete a tag         |

    ---

    #### Request Body (Create / Update)

    ```json
    {
        "tagName": "Two Pointers",
        "description": "Questions solved using the two pointer technique."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                    |
    | ----------- | ---------------------------------|
    | 200         | Tag updated / deleted successfully |
    | 201         | Tag created successfully        |
    | 401         | Invalid or expired token         |
    | 403         | Insufficient permissions         |
    | 404         | Tag not found                    |
    | 409         | Tag name already exists          |
    | 500         | Internal server error            |

51. ### Manage Companies

    #### Description

    Provides full CRUD access over the master list of Companies used to categorize questions, following the same request/response pattern as [Manage Topics](#manage-topics).

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Endpoints

    | Method     | Endpoint                        | Description             |
    | ---------- | ---------------------------------| ------------------------ |
    | **GET**    | `/api/v1/admin/companies`        | List all companies       |
    | **POST**   | `/api/v1/admin/companies`        | Create a new company      |
    | **PUT**    | `/api/v1/admin/companies/{id}`   | Update an existing company |
    | **DELETE** | `/api/v1/admin/companies/{id}`   | Delete a company          |

    ---

    #### Request Body (Create / Update)

    ```json
    {
        "companyName": "Amazon"
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                        |
    | ----------- | -------------------------------------|
    | 200         | Company updated / deleted successfully |
    | 201         | Company created successfully        |
    | 401         | Invalid or expired token             |
    | 403         | Insufficient permissions             |
    | 404         | Company not found                    |
    | 409         | Company name already exists          |
    | 500         | Internal server error                |

52. ### Get User Reports

    #### Endpoint

    **GET** `/api/v1/admin/reports/users`

    ---

    #### Description

    Retrieves a report of user activity and performance for administrative review, optionally filtered by date range.

    ---

    #### Authentication Required

    **YES (Admin)**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Request Body

    **NONE**

    ---

    #### Query Parameters

    | Parameter | Required | Description                              |
    | --------- | -------- | ------------------------------------------|
    | search    | No       | Search by name or email                    |
    | fromDate  | No       | Start date of the report range (ISO 8601)  |
    | toDate    | No       | End date of the report range (ISO 8601)    |
    | page      | No       | Page number (Default: 1)                   |
    | pageSize  | No       | Number of records per page (Default: 10)   |

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "User reports fetched successfully.",
        "data": {
            "reports": [
                {
                    "userId": 12,
                    "name": "Pranavkant Nigam",
                    "email": "pranav@example.com",
                    "totalSolved": 128,
                    "totalQuizzesAttempted": 12,
                    "averageScorePercentage": 78.5,
                    "lastActiveOn": "2026-07-31T09:00:00Z"
                }
            ],
            "page": 1,
            "pageSize": 10,
            "totalRecords": 3421,
            "totalPages": 343
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Forbidden

    **HTTP Status:** `403 Forbidden`

    ```json
    {
        "success": false,
        "message": "You do not have permission to access this resource."
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                      |
    | ----------- | -----------------------------------|
    | 200         | User reports fetched successfully  |
    | 401         | Invalid or expired token           |
    | 403         | Insufficient permissions           |
    | 500         | Internal server error              |

## Code Drafts

53. ### Save Draft Code

    #### Endpoint

    **PUT** `/api/v1/questions/{id}/draft`

    ---

    #### Description

    Auto-saves the user's in-progress code for a question without submitting it for evaluation, satisfying the "Auto Draft Save of Solved Problems" requirement. Called periodically by the code editor (e.g. on an interval or on tab/window blur) so a student never loses unsaved work. Maps to the `Solutions` table, where `HasSubmitted` remains `false` for a draft.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ---------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question  |

    ---

    #### Request Body

    ```json
    {
        "code": "class Solution { ... }",
        "programmingLanguage": "Java"
    }
    ```

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Draft saved successfully.",
        "data": {
            "questionId": 101,
            "savedOn": "2026-07-31T10:12:00Z"
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### Validation Failed

    **HTTP Status:** `400 Bad Request`

    ```json
    {
        "success": false,
        "message": "Validation failed.",
        "errors": {
            "code": [
                "Code cannot be empty."
            ]
        }
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                    |
    | ----------- | --------------------------------|
    | 200         | Draft saved successfully        |
    | 400         | Validation failed                |
    | 401         | Invalid or expired token          |
    | 404         | Question not found                |
    | 500         | Internal server error             |

54. ### Get Draft Code

    #### Endpoint

    **GET** `/api/v1/questions/{id}/draft`

    ---

    #### Description

    Retrieves the authenticated user's last saved draft (or last submitted code, if no draft exists) for a question, so the code editor can be pre-filled when the student reopens it.

    ---

    #### Authentication Required

    **YES**

    ---

    #### Request Header

    Authorization: Bearer `<access_token>`

    ---

    #### Path Parameters

    | Parameter | Type    | Required | Description                       |
    | --------- | ------- | -------- | ---------------------------------- |
    | id        | integer | Yes      | Unique identifier of the question  |

    ---

    #### Request Body

    **NONE**

    ---

    #### Success Response

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "Draft fetched successfully.",
        "data": {
            "questionId": 101,
            "code": "class Solution { ... }",
            "programmingLanguage": "Java",
            "hasSubmitted": false,
            "savedOn": "2026-07-31T10:12:00Z"
        }
    }
    ```

    ---

    #### Error Responses

    ##### Unauthorized

    **HTTP Status:** `401 Unauthorized`

    ```json
    {
        "success": false,
        "message": "Invalid or expired token."
    }
    ```

    ---

    ##### Question Not Found

    **HTTP Status:** `404 Not Found`

    ```json
    {
        "success": false,
        "message": "Question not found."
    }
    ```

    ---

    ##### No Draft Found

    **HTTP Status:** `200 OK`

    ```json
    {
        "success": true,
        "message": "No saved draft found.",
        "data": null
    }
    ```

    ---

    ##### Internal Server Error

    **HTTP Status:** `500 Internal Server Error`

    ```json
    {
        "success": false,
        "message": "An unexpected error occurred."
    }
    ```

    ---

    #### HTTP Status Codes

    | Status Code | Description                    |
    | ----------- | --------------------------------|
    | 200         | Draft fetched (or none found)   |
    | 401         | Invalid or expired token          |
    | 404         | Question not found                |
    | 500         | Internal server error             |