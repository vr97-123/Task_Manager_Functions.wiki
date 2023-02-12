Welcome to the Task_Manager_Functions wiki!

This Python program is a modified version of a previous Task Manager project that manages tasks. The program has functions for user registration, adding tasks, viewing all tasks or just those assigned to a user, marking tasks as complete, editing tasks, and generating reports. The program prevents duplicates in user registration and allows users to view, complete, and edit tasks easily. The admin user can generate two text files, task_overview.txt and user_overview.txt, that show statistics on tasks and users. The statistics can be displayed on the screen if the text files exist.

MAIN DESCRIPTION:
The Python program "task_manager.py" is a task management application that allows users to register, add tasks, view all tasks, and view their assigned tasks. The program has been modified to use functions to improve its modularity and add new functionality. The functions include:

reg_user - This function is called when the user selects the 'r' option to register a new user. It makes sure that the username is unique and prevents duplication of usernames in the user.txt file.

add_task - This function is called when the user selects the 'a' option to add a new task. It allows the user to add task details such as the task name, assigned user, due date, and completion status.

view_all - This function is called when the user selects the 'va' option to view all tasks listed in the tasks.txt file. It displays all tasks in an easy-to-read format.

view_mine - This function is called when the user selects the 'vm' option to view all tasks assigned to them. It allows the user to select a specific task, mark it as complete, or edit the task details such as the assigned user or due date.

Additionally, the program has an option to generate reports, which creates two text files task_overview.txt and user_overview.txt. task_overview.txt contains the total number of tasks generated, the number of completed and uncompleted tasks, the number of overdue tasks, and the percentage of incomplete and overdue tasks. user_overview.txt contains the total number of registered users, the total number of tasks, the number of tasks assigned to each user, the completion status of the tasks, and the percentage of incomplete, overdue, and completed tasks for each user.

The program also allows the admin to display statistics by reading the data from the task_overview.txt and user_overview.txt files and displaying the data in a user-friendly manner. If the files don't exist, the program will generate them before displaying the statistics.