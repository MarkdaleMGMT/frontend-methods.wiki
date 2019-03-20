To start developing, follow the instructions in order and click on the wiki links for details.
The wiki assumes you have set up the server using DigitalOcean's OneClickApp for phpMyAdmin.
## Folder Structure
```
.
├── server                 # Code base for frontend server
      ├── frontend_server  # Express.js handler
      ├── config           # MySQL database config files
      ├── app 
          ├── index        # Route handler 
          ├── models       # Models used
              ├── user_model    # Handles user creation and updates
              ├── email_model   # Handles sending emails
              ├── control_model # Handles control table
          ├── frontend     # Code for each api call     
├── dashboardAdmin         # Admin Dashboard
├── dashboard              # User Dashboard
├── index                  # Login Page
├── preproc                # Preprocessing script to update server ip
├── signup                 # Sign-up Page
├── reset_password         # Reset Password Page
├── forgot_password        # Forgot Password Page
├── transactions           # Transaction Table for admins and users
└── README.md
```
## 1. Setting up the project
This section sets up the necessary backend for the server.
[Click Here](https://github.com/MarkdaleMGMT/frontend-methods/wiki/Project-Setup)

## 2. Setting up NGINX
This section sets up the server for NGINX with our current settings.
[Click Here](https://github.com/MarkdaleMGMT/frontend-methods/wiki/NGINX-Setup)

## 3. Setting up Dashboard
This section sets up the current frontend dashboard repository.
[Click Here](https://github.com/MarkdaleMGMT/frontend-methods/wiki/Setting-Up-Dashboard)

## 4. Updating Dashboard Repository Code
This section guides you on how to update the code in the repository.
[Click Here](https://github.com/MarkdaleMGMT/frontend-methods/wiki/Updating-Code)