# Testing Strategy

| ****Test Number**** | ****Test Case**** | ****Input(s)**** | ****Expected Outcome**** | ****Actual outcome**** | ****Pass/Fail**** | Corrective Measure |
|---------------------|-------------------|------------------|--------------------------|------------------------|--------------------------|--------------------|
| 1 | Borrow book | String | Outputs “Invalid Input” | Reprints Menu Repeatedly | Fail | Changed the system to take books based on name rather than book ID |
| 2 | Log In | Not yes or no| Outputs “Invalid Input” | Outputs “Invalid Input” | Pass |  N/A |
| 3 | Change System limitation |1| Changes to change maximum books borrowed menu | Output “Change Borrowing Books limit” twice and wouldn’t accept input | Fail | System now displays options and takes input|
| 4 | Add Account |Valid name, User ID and Passkey| Adds Account that can log in | Account Added successfully | Pass | N/A |
| 5 | Add Admin via Admin |Valid name, User ID and Passkey | Adds Admin that can access all privileges |Adds Admin that can access all privileges | Pass | N/A |
| 6 | Log In | Input a string on the passkey log in| Would not display anything | Repeatedly printed "Enter user passkey" | Fail | Changed log in to be passwords rather than passkey |
| 7 | Borrow Book | Book title | Displays message that book was borrowed | Reprints menu | Fail | Call the print menu rather than define it inside of the menu. Remove the clear screen function |
| 8 | View Reservation Requests | View menu | Displays all reservation requests | Displays reservation requests | Pass | N/A |
| 9 | View own books | View own books menu | Display list of books on ownBook vector | Display list of books on ownBook vector | Pass | N/A |
| 10 | Input invalid details at type menu | 123 | Displays invalid input and returns | System would not take input | Fail | Add system("Pause") and return beneath error prompt |
| 11 | Exit system | invalid input at login menu | System stops | error message saying to try again | Fail | Add an exit option as part of the menu |
| 12 | Report Menu | Report menu option | Displays overdue books | Dosnt display overdue books | Fail | N/A |


# Issues
## Common Issues
### Issue 1: Misspelling within string
<img width="940" height="252" alt="image" src="https://github.com/user-attachments/assets/dbb73aa5-acd2-4a2a-bc46-4e94b391bb24" />
<img width="829" height="95" alt="image" src="https://github.com/user-attachments/assets/0b5108ee-4797-4dbd-bffa-3f65ad0437a5" />

A very common issue that was reoccurring was misspelling within string. This would reoccur very frequently especially within menus or defining names within objects as it is not flagged for being misspelt. In the screenshot above the book that is being made is called "kiss the grils" which the real book it is supposed to be is "Kiss the girls" by James Patterson.

### Issue 2: Identifier not found 

<img width="641" height="158" alt="image" src="https://github.com/user-attachments/assets/db827076-6c0f-48ff-b7eb-dbb4b3d39a44" />

Often I would use switch statements for my menus which would call on other menus as seen as in the screenshot. The menu options would not be able find the menus I was referencing. 

### Issue 3: Calling functions differently

<img width="378" height="269" alt="image" src="https://github.com/user-attachments/assets/dfc9dffd-45f4-4059-8634-c494aece49ed" />

This issue came up a few times as most functions were called in the same way especially within my switch menus. This would be a steep learning curve as it would be a lot of trial and error.

### Issue 4: Formatting
<img width="940" height="340" alt="image" src="https://github.com/user-attachments/assets/2f58bdb3-855e-4ead-8146-18131aa18607" />

A seen in the image Came has requested to borrow the book the quickie. It looks awful as it is on different parts of the line. It alos did not break apart different words so it looks like one made up word. 

### Issue 5: Returning after input
<img width="917" height="184" alt="image" src="https://github.com/user-attachments/assets/38238864-170d-4d07-b6fe-9c49d7c31936" />

This issue would not let me see if their was an issue with the code or if a task was done successfully. this would be as once completed its message would instantly display and then the next menu would call to clear screen so we do not know how that task was carried out.


## Rare Issues

### Issue 6: Scripts continue to loop
<img width="940" height="605" alt="image" src="https://github.com/user-attachments/assets/ec3ebdad-7e7e-448a-9981-040d2d90c3f6" />

In some rare cases certain menus would repeatedly print the same thing where it is unreadable. It would eventually take all the memory causing stack overflow. 

### Issue 7: Making the project modular
<img width="1026" height="586" alt="image" src="https://github.com/user-attachments/assets/3162b80d-aab0-442e-a06a-ae88eb539cb9" />

