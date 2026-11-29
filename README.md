# Trello API Testing Project

## 📌 Project Overview

This project focuses on testing the **Trello REST API** using Postman. It covers the main CRUD operations (Create, Read, Update, and Delete) for Trello boards, lists, and cards.

The purpose of this project is to validate API functionality, verify response data, check HTTP status codes, and ensure that API requests work correctly across different operations.

## 🛠️ Tools & Technologies

- **Postman:** API testing and request execution.
- **Trello REST API:** API endpoints used for testing.
- **JavaScript:** Writing automated test scripts in Postman.
- **Postman Environment Variables:** Managing dynamic data and API credentials.

## 🧪 Tested Features

### 1. Board Management
- Create a new board.
- Retrieve the created board.
- Update board information.
- Retrieve the updated board.
- Delete the board.
- Verify that the deleted board is no longer accessible.

### 2. List Management
- Create a new list inside an existing board.
- Retrieve the created list.
- Update list information.
- Retrieve the updated list.
- Archive a list.
- Retrieve the archived list to verify its status.

### 3. Card Management
- Create a new card inside an existing list.
- Retrieve the created card.
- Update card information.
- Retrieve the updated card.
- Delete a card.
- Verify that the deleted card is no longer accessible.

## ⚙️ Test Automation & Validation

JavaScript test scripts were implemented in Postman to validate API responses automatically.

The following validations were included:

- Verify that the board name exists in the response.
- Verify that the board ID exists.
- Verify that the board URL exists.
- Validate that the board name is updated successfully.
- Verify successful deletion through response status and response body checks.
- Check that API response time is less than 1000 milliseconds.

## 🔄 Dynamic Test Data

Postman Pre-request Scripts were used to generate random values for:

- Board names.
- List names.
- Card names.

Environment variables were used to store and reuse important data between requests, including:

- `boaredID`
- `listID`
- `CardID`
- `Key`
- `Token`
- `Base_URL`

This approach helps execute requests dynamically without manually entering resource IDs every time.

## 🔐 Authentication

The project uses Trello API Key and Token authentication.

The credentials are stored in Postman Environment Variables instead of being hardcoded into individual requests.

**Note:** API credentials should never be committed to a public GitHub repository.

## 📂 Project Structure

```text
Trello-API-Testing/
│
├── Trello APIs.postman_collection.json
│
└── README.md
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open Postman.
3. Import the Postman Collection JSON file.
4. Create a Postman Environment.
5. Configure the following variables:
   - `Base_URL` = `https://api.trello.com`
   - `Key` = Your Trello API Key
   - `Token` = Your Trello API Token
6. Select the created environment.
7. Execute the requests in the appropriate order.

## 🎯 Skills Demonstrated

- REST API Testing.
- Manual API Testing.
- CRUD Operations Testing.
- Postman Collections and Environments.
- JavaScript Test Scripting.
- Dynamic Test Data Generation.
- Response Validation and Assertions.
- API Authentication.
- Response Time Validation.
- Environment Variable Management.

## 👨‍💻 Author

**Ahmed Bilal**

Computer Engineering Graduate | Software Tester

Interested in Software Testing, API Testing, and Quality Assurance.
