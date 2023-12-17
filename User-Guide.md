# Introduction
Welcome to my Task Manager App. The task manager app is a comprehensive tool designed to help organize and manage your daily tasks with ease. This app is perfect for individuals seeking an efficient way to track their to-do lists, set deadlines, and monitor their progress. Key features include:
Task Creation: Quickly add new tasks with essential details like titles, descriptions, and due dates.
Task Management: View, edit, and manage tasks through an intuitive interface.
Dashboard Overview: Get a snapshot of your task progress with visual charts and summaries.
Customization: Personalize your experience with settings for themes, task sorting, and date formats.
Responsive Design: Enjoy a seamless experience across various devices and screen sizes.




# Server Structure Overview
My Task Manager App's backend, built with the MERN stack, features a robust and well-organized server setup:

Initialization & Middleware: Utilizes Express.js with essential middleware for CORS and JSON handling, ensuring smooth API communication.
Database Connection: Implements a Mongoose connection to MongoDB for reliable data management.
Data Schemas: Defines structured data storage with User and Task schemas.
API Routes: Offers CRUD operations for tasks.
Server Activation: Configured to listen on a specific port, completing the backend architecture.


# Access the App
The first step is to open the app on a command-line tool
Start the server by navigating to the application directory in your command line tool and running npm start. Once the server is up, open your web browser and go to http://localhost:3000. This will open the application's home page, where you can begin managing your tasks.
![Alt text](https://i.imgur.com/xmGDghM.jpg)

To use the Task Manager app, ensure that the local development server is running by right clicking server.js and selecting open in integrated terminal.
Server Initialization:
![Alt text](https://i.imgur.com/gMNiZ1e.png)
![Alt text](https://i.imgur.com/j9feRA1.png)





# Navigation

Dashboard: 
Start at the Dashboard to view a summary of your tasks.
Task List: Navigate to the Task List to see all your tasks.
Create Task: Use the Create Task option to add new tasks.
Settings: Customize your experience in Settings, where you can change themes, sort tasks, and set date formats.



# Creating Tasks

Navigate to the Task Creation Page: Access the task creation feature by clicking on the 'Create Task' link in the navigation bar.

Enter Task Details:
Title: Enter a concise, descriptive title for your task.
Description: Provide a detailed description of the task.
Due Date: Select the deadline for the task completion using the date picker.
Status: Choose the current status of the task, such as 'To Do' or 'Complete'.
Save the Task: After filling in all necessary details, click the 'Save' button to add the task to your task list.
Task Creation Page: 
![Alt text](https://i.imgur.com/PJXjW4l.png)



# Viewing Tasks

Access the Task List: To view all your tasks, click on the 'Task List' link in the navigation bar.
![Alt text](https://i.imgur.com/7qmOr1Rl.png)



# Sorting Tasks
Tasks can be sorted based on different criteria such as due date, status, or title. This can be adjusted in the settings or directly on the task list page.
![Alt text](https://i.imgur.com/S9mmW9S.png)








# Editing a Task

Select a Task: Navigate to the 'Task List' page. Find the task you want to edit and click the 'Edit' button associated with that task.

Modify Task Details: In the edit mode, you can change the task's title, description, due date, and status. Make the necessary changes in the respective fields.

Save Changes: After making the desired modifications, click the 'Save' button to update the task. If you change your mind, use the 'Cancel' button to exit without saving changes.
![Alt text](https://i.imgur.com/iMAEIzu.png)





Completing and Deleting Tasks
Marking Tasks as Complete: To mark a task as complete, go to the 'Task List' page. Find the task you wish to complete and click the 'Complete' button. The task will be updated to show its completed status.

Deleting Tasks: If you need to remove a task entirely, locate the task on the 'Task List' page and click the 'Delete' button. Confirm your choice to remove the task permanently from the list.
![Alt text](https://i.imgur.com/kq0qS3Z.png)




Settings and Customization
Adjusting Themes (Light/Dark Mode): Navigate to the 'Settings' page to switch between light and dark themes. Select your preferred theme from the dropdown menu, and the app's appearance will update accordingly.
![Alt text](https://i.imgur.com/IYNZ2oq.png)
![Alt text](https://i.imgur.com/oA0pZ5f.png)





Changing Task Display Order and Date Format: In 'Settings', you can also modify how tasks are displayed. Choose to sort tasks by due date, status, or title. Additionally, set your preferred date format (e.g., MM/DD/YYYY, DD/MM/YYYY, or YYYY/MM/DD) for consistency across the app.
![Alt text](https://i.imgur.com/txcXZA6.png)





Dashboard Overview
The dashboard provides a central view of your tasks. It includes a summary of total, completed, and pending tasks, along with visual charts for easy interpretation. This overview helps in quickly assessing your task management status.
![Alt text](https://i.imgur.com/t0kCmKU.png)





Conclusion
The Task Manager app is designed to enhance your productivity and task management. Explore its features, customize settings to your preference, and enjoy a streamlined task tracking experience.