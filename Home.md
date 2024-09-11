Welcome to the Rest-Student-Database-API wiki!

# Student Database API Documentation

## Overview

The Student Database API is a RESTful service that allows for the management of student records. This includes functionalities such as creating, reading, updating, and deleting (CRUD) student data.

## Base URL

https://thetestingworldapi.com

---

## Endpoints

### 1. Get All Students

Retrieves a list of all students in the database.

- **URL:** `baseUrl/api/studentsDetails`
- **Method:** `GET`
- **Response:**
  - **Status Code:** `200 OK`
  - **Content-Type:** `application/json`
- **Example Response:**

  ```json
  [
    {
      "id": 10389599,
      "first_name": "Major",
      "middle_name": "Spencer",
      "last_name": "Rosenbaum",
      "date_of_birth": "04/06/2004"
    },
    {
      "id": 2,
      "name": "Jane Smith",
      "age": 22,
      "course": "Mathematics"
    },
    {
      "id": 10389601,
      "first_name": "Dewayne",
      "middle_name": "Ritchie",
      "last_name": "Ruecker",
      "date_of_birth": "01/22/1999"
    },
    {
      "id": 10389602,
      "first_name": "Gerardo",
      "middle_name": "Gaylord",
      "last_name": "Romaguera",
      "date_of_birth": "04/27/2009"
    }
  ]
  ```

### 2. Get Specific Student by ID

Retrieves a specific student's details by their ID.

- **URL:** `baseUrl/api/studentsDetails/{id}`
- **Method:** `GET`
- **URL Parameters:**
  - `ID (integer): The ID of the student.`
- **Response:**
  - **Status Code:** `200 OK`
  - **Content-Type:** `application/json`
- **Example Response:**

  ```json
  {
    "status": "true",
    "data": {
      "id": 10389602,
      "first_name": "Gerardo",
      "middle_name": "Gaylord",
      "last_name": "Romaguera",
      "date_of_birth": "04/27/2009"
    }
  }
  ```

- **Response:**
  - **Status Code:** `200 OK`
  - **Example:**
    ```json
    {
      "status": "false",
      "msg": "No data Found"
    }
    ```

### 3. Create a New Student

Creates a new student record.

- **URL:** `baseUrl/api/studentsDetails`
- **Method:** `POST`
- **Headers:**
  - **Content-Type:** `application/json`
- **Body Parameters:**
  - `first_name (string): First name of the student`
  - `middle_name (string): Middle name of the student`
  - `last_name (string): Last name of the student`
  - `date_of_birth (string): Date of Birth of the student`
- **Example Body:**

  ```json
  {
    "first_name": "Gerardo",
    "middle_name": "Gaylord",
    "last_name": "Romaguera",
    "date_of_birth": "04/27/2009"
  }
  ```

- **Response:**
  - **Status Code:** `201 Created`
  - **Example:**
    ```json
    {
      "id": 10389602,
      "first_name": "Gerardo",
      "middle_name": "Gaylord",
      "last_name": "Romaguera",
      "date_of_birth": "04/27/2009"
    }
    ```

### 4. Create Technical Skills

Creates technical skills associated with the students.

- **URL:** `baseUrl/api/technicalskills`
- **Method:** `POST`
- **Response:**
  - **Content-Type:** `application/json`
- **Body Parameters:**

  - `id (integer): ID of the student`
  - `language (string): Languages that student knows`
  - `yearexp (string): Year of Experience the student has`
  - `lastused (string): The time of last uses of the system`
  - `st_id (string): Id of the student`

- **Example Body:**
  ```json
  {
    "id": 10389602,
    "language": ["English", "Bengali"],
    "yearexp": "2 Years",
    "lastused": "Sunday",
    "st_id": "10389602"
  }
  ```
- **Response:**
- **Status Code:** `201 Created`
- **Example:**

```json
{
  "status": "true",
  "msg": "Add data success"
}
```

### 5. Create Student Address

Creates student address details.

- **URL:** `baseUrl/api/addresses`
- **Method:** `POST`
- **Response:**
  - **Content-Type:** `application/json`
- **Body Parameters:**

  - `Permanent_Address (string): Detailed permanent address of the student`
  - `House_Number (string): House number of the student`
  - `City (string): City name of the student.`
  - `State (string): State name of the student.`
  - `Country (string): Country name of the student.`
  - `Country (string): Country name of the student.`
  - `PhoneNumber (string): Phone number of the student`
    - `Std_Code (string): Country code.`
    - `Home (string): Home phone number.`
    - `Mobile (string): Phone number of the student.`

- **Example Body:**

  ```json
  {
    "Permanent_Address": {
      "House_Number": "123/1",
      "City": "Briatown",
      "State": "Watersport",
      "Country": "Ecuador",
      "PhoneNumber": [
        {
          "Std_Code": "+593",
          "Home": "81-433-3114",
          "Mobile": "32-477-4575"
        },
        {
          "Std_Code": "+593",
          "Home": "58-457-4785",
          "Mobile": "45-478-6979"
        }
      ]
    },
    "stId": 10389602
  }
  ```

- **Response:**
- **Status Code:** `201 Created`
- **Example:**

```json
{
  "status": "true",
  "msg": "Add data success"
}
```

### 6. Final Student Details

Retrieves the students information after updating their technical skills and address details.

- **URL:** `baseUrl/api/FinalStudentDetails/{id}`
- **Method:** `GET`
- **URL Parameters:**
  - `ID (integer): The ID of the student.`
- **Response:**
  - **Status Code:** `200 OK`
  - **Content-Type:** `application/json`
- **Example Response:**

  ```json
  {
    "status": "true",
    "data": {
      "first_name": "test",
      "middle_name": "123",
      "last_name": "sample string 4",
      "date_of_birth": "sample string 5",
      "TechnicalDetails": [
        {
          "id": 89801,
          "language": ["sample string 1", "sample string 2"],
          "yearexp": "sample string 2",
          "lastused": "sample string 3",
          "st_id": "4165425"
        }
      ],
      "Address": [
        {
          "Permanent_Address": {
            "House_Number": "sample string 1",
            "City": "sample string 2",
            "State": "sample string 3",
            "Country": "sample string 4",
            "PhoneNumber": [
              {
                "Std_Code": "101020",
                "Home": "Dhaka",
                "Mobile": "123456789"
              },
              {
                "Std_Code": "sample string 1",
                "Home": "sample string 2",
                "Mobile": "sample string 3"
              }
            ]
          },
          "Current_Address": null,
          "stId": "4165425"
        }
      ]
    }
  }
  ```

---

### Error Handling

**Common Errors:**

- **400 Bad Request:** The request could not be understood or was missing required parameters.
- **404 Not Found:** The requested resource could not be found.
- **500 Internal Server Error:** Something went wrong on the server.

---

Thanks for reading!
