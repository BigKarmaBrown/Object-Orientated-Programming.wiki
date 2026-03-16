## Classes
### Class for Book: 	
	Get and set book name.
	Get and set book ID.
	Get and set book author.
        Get and set book due date.
	Set book reserved, overdue and borrowed as false.
	Book constructor with name, ID, author, reserved, dueDate, overDue and borrowed.

### Class for User:	
	Public: Get and set user name. 
            Vector for ownBooks.
            Get and set user ID.
	        Get and set amount of books reserved as 0.
	        Get and set amount of books borrowed as 0.
            User constructor with name number and passkey.
        Private: 
            User pass key and books overdue.

        Stores functions of: 
        addUser
        printAllBooks
        checkPasskey

### Class for Librarians:
	Inherit details from user.
        
        Stores functions of: 
        ViewReport
        addBook

### Class for Admins:
	Inherit details from librarian.
        
        Stores functions of: 
        addLibrarian
        addAdmin

### Class for a Library:
	Store all users in <User> vector.
	Store all books in <Book> vector.
	Store all librarians in <Librarian> vector.
	Store all admins in <Admin> vector.
        addUser function that can be stored in the User vector.
        addBook function that can be stored in the Book vector.
        addLibrarian function that can be stored in the Librarian vector.
        addAdmin function that can be stored in the Admin vector.

        removeUser function that can be removed from the User vector.
        removeBook function that can be removed from the User vector.
        searchBookName

        Store the current active user
        Stores Functions of:
                   searchBookName
                   findUserByName                  
                   findLibrarianByName
                   findAdminByName
                   findBookByName
                   getBorrowedLimit
                   setBorrowedLimit
                   getreservationExpiration
                   setreservationExpiration
                   getlateFeePenalty
                   setlateFeePenalty
                   setBookBorrowedLength
                   getBookBorrowedLength
                   decreaseBookDueDate
                   requestReservation
                   approveReservation
                   printReservationRequests
                   printOwnBooks
                   returnOwnBooks
                   checkOverDueToBooks
                   setCurrentUser
    
           Private: 
                  Borrowed limit, Reservation Expiration, Late Fee penalty and Book Borrowed Length.
                  
                  
                  

### Class for Reservation Request:  
        Pointer to user
        Pointer to book


Call the Library to be a library.



User pointer to findUserFunction that canNOt be changed. References the string stored at user.

Librarian pointer to findLibrarianFunction that canNOt be changed. References the string stored at user (Librarian is a type of user).

Admin pointer to findAdminFunction that canNOt be changed. References the string stored at user (Admin is a type of user).

## Menus


### Login Menu: 	
	Prompts IF you have an account. 
	NO:	Shows make an account menu.
	YES:    Shows type Menu.
	ELSE: Invalid input and asks again FOR input.

### Type Menu: 	
        Asks what type of account using a integer SWITCH menu. IF not put in correctly THEN clear the input buffer.
	      1: Shows User log in.
	      2: Shows Librarian log in.
        3: Shows Admin log in.
        4: Goes Back.
        ELSE: invalid input and asks again FOR input.
  
### User Log In Menu:
	Asks FOR Users name.
	Checks IF Users name is a real account.
	Asks FOR Users passkey.
	Checks IF Users passkey is correct.
	IF correct details THEN User main Menu.
        IF incorrect details THEN says that they are wrong and can reinput details.



### Librarian Log In Menu:
	Asks FOR Librarians name.
	Checks IF Librarians name is a real account.
	Asks FOR librarians passkey.
	Checks IF librarians passkey is correct.
	IF correct details THEN Librarians main Menu.
        IF incorrect details THEN says that they are wrong and can reinput details.


### Admin Log In Menu:
	Asks FOR Admin name.
	Checks IF Admins name is a real account.
	Asks FOR l Admins passkey.
	Checks IF Admins passkey is correct.
	IF correct details THEN Admin main Menu.
        IF incorrect details THEN says that they are wrong and can reinput details.

### Browse Books Menu:

	calls to print all books function.
 	Checks IF book is reserved and display IF the book is reserved or Not.
        Checks IF book is borrowed and display IF the book is reserved or Not.
       
        Prompts FOR user to input book name to borrow. 
        Checks IF book is borrowed.
	
        IF NO: Book borrowed successfully and stores book in accounts ownBooks vector.  Increments booksBorrowed on their account by 1. Gets Book borrowed length and displays that is how long user has to return the book. Gets BookDueDate and set it to current time + get Book Borrowed Length.
        IF YES:  Check if user has already got a book reserved.
 
                IF YES: display users can only reserve one book.
                IF NO: display book is already borrowed then check if book has been reserved.
              
                          IF NO: display that a reservation request has been sent and set the users  book reserved to true. 
                          IF YES: display book is already reserved.




