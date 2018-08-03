**Proposal**
## Mission and Vision
Many people that frequently share expenses (i.e. roommates, couples, group vacations) need a way of recording expenses to assure that all parties involved are paying an agreed upon amount. The mission of ReceiptAppTBD is to create an environment where people can keep better track of their spending and also divvy up shared expenses.   
ReceiptAppTBD will offer several features with the goal of allowing users to record receipts, recall receipts and share expenses with other users.  Users will be able to log their receipts and the details attached to those receipts (i.e. date, type of expense, location of expense, misc. comments).  Once those receipts are logged the user can search for specific receipts by keyword, location, date or type of expense.  Users will also be able to create groups.  These groups can be joined by other users with the goal of monitoring who is paying for what and how much money someone is potentially owed for the group’s shared expenses.  

## Intended Audience: Goals and Information Needs
The ReceiptAppTBD is targeted toward individuals that are sharing expenses. Roommates, people going on group vacations, couples or anyone that wants to split the cost of multiple expenses will be able to use this app.  Because it seeks to provide functionality for a variety of people, the ReceiptAppTBD will be designed for all ages and groups. 

_User goals: _The system seeks to deliver a user-friendly inventory system allowing users to easily record new receipts, and search for receipt information.  Users will also be able to split multiple shared expenses and determine the percentage of the expenses that each person is responsible.  This will allow users to efficiently determine an explicit amount of money that a person is owed.  Users will have the following goals in accomplishing these tasks:

* Create new receipt record
* Search for receipt information via keyword, category, location, or date.
* Update receipt record
* Delete receipt record
* Create new group
* Invite user to group
* Update group 
* Delete group
* Determine the percentage of expenses that each person is responsible. 

_Information needs: _

## Planned Content and Functionality
The site will manage and display a variety of content.  This content includes comprehensive receipt inventory information, including spender name, location, date, time, payment type, and miscellaneous comments.  It will display the receipt information for the individual that logged the receipt record as well as any other receipt information logged by other people in a shared expenses group.  Within shared expense groups, information regarding how much money is owed to certain members will be calculated and displayed.  

The ReceiptAppTBD will allow users to interact with this content using a variety of functionality, starting with a Home Page which provides navigation to major site features.  Users visiting the site will be prompted to register on the Registration page, providing brief personal information and preferences (e.g. name, phone, email, payment type).  Users who already have a membership can login via the Login page.

Users will be able to create “Shared Expense Groups” in the Create New Group page.  These “Shared Expense Groups” are open to other users that will share expenses with each other.  In creating a new group a user will need to provide a group name, the usernames of the users to be invited and the percentage of the expenses each person will pay.  In regards to determining the percentage of expenses for each person the default will be an even split of expenses unless stated otherwise.   

Once at least one group is created, users will be able to create “Receipt Records” in the Create New Receipt page. These “Receipt Records” are open to all users to record expenses.  In creating a new record a user will need to provide the record name, the amount spent, type of expense (i.e. groceries, entertainment), and “Shared Expense Group” the receipt will fall under.  Users will only be able to select “Shared Expense Groups” that they belong. 

Users will be able to search for previous expenses in the Browse Past Expenses page. Users will be able to search by keyword, type of expense, or “Shared Expense Group” and view all results in an index.  Users will be able to view the “Receipt Records” when clicking the specified record.   

Users will have the access to update and delete “Receipt Records” if they are the creator of the group the receipt record belongs to, or the creator of the receipt record.  Users will also be able to update and delete “Shared Expense Groups” if they are the creator of the group.  

## Strategy and Design (to be completed)

## Standards (to be completed)
### Coding Standards
### Database Standards
### Visual Design Standards
### Guidelines
### Maintenance Procedures
### Maintenance Plan
### Website Maintenance Procedures
### Blueprint, Wireframes, and Design Sketches
### Blueprint
### Wireframes and Design Sketches
### Controlled Vocabulary
### Entity Relationship Diagram (ERD) (To be completed)

**Users**
* PK UserID
* FK Username
* First Name
* Last Name
* Email
* Phone

**ReceiptRecords**
* PK RecordID
* FK RecordTitleID
* Date
* Expense Type
* FK ExpenseAmount
* Expense Comments

**SharedExpenseGroup**
* PK GroupID
* GroupName
* FK TotalExpense

