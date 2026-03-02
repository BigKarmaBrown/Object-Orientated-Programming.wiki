## Classes
### Class for Book: 	
	Get and set book name.
	Get and set book ID.
	Get and set book author.
	Set book reserved and borrowed as false.
	Book constructor with name, ID, author, reserved and borrowed.

### Class for User:	
	Public: Get and set user name. 
            Get and set user ID.
	        Get and set amount of books reserved as 0.
	        Get and set amount of books borrowed as 0.
            User constructor with name number and passkey.
        Private: 
            User pass key and books overdue.

### Class for Librarians:
	Inherit details from user.

### Class for Admins:
	Inherit details from librarian.

### Class for a Library:
	Store all users in <User> vector.
	Store all users in <Book> vector.
	Store all users in <Librarian> vector.
	Store all users in <Admin> vector.
        addUser function that can be stored in the User vector.
        addBook function that can be stored in the Book vector.
        addLibrarian function that can be stored in the Librarian vector.
        addAdmin function that can be stored in the Admin vector.

Call the Library to be a library.



User pointer to findUserFunction that cannot be changed. References the string stored at user.

Librarian pointer to findLibrarianFunction that cannot be changed. References the string stored at user (Librarian is a type of user).

Admin pointer to findAdminFunction that cannot be changed. References the string stored at user (Admin is a type of user).

## Menus


### Login Menu: 	
	Prompts if you have an account. 
	No:	Shows make an account menu.
	Yes:    Shows type Menu.
	Else: Invalid input and asks again for input.

### Type Menu: 	
        Asks what type of account using a integer switch menu. If not put in correctly then clear the input buffer.
	      1: Shows User log in.
	      2: Shows Librarian log in.
        3: Shows Admin log in.
        4: Goes Back.
        Else: invalid input and asks again for input.
  
### User Log In Menu:
	Asks for Users name.
	Checks if Users name is a real account.
	Asks for Users passkey.
	Checks if Users passkey is correct.
	If correct details then User main Menu.
        If incorrect details then says that they are wrong and can reinput details.



### Librarian Log In Menu:
	Asks for Librarians name.
	Checks if Librarians name is a real account.
	Asks for librarians passkey.
	Checks if librarians passkey is correct.
	If correct details then Librarians main Menu.
        If incorrect details then says that they are wrong and can reinput details.


### Admin Log In Menu:
	Asks for Admin name.
	Checks if Admins name is a real account.
	Asks for l Admins passkey.
	Checks if Admins passkey is correct.
	If correct details then Admin main Menu.
        If incorrect details then says that they are wrong and can reinput details.

### Browse Books Menu:
        Loops for every book stored within the Books library. Outputs book name, ID, author.
 	Checks if book is reserved and display if the book is reserved or not.
        Checks if book is borrowed and display if the book is reserved or not.
        Informs user how to borrow a book.
        Prompts for user to input book ID to borrow. 
        Checks if book is borrowed.
	Yes: display book is already borrowed
        No: Book borrowed successfully and stores book in accounts ownBooks vector. Also implements booksBorrowed on their account by 1.

### View Own Books Menu:	
       Loop through ownBooks vector for each book. Show these books name, author and book ID.
       If the user inputs a string then go back a menu.

### Change Books Menu:
       Use a switch statement to take an integer input. If not put in correctly then clear the input buffer.
       If case 1: add book function. 
       If case 2: remove book function. 
       If case 3: go back menu. 
       Default: tells user invalid choice.
 
### Add Accounts Menu:
       Use a switch statement to take an integer input. If not put in correctly then clear the input buffer.
       If case 1: add User function. 
       If case 2: Add Librarian function. 
       If case 3: Add Admin function. 
       Default: tells user invalid choice.

### Manage User Accounts Menu:
       Use a switch statement to take an integer input. If not put in correctly then clear the input buffer.
       If case 1: add User Menu function is called to choose which type of account. 
       If case 2: remove function. 
       If case 3: Go back Menu. 
       Default: tells user invalid choice.