### View Own Books Menu:	
      IF user has no books, display user has no books.
      Calls on printOwnBooks function with the current user as the parameter.
      Takes input of books name.
      IF book name matches book form ownBook, calls the returnOwnBooks function. 
      ELSE returns.


### Change Books Menu:
       Use a SWITCH statement to take an integer input. IF not put in correctly THEN clear the input buffer.
       IF case 1: add book function. 
       IF case 2: remove book function. 
       IF case 3: go back menu. 
       Default: tells user invalid choice.
 
### Add Accounts Menu:
       Use a SWITCH statement to take an integer input. IF Not put in correctly THEN clear the input buffer.
       IF case 1: add User function. 
       IF case 2: Add Librarian function. 
       IF case 3: Add Admin function. 
       Default: tells user invalid choice.

### Manage User Accounts Menu:
       Use a SWITCH statement to take an integer input. IF Not put in correctly THEN clear the input buffer.
       IF case 1: add User Menu function is called to choose which type of account. 
       IF case 2: remove function. 
       IF case 3: Go back Menu. 
       Default: tells user invalid choice.

### User Main Menu:
      Use a SWITCH statement to take an integer input. IF Not put in correctly THEN clear the input buffer.
      IF case 1:  display the browse books menu.
      IF case 2: View own borrowed Books menu.
      IF case 3: log out of the account and show the user log in menu.
      Default: prompts user to input between 1 and 3.

### Librarian Main Menu:
      Use a SWITCH statement to take an integer input. IF Not put in correctly THEN clear the input buffer.
      IF case 1:  display the browse books menu.
      IF case 2: View own borrowed Books menu.
      IF case 3: shows the change books menu.
      IF case 4: Display reservations menu.
      IF case 5: Views, the automatically made report of overdue books.
      IF case 6: log out of the account and show the user log in menu.
      Default: prompts user to input between 1 and 6.

### Admin Main Menu:
      Use a SWITCH statement to take an integer input. IF Not put in correctly THEN clear the input buffer.
      IF case 1:  display the browse books menu.
      IF case 2: View own borrowed Books menu.
      IF case 3: shows the change books menu.
      IF case 4: Display reservations menu.
      IF case 5: Views, the automatically made report of overdue books.
      IF case 6: Manage User accounts menu is displayed.
      IF case 7: Prompts FOR change systems limitations.
      IF case 8: log out of the account and show the user log in menu.
      Default: prompts user to input between 1 and 6.

### Reservations Menu: 
        Call to print reservation request function.
	Call to approve reservation request function.

### Change system limitations menu:
        Display Options FOR change borrowing books limit, Change late penalty, change reservations expiration using a SWITCH statement.
	IF case 1: display Change Borrowing Books Limit
	IF case 2: display Change Late penalty Menu
	IF case 3: display Change Reservation Expiration Menu
	IF case 4: display Change Book Borrow Length Meru
        IF case 5: return


### Change Books Limit Menu:
	Display current books borrowed limit.
	Take input FOR new limit and set current limit to new limit.
	Display new book limit has been changed.

### Change Late Penalty Menu: 
        Display current Late Penalty Fee.
	Take input FOR new Fee and set current fee to new fee.
	Display new book late penalty fee has been changed.

### Change Reservations Expirations Menu: 
        Display current Reservation Expiration.
        Take input FOR new Reservation Expiration and set current Reservation Expiration to new Reservation Expiration.
	Display new Reservation Expiration has been changed.

### View report Menu: 
	FOR every user stored within the Users vector.
           FOR every book stored in the ownBook Vector inside of users.
		IF the book is overdue, get user and get book name.

### Change Book Borrow Length Menu:
        Display current Book borrow length.
        Take input FOR new Book borrow length and set current Book borrow length to new Book borrow length.
	Display new Book borrow length has been changed



## Functions

### Add User:
      Asks FOR Users name. IF Not a string THEN asks again.
      Asks FOR a User Number. IF Not within correct digit amount, THEN prompts again.
      Asks FOR a user Passkey. IF Not within correct digit amount, THEN prompts again.
      Stores details as a new user and confirms to user that it was added successfully.


### Add Librarian:
     Asks FOR Librarian name. IF Not a string THEN asks again.
     Asks FOR a Librarian Number. IF Not within correct digit amount THEN prompts again.
     Asks FOR a Librarian Passkey. IF Not within correct digit amount THEN prompts again.
     Stores details as a new Librarian and confirms that Librarian was added successfully.

### Add Admin:
     Asks FOR Admin name. IF Not a string THEN asks again.
     Asks FOR a Admin Number. IF Not within correct digit amount THEN prompts again.
     Asks FOR a Admin Passkey. IF Not within correct digit amount THEN prompts again.
     Stores details as a new Admin and confirms that Admin was added successfully.

