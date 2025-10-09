# User Management API Testing

## 1. Overview
This repository contains a Postman collection for validating RESTful **User Management APIs**, covering operations for retrieving all users, fetching a specific user, and creating new users.  
The purpose of this collection is to ensure data integrity, schema compliance, and consistency across CRUD endpoints of the user service.

**Objectives:**
- Automate validation of GET and POST API endpoints.  
- Confirm data accuracy and schema integrity.  
- Facilitate repeatable testing workflows for QA and CI/CD pipelines.

---

## 2. Technologies and Tools Used
- Postman  
- Postman CLI  
- Newman CLI  
- Jenkins CI  
- JSON Schema Validation  
- REST APIs (FakeStore / User Management)

---

## 3. Project Structure

| Request Name | HTTP Method | Description |
|---------------|-------------|--------------|
| Get All Users | GET | Retrieves all registered users and validates the data schema. |
| Get Single User | GET | Fetches details for a specific user by ID. |
| Add New User | POST | Adds a new user with structured JSON payload and verifies creation success. |

**Total Requests:** 3  
**HTTP Methods:** `GET`, `POST`  
**Request Grouping:** All requests are at the collection root (no folders).  
**Script Coverage:** All requests include test scripts for validation and response checking.

---

## 4. Environment and Variables

### Required Variables
| Variable | Description |
|-----------|--------------|
| `BaseUrl` | Base URL for user-related endpoints (e.g., `https://fakestoreapi.com`). |
| `userId` | Dynamic variable representing a specific user’s ID for single-user tests. |

### Optional Variables
| Variable | Purpose |
|-----------|----------|
| `email`, `username`, `password`, `firstname`, `lastname` | Used for creating new users (POST request). |
| `city`, `street`, `number`, `zipcode`, `lat`, `long`, `phone` | Additional user details included in request body. |

---

## 5. Request Details and Validation Logic

### 5.1 Get All Users
- **Method:** GET  
- **Endpoint:** `{{BaseUrl}}/users`  
- **Pre-request Script:** None  
- **Tests:**
  - Assert HTTP status code `200`.  
  - Validate that the response is an array and contains user objects.  
  - Check each user object for required fields:
    - `id`, `email`, `username`, `name`, `address`, `phone`.
  - Schema validation for nested properties like `name.firstname`, `address.city`.

### 5.2 Get Single User
- **Method:** GET  
- **Endpoint:** `{{BaseUrl}}/users/{{userId}}`  
- **Pre-request Script:** None  
- **Tests:**
  - Assert status code `200`.  
  - Validate the returned user has the correct `id` matching `{{userId}}`.  
  - Confirm key fields: `email`, `username`, `address.city`, and `phone`.  
  - Validate schema alignment with `userSchema`.

### 5.3 Add New User
- **Method:** POST  
- **Endpoint:** `{{BaseUrl}}/users`  
- **Body (JSON Example):**
  ```json
  {
    "email": "{{email}}",
    "username": "{{username}}",
    "password": "{{password}}",
    "name": {
      "firstname": "{{firstname}}",
      "lastname": "{{lastname}}"
    },
    "address": {
      "city": "{{city}}",
      "street": "{{street}}",
      "number": "{{number}}",
      "zipcode": "{{zipcode}}",
      "geolocation": {
        "lat": "{{lat}}",
        "long": "{{long}}"
      }
    },
    "phone": "{{phone}}"
  }
  ```
- **Tests:**
  - Assert status code `200` or `201`.  
  - Confirm that response contains created user data.  
  - Validate structure against `userSchema`.  
  - Optionally extract the `id` of the new user for future tests.

---

## 6. Execution Order
1. Get All Users  
2. Get Single User  
3. Add New User  

This order ensures variable reuse and consistent data references.

---

## 7. Getting Started

### Import into Postman
1. Open Postman and click **Import**.  
2. Select `Users.postman_collection.json`.  
3. Add an environment variable `BaseUrl` (e.g., `https://fakestoreapi.com`).  
4. Optionally define `userId` and user detail variables for the POST request.

### CLI Setup
Install Newman and Postman CLI globally:
```bash
npm install -g newman
npm install -g postman-cli
```

---

## 8. Running Tests

### Using Postman CLI
```bash
postman collection run Users.postman_collection.json
```

### Using Newman CLI
```bash
newman run Users.postman_collection.json
```

With environment file:
```bash
newman run Users.postman_collection.json -e users_env.json
```

---

## 9. Jenkins CI Integration

**Sample Jenkinsfile:**
```groovy
pipeline {
    agent any
    stages {
        stage('Run User API Tests') {
            steps {
                sh 'newman run Users.postman_collection.json --reporters cli,html --reporter-html-export reports/users-report.html'
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'reports/*.html', fingerprint: true
        }
    }
}
```

This configuration executes the test suite and publishes a detailed HTML report.

---

## 10. Exporting Reports
Generate both CLI and HTML reports:
```bash
newman run Users.postman_collection.json -r cli,html,json --reporter-html-export reports/users-report.html
```
Reports can be viewed locally or integrated into Jenkins builds as archived artifacts.

---

## 11. Schema Validation Summary

| Schema | Required Fields | Description |
|---------|-----------------|--------------|
| `userSchema` | `id`, `email`, `username`, `name`, `address`, `phone` | Used in all user-related validations |
| `addressSchema` | `city`, `street`, `number`, `zipcode`, `geolocation` | Nested validation for address details |
| `geolocationSchema` | `lat`, `long` | Nested validation for coordinates |

---

## 12. Recommendations
- Add DELETE and PUT requests for complete CRUD coverage.  
- Introduce negative tests for invalid `userId` or missing required fields.  
- Add response time assertions (`responseTime < 1000 ms`).  
- Group endpoints under folders (e.g., “User Retrieval”, “User Creation”).  
- Include environment and data JSON files in the repository for convenience.  

---

## 13. References
- [Postman CLI Documentation](https://learning.postman.com/docs/postman-cli/postman-cli-overview/)  
- [Newman CLI Documentation](https://www.npmjs.com/package/newman)  
- [Fake Store API Documentation](https://fakestoreapi.com/docs)  
- [JSON Schema Reference](https://json-schema.org/)