### User Main Menu:
      Use a switch statement to take an integer input. If not put in correctly then clear the input buffer.
      If case 1:  display the browse books menu.
      If case 2: View own borrowed Books menu.
      If case 3: log out of the account and show the user log in menu.
      Default: prompts user to input between 1 and 3.

### Librarian Main Menu:
      Use a switch statement to take an integer input. If not put in correctly then clear the input buffer.
      If case 1:  display the browse books menu.
      If case 2: View own borrowed Books menu.
      If case 3: shows the change books menu.
      If case 4: Display reservations menu.
      If case 5: Views, the automatically made report of overdue books.
      If case 6: log out of the account and show the user log in menu.
      Default: prompts user to input between 1 and 6.

### Admin Main Menu:
      Use a switch statement to take an integer input. If not put in correctly then clear the input buffer.
      If case 1:  display the browse books menu.
      If case 2: View own borrowed Books menu.
      If case 3: shows the change books menu.
      If case 4: Display reservations menu.
      If case 5: Views, the automatically made report of overdue books.
      If case 6: Manage User accounts menu is displayed.
      If case 7: Prompts for change systems limitations.
      If case 8: log out of the account and show the user log in menu.
      Default: prompts user to input between 1 and 6.



## Functions

### Add User:
      Asks for Users name. If not a string then asks again.
      Asks for a User Number. If not within correct digit amount, then prompts again.
      Asks for a user Passkey. If not within correct digit amount, then prompts again.
      Stores details as a new user and confirms to user that it was added successfully.


### Add Librarian:
     Asks for Librarian name. If not a string then asks again.
     Asks for a Librarian Number. If not within correct digit amount then prompts again.
     Asks for a Librarian Passkey. If not within correct digit amount then prompts again.
     Stores details as a new Librarian and confirms that Librarian was added successfully.

### Add Admin:
     Asks for Admin name. If not a string then asks again.
     Asks for a Admin Number. If not within correct digit amount then prompts again.
     Asks for a Admin Passkey. If not within correct digit amount then prompts again.
     Stores details as a new Admin and confirms that Admin was added successfully.

### Add Book:	
     Asks for Book name. If not a string then asks again.
     Asks for a Book ID number. If not within correct digit amount then prompts again.
     Asks for a Book Author. If not string then asks again.
     Shows input details and then asks for confirmation.
     Yes: Adds book details into a new book which is stored in book library.
    No: Returns to start of add book

### Create User:
	Pass new user attributed into parameters defined by User.

### Create Book:
	Pass new user attributed into parameters defined by User.

### Remove Book:
   Asks which book to remove and stores variable. 
   Asks for book ID and stores variable.
   Displays details and asks for verification.
      if yes: use an iterator to compare typed details to one stored as book.
      if no: tells user to try again.
      else: tells user invalid details.

### Remove User:
   Asks which user to remove and stores variable. 
   Asks for users ID and stores variable.
   Displays details and asks for verification.
      if yes: use an iterator to compare typed details to one stored as user.
      if no: tells user to try again.
      else: tells user invalid details.


## NOT DONE

### Reservations Menu:
### View Report:
### Change system limitations menu:
### Change Books Limit Menu
### Change Late Penalty Menu
### Change Reservations Expirations Menu
### Get Borrowed Limit
### Get Late Fee Penalty
### Get Reservation Expiration
### Set Borrow limit
### Set late Fee Penalty
### Set Reservation Expiration
### Print All Books
### Get Book Author
### Get Book ID
### Get Book Name
### Get Borrowed
### Get Reserved
### Set Book Author
### Set Book ID
### Set Book Name
### Set Borrowed
### Set Reserved
### Find Admin By Name
### Find Librarian by Name
### Find User By Name

## The Main:  
      Defines each Person/Book in each class and their parameters.
      Displays the login Menu as the starting point of the system.
      Returns nothing.

