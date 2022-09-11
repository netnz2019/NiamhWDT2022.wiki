## June 10-16
### What I did
I have made a person and a book class that are used in the main file to get information on it. In the person class it has two string and an int value, first name, last name and the person ID number, with a consturcter in that order and a setter and getter methods. In the book class there are two string values, the book and author name, there is also a long which is the ISBN number of the book, with a consturcter and setter and getter methods. Using the classes constructer I hard coded values in to the main file for both person and book data so that I can make sure that the classes and methods are all working how intended.  It uses the classes and the getter methods to print out the data I have entered 

![image](https://user-images.githubusercontent.com/105176726/175132645-eb24e07a-b350-4132-9c4c-057ad07fe83a.png)
![image](https://user-images.githubusercontent.com/105176726/173980433-2aedc313-fcf2-4a3b-b55e-1909e38a9a86.png)

I came into a few problems, when printing out the hard coded data it wasnt printing out the proper values, I went over and put the get methods in the right place and it prints how I inteneded. Another problme was that the an error came up about the ISBN number that was saying to long as it is a 13 digt value whcich is too long for an int value. To fix this I have the ISBN value to a long and no errors.
## Stakeholder Meeting
Met with school librarian
- Be able to add and remove books and people from a file
- Have the people and books with id 
- Basic desgin and colours (Such as greys, white, black)

## June 17-23
### What I did
I have added two hashmaps, one the key is the book ISBN num and the person ID num is the value and the other key is the person name and the value book name. This helps so that the book and person can be linked to both and be correct. 
![image](https://user-images.githubusercontent.com/105176726/175194939-a50b7638-99b8-4937-a598-445d1ccf464e.png)
![image](https://user-images.githubusercontent.com/105176726/175195773-13388ee9-b706-4297-8f9c-a3dc8c533df5.png)

## June 24-30
I made a txt file and in the main file made a read and show file, so that the data can be read from where it is stored. When shows what in it prints correctly and how entered in correct order. I have started to write a method that lets me add a person into the txt file when running the program so that the data dosent have to be entered through the txt file. Having the txt file to store the data instead of it being in the code is better as if there is a large number of either books or people it would be long and annoying to go through, having the txt file makes it easier to sort thorugh as well as using, adding, deleting any of the data.

![image](https://user-images.githubusercontent.com/105176726/176778887-15094e86-f91f-43c6-b9d4-64253bedf80b.png)
![image](https://user-images.githubusercontent.com/105176726/176779917-36f42aa8-a42f-45d5-ba94-5b261381b3aa.png)

Had some errors, the first was some capital letters were in wrong places. When trying to read file it came with the error that the file wasnt found, to fix this I had to change the data file location 

![image](https://user-images.githubusercontent.com/105176726/176777892-f95305a1-b7d2-472f-9819-a5af35d9c21a.png)
## July 15-22
Made a method where it adds a book to the book txt file so can add new books without manually adding the data and a method basically the same for adding a person to the person txt file. First doing it by having the data hardcoded to make sure that it workedm then changed it so asked what data want to add. I then did the same to the person method and added a read Long so cold get the ISBN

I tested it to make sure that it prints into the txt file using hard codded data before making it so it asks what to enter incase any issues. When ran the file it siad that it was appened but it wasnt in the txt file. I put the catch  with the IO Exception in the right place and closed the writers, and I also had to change how the data was put in as there were no commas so when it was trying to read the file it was just one long instead of being seperated.
![image](https://user-images.githubusercontent.com/105176726/179439454-5490a6c8-6dba-4965-b434-a09596743356.png)
I then made it so it asks what info to append to the person file but came with the error when read it and in the txt file and had the arraylist and the info isnt seperated so it wasnt able to read the file.I added in the commas and put ln in after the first print which then made it print on the wrong line so I put it on the last line.
![image](https://user-images.githubusercontent.com/105176726/179879026-1d21ad36-6ba2-4749-8356-894866908803.png)
![image](https://user-images.githubusercontent.com/105176726/179879291-c12e6aa5-c958-4ac2-be56-441c11054110.png)
![image](https://user-images.githubusercontent.com/105176726/180667726-d9b21451-26f3-4fce-9ad4-0ec41b28c41a.png)

## July 28 - August 5
Made a lending method with the two hashmaps, changed the hashmaps to both hold a integer then a string. When going through the method asks the info then puts to hashmap then prints out, but it dosent stay the next time it goes through. I have moved the hashmaps to the public class and made it a private static. Need to make it so dosent duplicate and put a array list for book id with person
![image](https://user-images.githubusercontent.com/105176726/183512152-356a51a5-930e-498e-a3b6-21a3cf1c4227.png)
![image](https://user-images.githubusercontent.com/105176726/185240179-1dc6e7fb-4253-43cc-a61a-fc3501f51fbb.png)

## August 11- 19
Started on the GUI, have added 3 tabs so can do different actions and be more accessible. Have put lables, buttons, and text fields in the tabs, added arraylists and hashmaps into the code
![image](https://user-images.githubusercontent.com/105176726/185239957-204c2ef1-e07d-46e2-b4fd-da9ce8eba5ce.png)
Shown the stake holder the GU

![image](https://user-images.githubusercontent.com/105176726/185237392-5a30553b-132c-4fa4-b4b9-8c89b8e04af2.png)
## August 20-27
Put the code in for the show info for book and person that prints out what is in the txt files. Made a new class so the GUI can run. When it ran it came to an error that it couldn't find symbol.

![image](https://user-images.githubusercontent.com/105176726/188334562-38d46744-6a7a-44bd-8016-d227fca9afe3.png)
![image](https://user-images.githubusercontent.com/105176726/186784855-deaffa51-fd31-4621-9bee-02733ab30004.png)
## August 28 - September 3
Fixed the error, the spelling for the class had capitals when the GUI class dosnet have capitals. Added the text files into the GUI code so that when show info is run it prints out the stored information. Changed some buttons around, added in the addBook and addPerson methods, used text fields to get the input from the GUI. Changed the ISBN to a string, and made a try and catch for the IOException as the method outside of the action performed needs it as it is writing to the txt file

![image](https://user-images.githubusercontent.com/105176726/188334527-5f6c5efc-0097-4644-a3b6-ae6c953782c2.png)

### StakeHolder
Move the buttons to under the text fields and change the text on the button to understand what the button actually does. Space out the text more so the questions and answering are eaiser to read and flow more. 
## September 4 - 10
When run the file an error comes up, tested and when get rid of readFileBook it works. Went to the txt files and there were gaps, got rid of and it fixed itself. Added the lending method and used the text fields to get the data and the button to run the method. Added comments to say what is happening
![image](https://user-images.githubusercontent.com/105176726/188335248-5ce2d4bb-4068-4327-a3c9-325495d5a6f1.png)
### StakeHolder