### Add Book:	
     Asks FOR Book name. IF Not a string THEN asks again.
     Asks FOR a Book ID number. IF Not within correct digit amount THEN prompts again.
     Asks FOR a Book Author. IF Not string THEN asks again.
     Shows input details and THEN asks FOR confirmation.
     YES: Adds book details into a new book which is stored in book library.
     NO: Returns to start of add book

### Create User:
	Pass new user attributed into parameters defined by User.

### Create Book:
	Pass new user attributed into parameters defined by User.

### Remove Book:
       Asks which book to remove and stores variable. 
       Asks FOR book ID and stores variable.
       Displays details and asks FOR Verification.
      IF YES: use an iterator to compare typed details to one stored as book.
      IF NO: tells user to try again.
      ELSE: tells user invalid details.

### Remove User:
       Asks which user to remove and stores variable. 
      Asks FOR users ID and stores variable.
      Displays details and asks FOR Verification.
      IF YES: use an iterator to compare typed details to one stored as user.
      IF NO: tells user to try again.
      ELSE: tells user invalid details.

### Print Own  Books:  
	For every book stored in own books accessed by user, display the book name, author and ID.

### Set Colour:
	Get console output.
	Set console output to background colour and text colour.

### Request Reservation:  
      Add ReservationRequest function that can be stored in the ReservationRequest vector.

### Approve Reservation:  	
	FOR every requests in the ReservationRequest vector
      IF input of users name is the users name, then set the approval to true, book to reserved and display that the reservation was approved.
      IF input of books name is the books name, then set the approval to false, book to not reserved and display that the reservation was denied.
      ELSE: Reservation not found.

### Print Reservation Requests: 
       FOR I is 0. If I is less than the size of ReseverationRequests, increment I by one. 
      Display the number of the request, the users name that has requestsed. Also the books name.

### Return Own Books:  
      Pointer to the books that are in the ownBook vector accessed by the user. 
      FOR I is 0. If I is less than the size of books,  increment I by one. 
      IF the input of the name is the same as the books name then set book borrowed, erase the book from own books and display that it has been returned.


### Get Borrowed Limit: 
	Return borrowed limit.
### Get Late Fee Penalty: 
	Return Late fee penalty.
### Get Reservation Expiration: 
	Return Reservation Expiration
### Set Borrow limit: 
        Borrowed Limit = value.

### Set late Fee Penalty: 
	Late Fee Penalty = value.
### Set Reservation Expiration: 
	Reservation Expiration = value.
### Print All Books: 
        FOR every book in library of Books display their name, ID, Author.
	Check IF the book is borrowed and display YES or NO.
	Check IF the book is reserved and display YES or NO.
### Get Book Author: 
	Return book Author.
### Get Book ID: 
	Return book ID.
### Get Book Name: 
	Return book Name.
### Get Borrowed: 
        Return Borrowed.
### Get Reserved:
	Return Reserved. 
### Set Book Author: 
        Author = value.
### Set Book ID: 
	Book ID = value.
### Set Book Name: 
	Book Name = value.
### Set Borrowed: 
	Borrowed = value.
### Set Reserved: 
	Reserved = value.
### Set bookDueDate: 
        bookDueDate = value.
### Get bookDueDate:
	Return bookDueDate.
### Get OverDue:
	Return OverDue.
### Set OverDue: 
	OverDue = value.

### Find User By Name: 
        FOR every user within the User class, compare their name to name. 
        IF they match return the address of that User.
        IF they don’t return null pointer.
### Find Librarian by Name: 
        FOR every librarian within the Librarian class, compare their name to name. 
        IF they match return the address of that librarian.
        IF they don’t return null pointer.

### Find Admin By Name: 
        FOR every Admin within the Admin class, compare their name to name. 
        IF they match return the address of that Admin.
        IF they don’t return null pointer.



## The Main:  
      Defines each Person/Book in each class and their parameters.
      Displays the login Menu as the starting point of the system.
      Returns Nothing.

## Time related functions:
For some of these functions it would require an element that actually tracks time. I was advised against using time for this project. There is some functions commented out in the code that would rely on time being used. To simulate if books could be over due, the books "1984" and "It" are always set to being overdue.  The report would call to check if users books are overdue so only these 2 books will appear. To change this in the main when defining the books, put a 1 in the empty quotation marks as it would be easiest way to test this.

### Check Over Due To Books:
	IF the current time is the same as the book due date,
		Get book name and display  that the book is over due.
		Display that the user will be fined and get late fee penalty.
	
### Decrease Book Due Date:
	Detect if a day has passed.  
        FOR every book  stored inside of the book vector. 
        Set the book due date as the get book due date – 1.
        IF the current time is greater or equal to the get book due date then set the book as overdue to being true. 
        Set the book Reservation Expiration as the get Reservation Expiration  – 1.

