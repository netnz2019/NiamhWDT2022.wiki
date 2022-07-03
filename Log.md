## June 10-16
### What I did
I have made a person and a book class that are used in the main file to get information on it. In the person class it has two string and an int value, first name, last name and the person ID number, with a consturcter in that order and a setter and getter methods. In the book class there are two string values, the book and author name, there is also a long which is the ISBN number of the book, with a consturcter and setter and getter methods. Using the classes constructer I hard coded values in to the main file for both person and book data so that I can make sure that the classes and methods are all working how intended.  It uses the classes and the getter methods to print out the data I have entered 

![image](https://user-images.githubusercontent.com/105176726/175132645-eb24e07a-b350-4132-9c4c-057ad07fe83a.png)
![image](https://user-images.githubusercontent.com/105176726/173980433-2aedc313-fcf2-4a3b-b55e-1909e38a9a86.png)

I came into a few problems, when printing out the hard coded data it wasnt printing out the proper values, I went over and put the get methods in the right place and it prints how I inteneded. Another problme was that the an error came up about the ISBN number that was saying to long as it is a 13 digt value whcich is too long for an int value. To fix this I have the ISBN value to a long and no errors.
## Stakeholder Meeting
Met with school librarian

## June 17-23
### What I did
I have added two hashmaps, one the key is the book ISBN num and the person ID num is the value and the other key is the person name and the value book name. This helps so that the book and person can be linked to both and be correct. 
![image](https://user-images.githubusercontent.com/105176726/175194939-a50b7638-99b8-4937-a598-445d1ccf464e.png)
![image](https://user-images.githubusercontent.com/105176726/175195773-13388ee9-b706-4297-8f9c-a3dc8c533df5.png)

## June 24-30
I made a txt file and in the main file made a read and show file, so that the data can be read from where it is stored. When shows what in it prints correctly and how entered in correct order. I have started to write a method that lets me add a person into the txt file when running the program so that the data dosent have to be entered through the txt file. Having the txt file to store the data instead of it being in the code is better as if there is a large number of either books or people it would be long and annoying to go through, having the txt file makes it easier to sort thorugh as well as using, adding, deleting any of the data.

![image](https://user-images.githubusercontent.com/105176726/176778887-15094e86-f91f-43c6-b9d4-64253bedf80b.png)
![image](https://user-images.githubusercontent.com/105176726/176779917-36f42aa8-a42f-45d5-ba94-5b261381b3aa.png)

Had some errors, the first was some capital letters were in wrong places. When trying to read file it came witht the error that the file wasnt found, to fix this I had to change the data file location 

![image](https://user-images.githubusercontent.com/105176726/176777892-f95305a1-b7d2-472f-9819-a5af35d9c21a.png)


