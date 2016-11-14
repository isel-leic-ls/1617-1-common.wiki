## Steps to reproduce in the phase 2 demonstration

1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag (`0.2.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Run `OPTIONS` command directly from the console (not from inside the application). Ensure the application ends after showing the available commands.
1. Create a database named 'demo'.
1. Change the environment variable to use this new database.
1. Use gradle to run the `initDb` task in order to initialize this database.
1. List checklists directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create two checklists, the second with due date.
1. Show that the created checklists are stored inside the `demo` database.
1. List checklists
1. Add two tasks to the first checklist
1. Try to add a task to the second checklist with a due date greater than the due date of the checklist
1. Add a task to the second checklist with due date lower than the due date of the checklist
1. Close the task
1. List all checklists, for each one of the following formats:
  * `text/plain` - output directly to the console.
  * `text/html` - output to a file and viewed with a browser
  * `application/json` - output to a file.
1. Create a template
1. Add two tasks to the template
1. List templates in `application/json`
1. Show the detailed information about the template in `application/json`
1. Create a checklist with the tasks of the template
1. List checklists in `application/json`
1. Create a checklist with one task
1. List all uncompleted checklists, ordered by decreasing number of open tasks
1. Create tags named `school` and `urgent`.
1. Associate the `school` tag to all checklist
1. Associate the `urgent` tag to one checklist
1. Show the detailed information about the checklist with tag `urgent`, using `application/json`.
1. Exit the application.