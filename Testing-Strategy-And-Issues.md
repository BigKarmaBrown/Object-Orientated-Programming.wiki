# Issues
## Common Issues
### Issue 1: Misspelling within string
<img width="940" height="252" alt="image" src="https://github.com/user-attachments/assets/dbb73aa5-acd2-4a2a-bc46-4e94b391bb24" />
<img width="829" height="95" alt="image" src="https://github.com/user-attachments/assets/0b5108ee-4797-4dbd-bffa-3f65ad0437a5" />

A very common issue that was reoccurring was misspelling within string. This would reoccur very frequently especially within menus or defining names within objects as it is not flagged for being misspelt. In the screenshot above the book that is being made is called "kiss the grils" which the real book it is supposed to be is "Kiss the girls" by James Patterson.

### Issue 2: Identifier not found 

<img width="641" height="158" alt="image" src="https://github.com/user-attachments/assets/db827076-6c0f-48ff-b7eb-dbb4b3d39a44" />

Often I would use switch statements for my menus which would call on other menus as seen as in the screenshot. The menu options would not be able find the menus I was referencing. 

### Issue 3: 
### Issue 4: 
### Issue 5: 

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


### Issue 9: 
### Issue 10: 

# Solutions
## Common Issues Solution

### Solution 1: Misspelling within string
The solution to misspelling within string was rigorous testing and peer review. I had some people within my class look at my code which had then been brought to my attention. Through this process when I test my code it also helps to proof read once text is displayed.

### Solution 2: Identifier not found
Fixing identifier not found had a couple of fixes. It would be that I miss-called the function such as from "LateFeePenaltyMenu" to "LatePenaltyMenu". Sometimes it would be that I was calling from another file and at the top I had forgot to reference other header files. A final fix that would work would be the parameters. The parameters would need to exactly match between function prototypes and the actual definition.

### Solution 3: 
### Solution 4: 
### Solution 5: 

## Rare Issues Solution
### Solution 6: Scripts continue to loop
To fix infinite looping of the same menu I used cin.clear(). When a user put something invalid it would print the menu again and remember the most recent invalid input so it would print again. Using cin.clear() removes their previous answer allowing new input and no repition.


### Solution 7: Making the project modular
Breaking the file down into smaller ones was one of the longest parts of the project. After being advised to do this in class I was given a demonstration. This was how I started to break it down until later I used a YouTube tutorial to help me when I was going to finish breaking it down. After that there was an issue with parameters that kept on persisting. I used ChatGPT as a tool to help me identify what I was missing. Then I fixed the issue as it was referencing the Library class where all the vectors are stored and what the library object is called (Library& library).

### Solution 8: 
### Solution 9: 
### Solution 10: 

