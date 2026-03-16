## **Object-Orientated-Programming**
This Repository is based on making a a system for a library that is functional. Is is for module at University and to also help me learn the C++ language. It has different types of accounts on the system being User, Librarian and Admin. It should have the capabilities of an actual library scaled down. In the development of this I have simultaneously used 2 separate accounts being 'KarmaBrown' for my home PC and 'BigKarmaBrown' for external computers such as laptops or university computers. 

After going through the case study these requirements that I found were the ones that had seemed the most important to me. It articulates what levels of access each of the roles should be able to fill while also showing these non functions. I library system would support many non functions but these 4 seems the most important as its usability would be the reason anyone could easily use the system. If it was difficult no one would use the system on multiple occasions. This is covered by the User friendly non function. A responsive system would allow users to interact with the system in a desired way rather than trying to find alternatives. Updating status automatically is would also need to be highlighted as if multiple users were using the system then then can see if part of the system changes rather than both of them borrowing the same book. Notifying users would be useful as well as it would let them know if they have any outstanding books left to return.

### Requirements list
_Requirement -> use Case_ &
_N/A == Non-Function_
1. Log in Users, Librarians and Admins  -> Log In
2. Browse for books via author and title  -> Browse system
3. Borrow, return and reserve books  -> Manage books 
4. Add, Update , remove books from the system  -> Change books on system 
5. Handle borrowing and reservations  -> Manage user requests
6. Generate report of overdue books  -> Create report
7. Handle user accounts by adding or removing them  -> Manage user accounts
8. Set limitations and penalties on system  ->  Manage system limits
9. User friendly  -> N/A
10. Responsive system  -> N/A
11. Updates status automatically  -> N/A
12. Notify users  -> N/A

### Requirements list per Role
Users: 1, 2, 3, 9, 10 , 11, 12

Librarians: 1, 2, 3, 4, 5, 6, 9, 10 , 11, 12

Admins: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 , 11, 12

### Use Case Descriptions 
_Use Case: Description_

1. Login: Allows a user to access the systems information on a unique account.
2. Browse system: To be able to search through the system library to see which books are available, reserved or not on the system.
3. Manage books: Users to be able to view, return borrow and reserve their own or potential books.
4. Change books on system: Librarians and admins can add a new book entirely or remove books from the system. 
5. Manage user requests: Allows Librarians or admins to approve or deny users from reserving as a user may need several books for exams
6. Create report: A sheet that is viewable to show the librarian or admin that shows all the users with overdue books
7. Manage accounts: For users to add an account to the system. Admins can add a librarian as it has higher access.
8. Manage system limitations: To change late return penalty and borrowing limitations.
9. User friendly: The system to be readable and simple for new users.
10. Responsive system: Fast response times that work as intended. 
11. Updates status automatically: For the system to automatically change availability if a book is borrowed or returned.
12. Notify users: An automatic message to be sent to the users email about overdue books or if their reservation is ready.


### Use Case Descriptions (Low)
_USE CASE: Add book to system - Librarian_

1. Actor: None
2. System: Displays home menu
3. Actor: Selects manage system books
4. System: Offers choices to add or remove books or go back
5. Actor: Selects add book
6. System: Prompts for details
7. Actor: Provides book details
8. System: Displays info, prompts for verification
9. Actor: Confirmation
 10. System: Displays confirmation

_Extension: After step 9, if choice is false then loop back to step 6_

### Use Case Description 2 (Low)
_USE CASE: change system late penalty charge - Admin_

1. Actor: None
2. System: Displays main menu
3. Actor: Selects change system limitation
4. System: Displays different limitations that can change
5. Actor: Select penalty fee
6. System: Display current penalty fee and prompt for new fee
7. Actor: Input new value
8. System: Prompt for verification
9. Actor: Confirmation
 10. System: Display confirmation

_Extension: After step 10, return to step 2_
