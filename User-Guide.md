# Introduction

Welcome to my Task Manager App. The task manager app is a comprehensive tool designed to help organize and manage your daily tasks with ease. This app is perfect for individuals seeking an efficient way to track their to-do lists, set deadlines, and monitor their progress. Key features include:

- Task Creation: Quickly add new tasks with essential details like titles, descriptions, and due dates.
- Task Management: View, edit, and manage tasks through an intuitive interface.
- Dashboard Overview: Get a snapshot of your task progress with visual charts and summaries.
- Customization: Personalize your experience with settings for themes, task sorting, and date formats.
- Authentication and Security: Enhanced functionality with a user-friendly login and registration system.

# Server Structure Overview

My Task Manager App's backend, built with the MERN stack, features a well-organized server setup:

- Initialization & Middleware: Utilizes Express.js with essential middleware for CORS and JSON handling, ensuring smooth API communication.
- Database Connection: Implements a Mongoose connection to MongoDB for reliable data management. Mongoose is used for defining schemas for the data, which allows for structured and efficient data storage and retrieval. This is crucial for managing tasks.
- Data Schemas: Defines structured data storage with Task schemas using Mongoose. The Task schema, for instance, includes fields like title, description, due date and status, ensuring that each task is stored with all its necessary information.
- API Routes: Offers CRUD (Create, Read, Update, Delete) operations for tasks, leveraging Mongoose for database interactions. This includes endpoints for creating new tasks, fetching tasks for a specific user, updating task details, and deleting tasks.
- Server Activation: Configured to listen on a specific port, completing the backend architecture.

# Access the App

The first step is to open the app on a command-line tool. Start the server by navigating to the application directory in your command line tool and running `npm start`. Once the server is up, open your web browser and go to `http://localhost:3000`. This will open the application's home page, where you can begin managing your tasks.

![Application Home Page](https://i.imgur.com/xmGDghM.jpg)

To use the Task Manager app, ensure that the local development server is running by right-clicking `server.js` and selecting 'open in integrated terminal'.

Server Initialization:

![Server Initialization](https://i.imgur.com/gMNiZ1e.png)
![Server Running](https://i.imgur.com/j9feRA1.png)

# Authentication and Security

## Registration and Login

![Registration Page](https://i.imgur.com/ZSWRerr.png)

### Simple Registration Process

Users can create an account by entering their email and a password of at least 6 characters. This ensures basic password strength.

### Firebase Authentication

The app uses Firebase for securely managing user accounts. It handles email and password storage safely.

### Login Functionality

![Login Page](https://i.imgur.com/nZRqG0z.png)

Users can log in with their registered email and password. If the login fails, the app displays an error message.

### Auto Login Feature

For demonstration purposes, there is an auto-login feature that uses preset credentials.

## Security Measures

### User Data Protection

User information is securely handled using Firebase's authentication services.


# Navigation

- **Dashboard**: Start at the Dashboard to view a summary of your tasks.
- **Task List**: Navigate to the Task List to see all your tasks.
- **Create Task**: Use the Create Task option to add new tasks.
- **Settings**: Customize your experience in Settings, where you can change themes, sort tasks, and set date formats.
- **User Login/Registration**: Log in to an account to create and edit tasks.

![Navigation](https://i.imgur.com/PMMagS2.png)

# Creating Tasks

After logging in, navigate to the Task Creation Page to access the task creation feature.

Enter Task Details:

- **Title**: Enter a concise, descriptive title for your task.
- **Description**: Provide a detailed description of the task.
- **Due Date**: Select the deadline for task completion using the date picker.
- **Status**: Choose the current status of the task, such as 'To Do' or 'Complete'.
- **Save the Task**: Click the 'Save' button to add the task to your task list.

Task Creation Page:

![Task Creation Page](https://i.imgur.com/PJXjW4l.png)

# Viewing Tasks

Access the Task List to view all your tasks.

![Task List](https://i.imgur.com/7qmOr1Rl.png)

# Sorting Tasks

Tasks can be sorted based on criteria such as due date, status, or title. Adjust this in the settings or directly on the task list page.

![Sorting Tasks](https://i.imgur.com/S9mmW9S.png)

# Editing a Task

Select a Task: Navigate to the 'Task List' page, find the task you want to edit, and click the 'Edit' button.

Modify Task Details: Change the task's title, description, due date, and status as needed.

Save Changes: Click 'Save' to update the task. Use 'Cancel' to exit without saving changes.

![Editing a Task](https://i.imgur.com/iMAEIzu.png)

# Completing and Deleting Tasks

Mark tasks as complete or delete them from the 'Task List'.

![Completing and Deleting Tasks](https://i.imgur.com/kq0qS3Z.png)

# Settings and Customization

Adjust themes, task display order, and date format in the 'Settings' page.

![Settings - Themes](https://i.imgur.com/IYNZ2oq.png)
![Settings - Customization](https://i.imgur.com/oA0pZ5f.png)

# Dashboard Overview

The dashboard provides a central view of your tasks, with summaries and charts for quick assessment.

![Dashboard Overview](https://i.imgur.com/t0kCmKU.png)

# Conclusion

Explore the Task Manager app's features to enhance your productivity and task management experience.
