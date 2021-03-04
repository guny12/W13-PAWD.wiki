The [Project NAME HERE] is a website to help users manage projects and tasks. 
It will allow users to view/create/delete projects and project tasks.
Project Managers can track the progress of Projects at a quick glance on their landing page.
Project Managers can edit various attributes like due dates, assigned users, if it's in progress, project name. 
Users can search through their tasks and projects using attributes as search conditions.  

## 1. New account creation, log in, log out, and guest/demo login
- Users can sign up, log in, and log out.
- Users can use a demo log in to try the site.
- Users can't use certain features without logging in (managing projects/ tagging users?).
- Logged in users are directed to their Project Lists.
- Logged out users are directed to a sign up page.
 -- test 
  ---- test

## 2. Hosting on Heroku

## 3.Tasks (Project Tasks)
- a. be able to create a task with Optionals (Due Date, List, priority, Tags:teammates/Owner)
- b. be able to delete a task
- c. be able to complete a task (Log data on "completed Lists", check marks)
- d. be able to mark a task as in progress
- e. assign tasks to different users (via Tag, many to many)
- f. edit a task (notes)

## 4.Lists (Projects)
- a. be able to create a Project with Optional Attributes (Due Date, List, priority, Tags:teammates /Owner)
- b. be able to delete a Project 
- c. be able to complete a Project (Log data on "completed Projects" once 100% complete)
- d. be able to uncomplete a Project and edit the attribute/tasks again. 
- d. be able to mark a Project's current progress 
- b. have a list of Project's Tasks.

## 5.List Summary
- a. landing page for PROJECT MANAGER/User
- b. Project quick over view (action on hover or click to show tasks)
- c. Project create button
- e. Restrict Permissions for Project Creation
- f. view current Tasks quick overview and progress

## 6. Search
- a. Search through tags associated as selection, by default searches all tags.
- b. Tags  
  -  due date
  -  user tag
  -  project
  -  priority
  -  task name
  -  in progress (boolean check box)

## 7. Production README
- Brief explanation of what the app is and does.
- How to start development environment
- Technologies used
- Link to live site
- Link to Wiki docs
- Discussion of two features that show off the team's technical abilities
- Discussion of both challenges faced and the way the team solved them
- Code snippets to highlight the best code

## 8. Bonus Features
- Autocomplete SmartAdd of Project/Task attributes
- SubTasks
- Creating teammates that do not have Project Manager permissions. Only read/write tasks.
