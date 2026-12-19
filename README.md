# Personal MERN Expense Tracker

An expense tracking application with data visualization - developed using React, Node, Express, MongoDB and Victory. 

### What you need to run this code

1. Node (13.12.0)
2. NPM (6.14.4)
3. MongoDB (4.2.0)
4. Postman (to test api)

####    How to run this code

1. Make sure MongoDB is running on your system
2. Clone this repository
3. Open command line in the cloned folder,
   - To install dependencies, run ```  npm install  ``` or ``` yarn ```
   - To run the application for development, run ```  npm run start  ``` or ``` yarn development ```
4. Open [localhost:3000](http://localhost:3000/) in the browser

### Some Screen Short
![dashboard layout 11](https://user-images.githubusercontent.com/83963913/205893150-1c030ab8-6da8-43dd-bc1a-bf762d117a3b.png)
![Income 07](https://user-images.githubusercontent.com/83963913/205893644-82ee2bfb-a9c8-462c-b010-e930e565e5b5.png)
![Income 08](https://user-images.githubusercontent.com/83963913/205893655-65e002df-08c9-4868-a1d1-83362170754b.png)
![income mmy](https://user-images.githubusercontent.com/83963913/205893659-7fabe969-3572-42a7-8763-702c0e8bc71b.png)
![Login 02](https://user-images.githubusercontent.com/83963913/205893661-38f67445-1476-400e-a1fc-0be8b7752524.png)
![login annel](https://user-images.githubusercontent.com/83963913/205893665-7e9a5711-f371-40e8-ab1d-35b26debdc37.png)
![pie chart yashi p 03](https://user-images.githubusercontent.com/83963913/205893689-7395eb71-9307-4a1a-98a6-61c0487d74cf.png)
![Signup 03](https://user-images.githubusercontent.com/83963913/205893693-55381e66-75a8-4a39-b2c0-285f1116779f.png)
![sigup](https://user-images.githubusercontent.com/83963913/205893698-79a544ac-00be-4dd9-b0dc-96a969c24e6a.png)
<img width="1600" height="757" alt="WhatsApp Image 2026-12-17 at 1 34 15 PM" src="https://github.com/user-attachments/assets/8b38857a-7d9c-46ad-8849-cff2a7b975cb" />
## AI Development Tool Usage (Code0)

### 1. Review the Express/Mongoose project structure
- **Prompt/Task:** Review the Express and Mongoose project structure and suggest improvements for better code organization and separation of concerns.
- **What Code0 Suggested:** Suggested separating routes, controllers, models, database configuration, and middleware into dedicated folders.
- **What I Changed:** Organized the backend code into separate folders to improve readability and maintainability.
- **Independent Testing:** Started the backend server and checked whether the application and API routes were working correctly.
- **Result:** Improved backend organization and maintainability.

### 2. Review the Expense Schema
- **Prompt/Task:** Generate or review the Mongoose expense schema with appropriate fields and validation.
- **What Code0 Suggested:** Suggested fields such as title, amount, category, date, and description, with required-field and category validation.
- **What I Changed:** Reviewed and implemented the suggested schema according to the application requirements.
- **Independent Testing:** Tested expense creation with valid and invalid input values.
- **Result:** Expense records are stored with appropriate validation.

### 3. Review CRUD Controller Edge Cases
- **Prompt/Task:** Review expense CRUD controllers and identify possible edge cases.
- **What Code0 Suggested:** Suggested handling invalid MongoDB IDs, missing expense records, invalid amounts, and missing required fields.
- **What I Changed:** Added appropriate validation and error-handling logic.
- **Independent Testing:** Tested create, read, update, and delete API endpoints using Postman.
- **Result:** Improved API reliability and error handling.

### 4. Review React Form State and Client-Side Validation
- **Prompt/Task:** Review React form state management and validation for adding and editing expenses.
- **What Code0 Suggested:** Suggested validating required fields, checking positive expense amounts, and managing form submission states.
- **What I Changed:** Implemented client-side validation and improved the expense form.
- **Independent Testing:** Tested creating new expenses and editing existing expenses through the React interface.
- **Result:** Improved form usability and prevented invalid submissions.

### 5. Review API Error Handling
- **Prompt/Task:** Review API error handling and identify how the frontend behaves when the backend server is unavailable.
- **What Code0 Suggested:** Suggested handling network errors, displaying meaningful error messages, and managing failed API requests.
- **What I Changed:** Added error handling to API requests and displayed appropriate messages to users.
- **Independent Testing:** Stopped the backend server and attempted to access expense-related features from the frontend.
- **Result:** The application handles backend connection failures more gracefully.

                                                                   Shaik Abdul Rahman
