## Use Cases for Library System //REWORK

<img width="839" height="738" alt="image" src="https://github.com/user-attachments/assets/6190bdfb-239d-4b94-b517-98cbd5ff1fa2" />

This use case diagram shows what each level of accessibility each role should have access to. It also conveys the inheritance through the classes and extensions of what else the system should be able to perform. 

## Collaboration Diagram: _Change Late Fee Penalty_//REWORK

<img width="337" height="146" alt="image" src="https://github.com/user-attachments/assets/b9e4485d-88b3-4663-9f6c-9796994333e7" />

This Collaboration diagram has been made to help in the process of making the functional code. It works as a guide to show within the 'Change Late Fee Penalty' which classes will be interacted with to make the function work. This would be showing that the penalty for users will be changed. These penalty's are assigned to the quantity of books overdue.

## Communication Diagram: _Change Late Fee Penalty_//REWORK
<img width="569" height="248" alt="image" src="https://github.com/user-attachments/assets/6d448aea-df2b-4326-90ed-27dde981120c" />

1. Start interface
2. Select change limits
3. Display Different limits
4. Get current user penalty
5. Input new Value. Create new limit.
6. Assign new value to update

This diagram is used to view the way that the system communicates between the given aspects of users and books. What is displayed on screen for the user is also given.

## Partial Class Diagram: _Change Late Fee Penalty_//REWORK

<img width="572" height="754" alt="image" src="https://github.com/user-attachments/assets/31436620-6d8d-4814-a1f5-1df678ce1ef6" />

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


## Partial Class Diagram: _Add Book_//REWORK

<img width="516" height="528" alt="image" src="https://github.com/user-attachments/assets/049000db-1b28-4d2a-8e50-3c9516dac08b" />

This Class diagram is used to convey how a book can be added to the system and is stored in the library. The library also stores the data of the librarian so that account has access to add books.
## High Level activity diagram: _Reserve book - user_

<img width="571" height="659" alt="image" src="https://github.com/user-attachments/assets/4ab33526-21cc-4383-a532-6a4e7ca8b865" />

Having a user reserve a book sends a request to librarians that are reviewed to be approved or declined. Admins are shown on this diagram to make Librarian accounts as they are the only class that can make them. Librarians or the admins can approve of this request from a user.

## Low Level activity diagram: _Add account - admin_//REWORK

<img width="491" height="758" alt="image" src="https://github.com/user-attachments/assets/8f3912eb-ea2f-4f35-bd2c-9cf2270b681a" />

Adding an account as an admin follows this process as shown. The same process applies to adding librarians. it also conveys the other routes to other subsystems.

## Class diagram: _System_//REWORK