# TA Contribution and Review Guide

Use this rubric to review student Pull Requests consistently. The assignment READMEs are the source of truth: [Task Management App](./class-projects/task-management/README.md) and [Type Master](./class-projects/type-master/README.md). Review only the project or projects assigned to the student. Type Master bonus challenges are optional and are not required for approval.

This rubric defines no marks or weighting; leave grading decisions to the TA.

## Task Management App — Feature Enhancement

For each task, verify the behavior in the browser and inspect the relevant code. A task is successful when its listed behavior works without breaking the existing project.

### 1. Project Name Validation

- **Verify:** Empty and whitespace-only names are rejected; surrounding spaces are trimmed; names must be 3–30 characters; duplicate names are rejected without regard to case. Validation errors are appropriate, and successful creation clears the input and error.
- **Edge cases:** Try empty input, spaces, lengths below/at/above the limits, and a duplicate with different capitalization.
- **Successful implementation:** Only valid, unique names create projects; the visible name is trimmed and the UI resets after success.

### 2. Ticket Form Validation

- **Verify:** A selected project is required; trimmed titles must be 3–60 characters; trimmed descriptions must be 5–300 characters; priority must be High, Medium, or Low. Invalid submissions show relevant errors without closing the modal or clearing entered information.
- **Edge cases:** Empty/whitespace-only values, values at and beyond each length boundary, invalid priority, and no selected project.
- **Successful implementation:** A ticket is created and the modal closes only after all validations pass.

### 3. Edit an Existing Ticket

- **Verify:** Edit opens the existing modal, loads the selected ticket's values, shows **Edit ticket** and **Save changes**, and uses the creation validation rules. Saving updates that ticket and its priority colour without changing its ID or creating a duplicate.
- **Edge cases:** Save valid and invalid edits; close the modal or press Escape with unsaved edits; cancel and then open create mode; confirm another ticket is unchanged.
- **Successful implementation:** Only the selected ticket is updated; unsaved edits are discarded on close/Escape, and the modal returns to create mode after saving or cancelling.

### 4. Delete a Ticket

- **Verify:** Deletion requires confirmation and updates the list and ticket count immediately. The selected ticket is removed only from the active project.
- **Edge cases:** Cancel confirmation; delete one of several tickets; delete the last ticket; verify another project's tickets remain.
- **Successful implementation:** Cancellation changes nothing, confirmation removes only the intended ticket, and the last-ticket empty state appears.

### 5. Search Tickets

- **Verify:** The workspace search matches ticket titles and descriptions as the user types, ignoring case and surrounding query spaces. It searches only the active project and shows **No matching tickets found** when appropriate.
- **Edge cases:** Match text in each field; vary case and surrounding spaces; search for no match; clear search while a priority filter is active; switch projects and test with no project selected.
- **Successful implementation:** Clearing search restores the list subject to the active filter; project changes reset search; searching never changes stored tickets.

### 6. Filter Tickets by Priority

- **Verify:** All, High, Medium, and Low are available; All is the default. Filtering applies only to the active project, combines with search, and reports visible versus total tickets.
- **Edge cases:** No matches, switching projects, no project selected, and creating/editing/deleting while search or a filter is active.
- **Successful implementation:** The filter resets to All on project switch, is disabled when no project is selected, and changes only the displayed list—not the underlying tickets.

### 7. Mark Tickets as Completed or Pending

- **Verify:** New tickets default to Pending; tickets without a saved status are treated as Pending. Users can toggle status both ways, and cards show status and a visual completed state while retaining priority colour.
- **Edge cases:** Toggle a ticket twice, edit it, switch projects, and inspect the completion summary while a filter is active.
- **Successful implementation:** Status is retained through edits and project switching; the summary counts all tickets in the active project, regardless of the active filter.

### 8. Rename an Existing Project

- **Verify:** The selected project can be renamed using Task 1 validation, with the current project excluded from duplicate-name checks. The sidebar and workspace heading update while tickets and selection remain intact.
- **Edge cases:** Empty/whitespace and too-short/too-long names, duplicate of another project, unchanged name, cancellation, and no selected project.
- **Successful implementation:** A valid rename updates the project consistently; cancelling changes nothing, and rename is hidden or disabled without a selected project.

### 9. Delete an Existing Project

- **Verify:** Deleting the selected project asks for confirmation and warns that its tickets will also be deleted. On confirmation, the project and its tickets are removed and the workspace resets.
- **Edge cases:** Cancel; delete one project while another exists; delete the final project; create and select a project afterward.
- **Successful implementation:** Other projects remain unchanged; the sidebar, ticket list, search, filter, and completion summary reset; project-specific controls remain disabled until a project is selected.

### 10. Persist Projects and Tickets Using Local Storage

