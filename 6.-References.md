## When I used these References 
### 1. GeeksforGeeks article
Early on in the development I had hard coded my log in menus as this was one of the first places I started. Changing this to a functional login system that can have new accounts added I would need to use pointers. Pointers are rather confusing as the syntax for them does confuse me so I used GeeksforGeeks to help me make notes from where I can refer back my my own journal from.

### 2. ChatGPT website
This tool has been used on a handful of occasions but not for replacing my role in this project. I have used this to proof read certain functions when an error persists that I cannot identify which usually is syntax issues. It has helped me on bigger issues like breaking the project into smaller sections when I couldn't find much help online. The final use is for specific tutorials to show me the process on how I can create certain functions such as findUserByName(). It would give me the clues and help me find the answer by making me a tutorial I could use for my function. I would then take this logic and use it myself for other functions.


### 3. YouTube video
Once I had started breaking my project down into smaller, more modular files I wasn't to confident if I was doing it correct. I kept confusing myself with the difference between (.h) and (.cpp) files. I also thought that both files had to reference each other such as Example.cpp and Example.h both had to refence each other. This YouTube video helped guide me.

### 4. YouTube video
I used this YouTube video to understand iterators. I was suggested to use iterators to look through a Class to compare. I used this for my removeBook() and removeUser() functions. It was a basic video to help understand core ideas. I used some of the logic near the end of the video in my own Library system.

### 5. GeeksforGeeks article
This website was used for one line of my code as it showed me how to erase using an iterator. It was the final piece I needed to finish my remove functions.

### 6. GeeksforGeeks article
GeeksForGeeks has been very useful for me. This particular article gave me the correct syntax and structure to use when writing pseudo code for this part of the assignment.

### 7. GeeksforGeeks article
Using find() was something I did not use in the end as I used a find_if(). It was worth including as when I was researching how to use the find, the find_if worked better in what I was aiming to do as it was a search function. This was because there was a condition for it to match with book names or author names. 

### 8. Stack Overflow Discussion
This is the website which showed me how to use a find_if statement as shows how to use one and that I could use within my own project which is still present inside of the SearchBookByName function.

### 9. Stack Overflow Discussion
More often than not I wouldn't test my code once the logic had made sense to me so when I started trying to make incorrect inputs it would exit the program. One commenter on this thread posted about pausing to display an error message rather than just refreshing the page. So I have put system"Pause" throughout my project around error messages.

### 10. Microsoft Copilot
At a few different points throughout this I have edited how the system remembers who is logged in. Microsoft Copilot explained to me why my logic did not work and helped me to finds a solution. Since then on every main menu it displays who is logged in which helped with debugging. 

### 11. GeeksforGeeks article
When making a search function a pattern that emerged was that only one word names would search. This would be due to cin just staking only the first word and voiding the rest. To fix this getLine takes a whole phrase as it counts for whitespaces.

### 12. CPlsuPLus.com
GetLine wouldn't fully work as as it kept displaying an error message. This would be as it already holds onto whatever the previous variable is and does not clear the buffer. using this cin.ignore before getline made the function work how I intended it to 

### 11. GeeksforGeeks article
Towards the end of the process of making the library system, I thought that having the system stay black and white looks boring and generic. This geeks for geeks article gave me the code and explained the colour changing within the console. I experimented with colour schemes as the colours didn't turn out as nice as I had thought. I settled on black text and a yellow background.

# References Harvard Style


### 1. GeeksforGeeks article
GeeksforGeeks, 2026. C++ Pointers. 

Available at: https://www.geeksforgeeks.org/cpp/cpp-pointers/

(Accessed: 7 February 2026).

### 2. ChatGPT website
OpenAI, 2026. ChatGPT. 

Available at: https://chatgpt.com/

(Accessed: 21 February 2026).

### 3. YouTube video
Coding with Murat, 2021. How to Split C++ Code into Header (.h) and Source (.cpp) Files. [YouTube video] 

Available at: https://www.youtube.com/watch?v=4D30cydsbYk

(Accessed: 20 February 2026)

### 4. YouTube video

(2759), n.d. Iterators in C++ – Easy Tutorial. [YouTube video]

Available at: https://www.youtube.com/watch?v=Qk9A5izUERQ

(Accessed: 26 February 2026)

### 5. GeeksforGeeks article

GeeksforGeeks, n.d. Erase Range of Elements From List Using Iterators in C++ STL.

Available at: https://www.geeksforgeeks.org/erase-range-of-elements-from-list-using-iterators-in-cpp-stl/

(Accessed: 26 February 2026)

### 6. GeeksforGeeks article
GeeksforGeeks, 2026. How to write a Pseudo Code? GeeksforGeeks. 

Available at: https://www.geeksforgeeks.org/how-to-write-a-pseudo-code/
 
(Accessed: 3 March 2026).

### 7. GeeksforGeeks article
GeeksforGeeks, 2026. find() in C++ STL. GeeksforGeeks. 

Available at: https://www.geeksforgeeks.org/cpp/std-find-in-cpp/

(Accessed: 4 March 2026).

### 8. Stack Overflow Discussion
Stack Overflow, 2026. Search a vector of objects by object attribute. Stack Overflow. 

Available at: https://stackoverflow.com/questions/15517991/search-a-vector-of-objects-by-object-attribute

(Accessed: 5 March 2026).

### 9. Stack Overflow Discussion
Billy O’Neal, 2026. How to stop C++ console application from exiting immediately? Stack Overflow. 

Available at: https://stackoverflow.com/questions/2529617/how-to-stop-c-console-application-from-exiting-immediately
 
(Accessed: 5 March 2026).

### 10. Microsoft Copilot
Microsoft Bing Copilot, 2026. User user = library.currentUser; does this work in C++*. 

Available at: https://www.bing.com/copilotsearch?q=User*+user+%3d+library.currentUser%3b+does+this+work+in+C%2b%2b&form=CSBRAND
 
(Accessed: 6 March 2026).


### 11. GeeksforGeeks article

GeeksforGeeks, 2026. getline (string) in C++. GeeksforGeeks. 

Available at: https://www.geeksforgeeks.org/getline-string-c/
 
(Accessed: 6 March 2026).

### 12. CPlsuPLus.com
Handy Andy (2021) getline falling through. Available at: https://cplusplus.com/forum/beginner/277438/
 
(Accessed: 6 March 2026).

### 13. GeeksforGeeks article

GeeksforGeeks, 2024. how to change console color in cpp. GeeksforGeeks. 

Available at: https://www.geeksforgeeks.org/cpp/how-to-change-console-color-in-cpp/

(Accessed: 10 March 2026