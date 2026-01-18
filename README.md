# Contract Management Platform (Frontend)

This project is a frontend-only Contract Management Platform built with React.  
It focuses on creating reusable contract templates, generating contracts from those templates, managing contract status through a defined lifecycle, and viewing all saved contracts in a dashboard.

The application is intentionally kept frontend-focused, as no backend was required for this assignment.

---

## Overview

The platform allows users to:
- Create reusable contract templates (Blueprints)
- Generate contracts based on those templates
- Fill in contract details dynamically
- Control and track the contract lifecycle
- View saved contracts in a dashboard

All data is handled using React state.

---

## Key Features

### Blueprint Creation
- Create a blueprint that acts as a contract template
- Supported field types:
  - Text
  - Date
  - Checkbox
  - Signature
- Add multiple fields to a blueprint
- Save blueprints for later use

### Contract Creation
- Generate a contract from a selected blueprint
- Form fields are created dynamically based on blueprint configuration
- Users can fill in contract details
- Filled values are shown in a live preview section

### Contract Lifecycle Management
Each contract follows a controlled lifecycle:

Created → Approved → Sent → Signed → Locked

An additional **Revoked** state is also supported.

Lifecycle rules:
- Status steps cannot be skipped
- Once a contract is Locked, it becomes read-only
- Revoked contracts cannot move forward in the lifecycle

### Contracts Dashboard
- Displays all saved contracts in a table view
- Includes the following details:
  - Contract Name
  - Blueprint Name
  - Current Status
  - Created Date
- Option to clear all saved contracts

---

## Technology Stack
- React (Create React App)
- JavaScript (ES6+)
- Custom CSS for UI styling
- State management using React `useState`

---

## Setup Instructions

### Prerequisites
- Node.js (LTS version recommended)
- npm

### Running the Project Locally
1. Clone the repository:
   ```bash
   git clone <repository-url>

2. Navigate to the project directory:
    cd contract-app

3. Install dependencies:
    npm install

4. Start the development server:
    npm start

5. Open the application in your browser:
    http://localhost:3000
    
### Architecture and Design Decisions

- The project follows a component-based architecture.

- App.js manages global application state, including navigation, selected blueprints, and saved contracts.

- BlueprintPage.jsx handles blueprint creation and storage.

- ContractPage.jsx is responsible for rendering contract fields dynamically and managing lifecycle transitions.

- DashboardPage.jsx displays saved contracts in a structured table format.

- State is lifted to App.js where data needs to be shared between multiple components.

- Since the scope is frontend-only, no backend or database integration is used.

### Assumptions

- Backend services are not required for this implementation.

- Signature fields are represented as simple text inputs.

- Data persistence across browser refreshes is not mandatory.

### Limitations

- All data is lost when the page is refreshed.

- No authentication or role-based access is implemented.

- The UI focuses on clarity and usability rather than advanced visual design.