# 👨‍💼 Employee Management App – React Frontend (Assignment #04)

This is the **React Frontend** for the Employee Management Application created for **Assignment #04 / React Workshop**.  
The application retrieves employee data from an external API and displays it in a dashboard.  
It also includes a form for adding new employee details (stored locally in state as per assignment instructions).

The project is built using **React + Vite**, with React Router for navigation and basic CSS/Bootstrap for UI styling.

---

## 📌 Assignment Requirements

### ✔️ Dashboard (Home Page)
- Fetch employee data from the external API:  
  **https://jsonplaceholder.typicode.com/users**
- Display in:
  - Table view **or**
  - Card view **or**
  - List view  
- Fields required:
  - **id**
  - **name**
  - **email**

---

### ✔️ Employee Form Page
Must contain the following fields:
- Name  
- Designation  
- Location  
- Salary  

(Form data is stored on the client side as this is a frontend-only assignment.)

---

### ✔️ Navigation
A Navbar must include:
- **Home**
- **Employee Form**

Routing should allow navigation between:
- `/` → Dashboard  
- `/add-employee` → Employee Form  

---

## 🚀 Features Implemented

✔ Fetch API integration (JSONPlaceholder)  
✔ Dashboard UI with employee listing  
✔ React form handling  
✔ React Router navigation  
✔ Responsive layout  
✔ Vite configuration for deployment  

---

## 🗂️ Project Structure

employee-app-react/
├── public/
├── src/
│ ├── components/ # Navbar, EmployeeForm, EmployeeList
│ ├── pages/ # Home/Dashboard, Add Employee
│ ├── App.jsx
│ ├── main.jsx
│ └── App.css
├── index.html
├── package.json
├── vite.config.js
└── README.md


## 🛠️ Technologies Used

- React.js  
- React Router  
- Vite  
- HTML / CSS / Bootstrap  
- Fetch API  

### ** Clone the repository**
```bash
git clone https://github.com/Raheena-07/employee-app-react.git
cd employee-app-react












# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
