# Rest API Testing Portfolio

This repository contains my automated REST API test scripts and portfolios, demonstrating my ability to validate backend services and business logic without relying on the UI.

## 🎯 Project Overview
The primary goal of this project is to showcase foundational API testing capabilities using **Postman** and **JavaScript**. The tests interact with a mock API service, verifying both data retrieval and data creation processes, including status code assertions and response body validations.

## 🛠️ Tools & Technologies
* **API Client:** Postman
* **Scripting Language:** JavaScript (for Postman Tests)
* **Target Environment:** JSONPlaceholder (Mock REST API)
* **Version Control:** Git & GitHub

## 🧪 Test Scenarios Covered
Currently, the portfolio includes the following CRUD operations:

1.  **GET User Details:** * **Endpoint:** `/users/2`
    * **Validation:** Verifies that the server returns a `200 OK` status code and checks the integrity of the retrieved user data (e.g., email verification).
2.  **POST Create New User:** * **Endpoint:** `/users`
    * **Validation:** Submits a JSON payload to create a new user. Asserts that the server responds with a `201 Created` status code and returns a unique `id` for the newly generated record.

## 🚀 How to Run
1. Clone this repository to your local machine.
2. Open Postman.
3. Click on `Import` and select the `.json` collection file from this repository.
4. Run the collection to view the test assertions and results.