- **Verify:** Projects and tickets restore on reload. Creation, renaming, deletion, ticket edits, and completion changes are saved. Ticket titles, descriptions, priorities, IDs, and completion status persist.
- **Edge cases:** First visit with no saved data; refresh after each type of change; delete a ticket/project and refresh; create a ticket after refresh and after deleting an ID; check that restored projects appear once.
- **Successful implementation:** Deleted data does not reappear, ticket IDs remain unique (the next ID is persisted so deleted IDs are not reused), and projects can be selected normally after restore.

## Type Master — Monkeytype Clone

The following three tasks are compulsory. Review optional work separately under [Bonus challenges](#bonus-challenges-optional).

### 1. Fix Existing Edge Cases

- **Verify:** Backspace re-evaluates letter states and moves the current position back cleanly; typing to or past the end does not throw a TypeError; clearing input does not use a `-1` letter index.
- **Edge cases:** Type correct and incorrect characters, backspace repeatedly, clear all input, and type through and beyond the final letter.
- **Successful implementation:** Letter classes and the current position reflect the current input, with no out-of-bounds or empty-input errors.

### 2. Dynamic Words and Sentences

- **Verify:** Words or quotes are stored in an array in `script.js`; letter spans are created with `document.createElement` and appended to the display container; `allLetters` is selected again after rendering.
- **Edge cases:** Load the initial text and render another word or sentence; verify every displayed character has the expected letter element and state handling.
- **Successful implementation:** Text is rendered dynamically rather than relying on hardcoded letter spans, and the updated letter collection is used.

### 3. Timer, Statistics, and Reset

- **Verify:** A countdown using `setInterval` starts on the first keystroke. WPM and Accuracy % are calculated and displayed when time ends or the text is completed. Reset clears the input, resets the timer, and loads fresh text.
- **Edge cases:** Confirm the timer does not start before typing; test timer completion and text completion; reset before and after starting and verify the next test can run.
- **Successful implementation:** Timer, results, and reset work together without stale state. No particular timer mode selector or extra result metric is required.

## Bonus Challenges (Optional)

Do not treat these as compulsory tasks or make their absence a reason to request changes.

- **Tailwind CSS redesign:** If attempted, check that Tailwind replaces the custom style block and that the responsive Monkeytype-inspired interface is usable.
- **Smooth blinking caret:** If attempted, check for a blinking vertical caret that follows the current letter.
- **Test modes and toggles:** If attempted, check the time choices (15s/30s/60s/120s), word choices (10/25/50/100), and punctuation/numbers toggles.
- **Keyboard shortcuts:** If attempted, check the quick restart shortcuts (Tab + Enter or Esc).
- **Detailed results screen:** If attempted, check Raw WPM, Net WPM, Accuracy %, correct/incorrect/extra characters, and Consistency.
- **Theme switcher:** If attempted, check that the theme selector changes the visual theme.
- **Personal best with `localStorage`:** If attempted, check that the highest WPM is saved and displayed per mode.
- **Sound effects:** If attempted, check keyboard/error sounds and the mute toggle.

## General Code Quality

- [ ] DOM changes update the intended elements and reflect the underlying data.
- [ ] Event handlers are attached to the appropriate controls and do not leave stale state.
- [ ] JavaScript is readable and organized.
- [ ] Variables and functions have meaningful names.
- [ ] Repeated logic is not duplicated unnecessarily.
- [ ] Invalid inputs and relevant empty states are handled.
- [ ] Existing starter functionality and behavior are maintained.
- [ ] No unnecessary dependencies are introduced.

## TA Review Checklist

### Submission structure

- [ ] The PR changes files under one valid `submissions/26bcsXXXXX_STUDENT_NAME/` directory only.
- [ ] The student folder contains only `task-management/`, `type-master/`, or both.
- [ ] The PR contains only the project or projects assigned to the student.
- [ ] No other student's work or unrelated repository files were changed.

### Functionality and edge cases

- [ ] I tested the applicable compulsory tasks from the project rubric.
- [ ] I tested relevant boundaries, invalid inputs, empty states, cancellations, and project switching.
- [ ] For Task Management, I tested persistence across a browser refresh.
- [ ] For Type Master, I tested Backspace, empty input, end-of-text behavior, timer, and reset.
- [ ] Optional bonuses, if present, are treated as optional and do not replace required tasks.

### Code quality and outcome

- [ ] DOM manipulation, event handling, readability, and existing functionality were reviewed.
- [ ] No unnecessary dependencies or unrelated changes were found.
- [ ] I recorded clear feedback and selected a review outcome below.

## Review Outcome

Choose one outcome and explain it in the PR review:

- **Approved:** The applicable requirements are successfully implemented and the submission is ready to accept.
- **Changes Requested:** One or more requirements are incomplete, incorrect, or need clarification. List the specific behavior and suggested correction.
- **Rejected:** The submission is invalid or unrelated (for example, it does not follow the submission structure or is not the assigned project).

Do not assign marks or weighting through this rubric; those decisions remain with the TA.
