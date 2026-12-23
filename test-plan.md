Write your One-Page Test Plan
Your mentor wants five important sections.

I'll explain each one.
1. Scope
Scope means what you will test and what you will not test.

In Scope:
- Add Todo
- Edit Todo
- Delete Todo
- Complete Todo
- Todo counter
- Filters (All, Active, Completed)
- Empty input validation
- Whitespace validation
- Long text validation
Out of Scope:
- Backend API testing
- Payment functionality
- User registration
- Login functionality
- Mobile application testing
2. Testing Approach
Write:
- Manual Testing: Yes
- Functional Testing: Yes
- Boundary Value Testing: Yes
- Equivalence Partition Testing: Yes
- Exploratory Testing: Yes
- Automation Testing: Future scope using Playwright.
- Browser: Chrome or Firefox on Ubuntu.
3. Test Data and Environment
Environment:
- Operating System: Ubuntu Linux
- Browser: Google Chrome or Firefox
- Application: TodoMVC
Test Cases
| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC01 | Add a valid Todo | Enter "Buy Milk" and press Enter. | Todo should be added successfully. |
| TC02 | Empty Todo validation | Leave the input empty and press Enter. | Empty Todo should not be added. |
| TC03 | Whitespace-only validation | Enter five spaces and press Enter. | Todo should not be added. |
| TC04 | Very long Todo | Enter a 500-character task and press Enter. | Application should handle long text without crashing or breaking the layout. |
| TC05 | Zero Todo items | Open the application without adding any tasks. | Empty list should appear. |
| TC06 | One and multiple Todo items | Add one task, then add two more tasks. | All three tasks should appear correctly. |
| TC07 | Todo counter | Add three tasks and complete one. | Counter should show "2 items left". |
| TC08 | Edit Todo | Double-click a task, change its text and press Enter. | Updated text should appear. |
| TC09 | Active and Completed filters | Add three tasks, complete one, select Active and Completed. | Each filter should display the correct tasks. |
| TC10 | All filter | Select All after using Active or Completed filters. | All tasks should appear. |

Important: These are test cases you need to execute. Don't mark them Pass until you have actually tested them.

Execute the 10 Test Cases

Now open the application.
 1

Open Firefox or Chrome.

Visit:

TodoMVC Application

You should see a page with the heading:

todos

And an input field:

"What needs to be done?"
 2: Execute TC01 (Add Todo)

    Click the input field.
    Type Buy Milk.
    Press Enter.
    Check whether Buy Milk appears.

Expected result: Buy Milk should appear.

Result: PASS if it works.
 3: Execute TC02 (Empty Todo)

    Click the input field.
    Don't enter anything.
    Press Enter.

Expected result: No empty task should appear.
 4: Execute TC03 (Whitespace)

    Click the input field.
    Press the spacebar five times.
    Press Enter.

Expected result: A task containing only spaces should not be added.
 5: Execute TC04 (Long Text)

    Copy a paragraph containing approximately 500 characters.
    Paste it into the input field.
    Press Enter.
    Check whether the application handles it correctly.

Expected result: The application should not crash or display a broken layout.
 6: Execute TC05 (Zero Items)

    Refresh the application.
    Make sure there are no existing tasks.
    Observe the page.

Expected result: No Todo items should be displayed.
 7: Execute TC06 (One and Many Items)

Add:

    Learn Java
    Learn SQL
    Learn Testing

Expected result: All three tasks should appear.
 8: Execute TC07 (Counter)

    Add three tasks.
    Complete one task by clicking its checkbox.
    Look at the bottom counter.

Expected result:

2 items left

Also check the singular case:

If only one active task remains, the counter should show:

1 item left
 9: Execute TC08 (Editing)

    Add a task called Learn Java.
    Double-click on Learn Java.
    Edit the name to Learn JavaScript.
    Press Enter.

Expected result: Learn JavaScript should appear.
 10: Execute TC09 and TC10 (Filters)

Add three tasks:

    Task 1
    Task 2
    Task 3

Complete Task 1.

Now click:

Active

Expected result:

    Task 2
    Task 3

Now click:

Completed

Expected result:

    Task 1

Now click:

All

Expected result:

    Task 1
    Task 2
    Task 3

Your 10 test cases are now ready for execution.
 6: Perform 30-Minute Exploratory Testing

This is the second part of your assignment.

First understand:

What is Exploratory Testing?

Exploratory Testing means testing an application without following only predefined test cases.

You explore the application, try different actions, find unexpected behaviour and record your observations.

Your mentor wants a 30-minute testing session.
 1: Create an Exploratory Testing Charter

A charter explains what you want to explore.

Write:

Charter Title: TodoMVC Exploratory Testing

Objective:

To explore the TodoMVC application and identify unexpected behaviour related to adding, editing, deleting, completing and filtering Todo items.

Duration: 30 Minutes

Testing Type: Manual Exploratory Testing

Application: https://demo.playwright.dev/todomvc/
 2: Divide your 30 minutes

Follow this schedule.
Time	Activity
0–5 minutes	Explore the application and add Todo items.
5–10 minutes	Test empty input, spaces and long text.
10–15 minutes	Explore editing and deleting tasks.
15–20 minutes	Explore completing and uncompleting tasks.
20–25 minutes	Explore All, Active and Completed filters.
25–30 minutes	Check counter, refresh page and document observations.
 3: Try unusual scenarios

Don't just test normal functionality.

Try these:

Scenario 1: Duplicate Tasks

Add the same task twice.

Example:

    Learn Java
    Learn Java

Check whether both appear.

Scenario 2: Edit and Cancel

    Add Learn Java.
    Double-click it.
    Change it to Learn Python.
    Press Escape.

Check whether the original task returns.

Scenario 3: Complete and Uncomplete

    Add three tasks.
    Complete all three.
    Uncheck one task.

Check whether the counter updates correctly.

Scenario 4: Delete Tasks

    Add three tasks.
    Hover over one task.
    Click the X button.

Check whether only the selected task disappears.

Scenario 5: Refresh Page

    Add three tasks.
    Refresh the browser.
    Check whether tasks remain.

Record what actually happens
 7: Write Exploratory Testing Notes

After completing your 30-minute session, write your observations.

Use this format:
No.	Scenario	Observation	Status
1	Add duplicate tasks	Record what happened when duplicate tasks were added.	Pass/Fail
2	Edit and press Escape	Record whether original text was restored.	Pass/Fail
3	Complete all tasks	Record whether the counter showed zero.	Pass/Fail
4	Delete a task	Record whether the selected task disappeared.	Pass/Fail
5	Refresh application	Record whether tasks remained after refresh.	Pass/Fail

Important: These are exploratory scenarios, not confirmed bugs. Record actual results from your browser.
 4: Questions for Product Owner
Your mentor also wants questions you would ask the product owner.

Write these five questions:
1. Is there a maximum character limit for a Todo item?
2. Should duplicate Todo items be allowed?
3. Should whitespace-only input be rejected?
4. Should Todo items remain saved after refreshing the browser?
5. What should happen when a user edits a Todo item and presses Escape?
