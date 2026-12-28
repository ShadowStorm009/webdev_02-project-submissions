# Task Management App — Feature Enhancement Assignment

Continue the existing **Class 7 Task Management App**. Do not rebuild the application from scratch. Complete the assigned enhancements in its existing HTML, CSS, and JavaScript files.

## Starter Code Download

Download the [Task Management starter ZIP](./task-management-starter.zip) from this repository. It contains the existing Class 7 application source and its requirements.

1. Click the ZIP link above. If GitHub opens a file preview, click **Download raw file**.
2. Extract the downloaded ZIP on your computer.
3. Copy the extracted application files (`index.html`, `script.js`, and `style.css`) into your submission folder:

   ```text
   submissions/ROLL_NUMBER_STUDENT_NAME/task-management/
   ```

4. Continue and enhance those existing source files.

Do **not** submit the ZIP itself as your completed assignment. Do not rebuild the application instead of extending the existing starter code.

## Required tasks

### Task 1: Project name validation

Implement proper validation when creating a project:

- Reject empty project names and names containing only spaces.
- Remove unnecessary spaces from the beginning and end of the project name.
- Require a name between 3 and 30 characters.
- Prevent duplicate project names, regardless of uppercase or lowercase letters.
- Display an appropriate error message when validation fails.
- Clear the input field and error message after successful project creation.

### Task 2: Ticket form validation

Add validation to the existing ticket creation modal:

- Require a title between 3 and 60 characters after trimming surrounding spaces.
- Require a description between 5 and 300 characters after trimming surrounding spaces.
- Reject empty or whitespace-only titles and descriptions.
- Ensure the priority is one of **High**, **Medium**, or **Low**.
- Allow ticket creation only when a project is selected.
- Display relevant validation messages without closing the modal or clearing the entered information.
- Create the ticket and close the modal only when all validations pass.

### Task 3: Edit an existing ticket

Implement the existing **Edit** button on each ticket card:

- Open the existing ticket modal when **Edit** is clicked.
- Populate the form with the selected ticket's title, description, and priority.
- Change the modal heading to **Edit ticket** and the submit button text to **Save changes**.
- Apply the same validation rules used during ticket creation.
- Update only the selected ticket; do not change its ID or create a duplicate ticket.
- Update the ticket card and its priority colour after saving.
- Discard unsaved changes if the modal is closed or `Escape` is pressed.
- Reset the modal to create mode after editing or cancelling.

### Task 4: Delete a ticket

Implement the existing **Delete** button on each ticket card:

- Ask the user for confirmation before deleting a ticket.
- Delete only the selected ticket from the active project.
- Do not delete anything if the user cancels the confirmation.
- Update the ticket list and ticket count immediately after deletion.
- Display an appropriate empty-state message when the last ticket is deleted.
- Leave tickets belonging to other projects unaffected.

### Task 5: Search tickets

Add a search input above the ticket cards in the main workspace:

- Search tickets using their title and description.
- Display matching tickets as the user types.
- Make the search case-insensitive and ignore surrounding spaces in the search query.
- Search only within the currently selected project.
- Display **No matching tickets found** when no tickets match.
- Restore the ticket list when the search input is cleared, respecting any active priority filter.
- Reset the search when switching projects and disable it when no project is selected.
- Ensure searching does not modify or delete stored tickets.

For example, searching for `login` should display tickets such as **Create Login Page** and **Fix Login Bug**, as well as tickets with `login` in their description.

### Task 6: Filter tickets by priority

Add a priority filter in the main workspace:

- Provide four options: **All**, **High**, **Medium**, and **Low**.
- Display all tickets by default.
- When a priority is selected, display only matching tickets from the active project.
- Allow search and priority filtering to work together.
- Show the visible count out of the total, for example, **Showing 2 of 5 tickets**.
- Display an appropriate message when no tickets match the selected filter.
- Reset the filter to **All** when switching projects and disable it when no project is selected.
- Ensure filtering does not modify the original ticket list.
- Ensure creating, editing, or deleting tickets respects the current search and filter.

### Task 7: Mark tickets as completed or pending

Introduce a completion status for each ticket:

- Every newly created ticket has **Pending** status by default. Treat existing tickets without a status as pending.
- Add a checkbox or button to mark a ticket **Completed**.
- Allow completed tickets to be marked **Pending** again.
- Visually distinguish completed tickets using a suitable style, such as a strikethrough on the title.
- Display the current status on each ticket card while retaining its priority colour.
- Display a completion summary for the active project, for example, **2 of 5 tickets completed**.
- Calculate the summary using all tickets in the project, even when a filter is active.
- Ensure editing a ticket or switching projects does not reset its completion status.

### Task 8: Rename an existing project

Add an option to rename the currently selected project:

- Provide a **Rename Project** button in the main workspace.
- Allow the user to enter a new project name.
- Apply the Task 1 project-name validation rules, excluding the project being renamed from the duplicate-name check.
- Update the project name in both the sidebar and the main workspace heading.
- Retain all existing tickets and the current project selection after renaming.
- Make no changes if the user cancels the rename operation.
- Hide or disable the rename option when no project is selected.

### Task 9: Delete an existing project

Add an option to delete the currently selected project:

- Provide a **Delete Project** button in the main workspace.
- Ask for confirmation and inform the user that all tickets inside the project will also be deleted.
- Remove the selected project and all its tickets only after confirmation.
- Remove the deleted project from the sidebar.
- Clear the ticket list, search, filter, and completion summary, and reset the workspace to its initial state.
- Disable ticket creation and other project-specific controls until another project is selected.
- Leave other projects and their tickets unchanged.
- Allow users to create and select projects normally after deleting a project, including when all projects have been deleted.

### Task 10: Persist projects and tickets using Local Storage

Retain application data when the browser is refreshed or reopened:

- Store all projects and their respective tickets in Local Storage.
- Restore previously saved projects and tickets when the application loads.
- Save changes whenever a project is created, renamed, or deleted.
- Save changes whenever a ticket is created, edited, deleted, or marked completed/pending.
- Retain ticket titles, descriptions, priorities, IDs, and completion status after a refresh.
- Ensure deleted projects and tickets do not reappear after a refresh.
- Ensure newly created tickets receive unique IDs even after refreshing. Persist the next ticket ID so deleted IDs are not reused.
- Handle the first visit gracefully when no data exists in Local Storage.
- Ensure restored projects appear only once in the sidebar and can be selected normally.

## General instructions

- Complete the tasks using the existing HTML, CSS, and JavaScript files.
- Ensure every functionality works independently for each project.
- Update the underlying JavaScript data as well as the UI whenever a change is made.
- Retain the existing project selection, modal behaviour, and priority colours.

## Testing expectations

Test all functionalities together, including invalid inputs, empty projects, project switching, and browser refreshes. In particular, verify that:

- Invalid form values show the relevant messages and do not close the modal.
- Create, edit, delete, search, filter, and completion actions affect only the intended project and ticket.
- Search and priority filters work together and display the correct visible/total count.
- Cancelling a confirmation or rename leaves the original data unchanged.
- Project and ticket changes persist after refresh, including completion status and the next ticket ID.
- Deleting the final ticket or project leaves the workspace in the required empty state.

Follow the [main submission instructions](../../README.md) to submit your completed project.