Throughout the project I had kept everything within 1 file which made navigation and adding functions in the right place very tedious as I constantly had to scroll through a lot to find anything that I was looking for. As seen in the screenshot once I had started breaking the file into smaller ones there was plenty of errors occurring.


### Issue 8: Spaghetti code
<img width="816" height="1031" alt="image" src="https://github.com/user-attachments/assets/e48ecf68-c80a-4809-a451-433aa8f50d83" />

Most functions that I built had very little roles to fill and would be straight forward. One of my biggest functions is Browse Books Menu as it shows all the books and allows to borrow books. The entire length of the screenshot shows that it was too long to fit on the screen clearly as it was over complicated within if statements as it does so many checks.


### Issue 9: Iterators

<img width="431" height="88" alt="image" src="https://github.com/user-attachments/assets/1cd7e58a-8e9b-4021-8269-c39007f5b397" />

When working on the removeBook() and removeUser() functions I could not think of a way to delete users. The closest I have to this would be accessing Books and printing their details by printing and checking each attribute. I wanted to to access the User/Book by its name and and have a second authentication as their might be multiple with the same name.

### Issue 10: Exception thrown
<img width="251" height="66" alt="image" src="https://github.com/user-attachments/assets/d48bc909-b234-475f-82ad-42d1ea942fb6" />

Within the change system limitations I found this issue when I tried calling the getlateFeePenalty, getReservationExpiration and getBorrowLimit. This is due to not knowing where to store these variables.

# Solutions
## Common Issues Solution

### Solution 1: Misspelling within string
The solution to misspelling within string was rigorous testing and peer review. I had some people within my class look at my code which had then been brought to my attention. Through this process when I test my code it also helps to proof read once text is displayed.

### Solution 2: Identifier not found
Fixing identifier not found had a couple of fixes. It would be that I miss-called the function such as from "LateFeePenaltyMenu" to "LatePenaltyMenu". Sometimes it would be that I was calling from another file and at the top I had forgot to reference other header files. A final fix that would work would be the parameters. The parameters would need to exactly match between function prototypes and the actual definition.

### Solution 3: Calling functions differently
Calling functions in different ways made it more understandable on how to call from classes. As seen in the screenshot on Issue 3 I was calling the function but it was inside of the Library class. I had to call it as Library.removeUser(). This would work as there was also no parameters when defined. Where as the AddAccountMenu() called on the library within its parameters as it is accessing the library object which stores all the vectors.

### Solution 4: Formatting
For this issue if it was to display multiple components and attribute I would keep the text on the left side of the screen. if it taking one input I would push it to the middle of the screen. this was it looks simple and easier on the eyes.

### Solution 5: Returning after input
To deal with this issue I would use system("Pause") that way we can see if a successful message would display or an error message. This was very useful for user friendliness and debugging.

## Rare Issues Solution
### Solution 6: Scripts continue to loop
To fix infinite looping of the same menu I used cin.clear(). When a user put something invalid it would print the menu again and remember the most recent invalid input so it would print again. Using cin.clear() removes their previous answer allowing new input and no repition.


### Solution 7: Making the project modular
Breaking the file down into smaller ones was one of the longest parts of the project. After being advised to do this in class I was given a demonstration. This was how I started to break it down until later I used a YouTube tutorial to help me when I was going to finish breaking it down. After that there was an issue with parameters that kept on persisting. I used ChatGPT as a tool to help me identify what I was missing. Then I fixed the issue as it was referencing the Library class where all the vectors are stored and what the library object is called (Library& library).

### Solution 8: Spaghetti code

To manage the spaghetti code into something readable I simplified parts of it and placed checks after each other rather than wrapping if statements inside of one another. I moved a lot of the logic into a printAllBooks() function inside of the Users class. This made the menu shorter. I then moved the reserve logic after the borrow logic rather than checking at the same time as it only needs to be accessed if they are not at the max books borrowed and the book is already borrowed. Now also at every point it displays a different message, this was if an error occurs I can find out where it went wrong.

### Solution 9: Iterators


Iterators was difficult to implement as they were new to me. To fix this I followed and watched a tutorial which showed me how to go through a Class one by one and compare values to local variables. Users.erase(it); was recommended on a website called GeeksForGeeks.

### Solution 10: Exception thrown

For this issue I moved the variables into the library class. this was I had a place to access them from and it logically makes sense to store it there. It is stored as a private function within that class and it is defined and has a variable assigned to them giving them a value when you initially launch the system.

