## Use Cases for Library System 

<img width="839" height="738" alt="image" src="https://github.com/user-attachments/assets/6190bdfb-239d-4b94-b517-98cbd5ff1fa2" />

This use case diagram shows what each level of accessibility each role should have access to. It also conveys the inheritance through the classes and extensions of what else the system should be able to perform. 

## Collaboration Diagram: _Change Late Fee Penalty_

<img width="772" height="387" alt="image" src="https://github.com/user-attachments/assets/0b8cf646-45c8-4030-b4ef-0b412d8be723" />

This Collaboration diagram has been made to help in the process of making the functional code. It works as a guide to show within the 'Change Late Fee Penalty' which classes will be interacted with to make the function work. This would be showing that the penalty for users will be changed. These penalty's are assigned to the quantity of books overdue.

## Communication Diagram: _Change Late Fee Penalty_
<img width="671" height="265" alt="image" src="https://github.com/user-attachments/assets/42d83641-5e83-40fa-aded-a8ea19db9f75" />

1. Start interface
2. Select change limits
3. Display Different limits
4. Get current user penalty
5. Input new Value. Create new limit.
6. Assign new value to update

This diagram is used to view the way that the system communicates between the given aspects of users and books. What is displayed on screen for the user is also given.

## Partial Class Diagram: _Change Late Fee Penalty_

<img width="478" height="807" alt="image" src="https://github.com/user-attachments/assets/ee2d47a7-37ce-41b4-9b1e-b047638af3da" />

Changing the system limitations is shown on this partial class diagram as an Admin or Librarian can change or add system limitations. This is shown to impact the user from when they borrow the books and use the system. These changes can be shown to be stored within the library class.

## Collaboration Diagram: _Add Book_
<img width="325" height="156" alt="image" src="https://github.com/user-attachments/assets/416b11d1-500b-49ec-b10b-699166a648f5" />

This collaboration diagram is used to convey the relationship of the function add book and how it calls on the library class and the book class. It takes the book classes values and adds a new instance to the library of a new book.

## Communication Diagram: _Add Book_
<img width="575" height="232" alt="image" src="https://github.com/user-attachments/assets/fdf4c237-d497-456f-b494-80c8f9c64eaf" />

1. Start interface
2. Select manage book
3. Show choices for system
4. Add book selection
5. Get empty book details
6. Fill details 
7. Store into library

This communication diagram shows the interactions between the components of the system being the Library, Books and the addBook function.


## Partial Class Diagram: _Add Book_

<img width="489" height="799" alt="image" src="https://github.com/user-attachments/assets/9060588e-6c21-4442-8cee-f972097d1115" />

This Class diagram is used to convey how a book can be added to the system and is stored in the library. The library also stores the data of the librarian so that account has access to add books.
## High Level activity diagram: _Reserve book - user_

<img width="571" height="659" alt="image" src="https://github.com/user-attachments/assets/4ab33526-21cc-4383-a532-6a4e7ca8b865" />

Having a user reserve a book sends a request to librarians that are reviewed to be approved or declined. Admins are shown on this diagram to make Librarian accounts as they are the only class that can make them. Librarians or the admins can approve of this request from a user.

## Low Level activity diagram: _Add account - admin_

<img width="491" height="758" alt="image" src="https://github.com/user-attachments/assets/8f3912eb-ea2f-4f35-bd2c-9cf2270b681a" />

Adding an account as an admin follows this process as shown. The same process applies to adding librarians. it also conveys the other routes to other subsystems.

## Class diagram: _System_
<img width="1165" height="775" alt="image" src="https://github.com/user-attachments/assets/d4933bfe-d064-45f2-a5c4-fa1868e24b3e" />


This complete class diagram conveys how the entire system operates from storing data within the library to sending reservation requests. It displays all the classes values and functions. It has one error which I could not find a solution for which is that librarians and admins can approve of reservation requests. The only way to add this would be for lines to cross which would make the display messy and confusing to follow. It shows aggregation and composition, multiplicity, inheritance and association.