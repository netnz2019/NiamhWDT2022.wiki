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
Made a method where it adds a book to the book txt file so can add new books without manually adding the data and a method basically the same for adding a person to the person txt file. First doing it by having the data hardcoded to make sure that it worked then changed it so asked what data want to add. I then did the same to the person method and added a read Long so cold get the ISBN

I tested it to make sure that it prints into the txt file using hard codded data before making it so it asks what to enter incase any issues. When ran the file it siad that it was appened but it wasnt in the txt file. I put the catch  with the IO Exception in the right place and closed the writers, and I also had to change how the data was put in as there were no commas so when it was trying to read the file it was just one long instead of being seperated.

![image](https://user-images.githubusercontent.com/105176726/179439454-5490a6c8-6dba-4965-b434-a09596743356.png)

I then made it so it asks what info to append to the person file but came with the error when read it and in the txt file and had the arraylist and the info isnt seperated so it wasnt able to read the file.I added in the commas and put ln in after the first print which then made it print on the wrong line so I put it on the last line.

![image](https://user-images.githubusercontent.com/105176726/179879026-1d21ad36-6ba2-4749-8356-894866908803.png)
![image](https://user-images.githubusercontent.com/105176726/179879291-c12e6aa5-c958-4ac2-be56-441c11054110.png)
![image](https://user-images.githubusercontent.com/105176726/180667726-d9b21451-26f3-4fce-9ad4-0ec41b28c41a.png)
![image](https://user-images.githubusercontent.com/105176726/197100607-a4772c1b-59ad-4408-800e-b3ee165abc99.png)


## July 28 - August 5
Made a lending method with the two hashmaps, changed the hashmaps to both hold a integer then a string. When going through the method asks the info then puts to hashmap then prints out, but it dosent stay the next time it goes through. I have moved the hashmaps to the public class and made it a private static. Need to make it so dosent duplicate and put a array list for book id with person

![image](https://user-images.githubusercontent.com/105176726/183512152-356a51a5-930e-498e-a3b6-21a3cf1c4227.png)
![image](https://user-images.githubusercontent.com/105176726/185240179-1dc6e7fb-4253-43cc-a61a-fc3501f51fbb.png)

## August 11- 19
Started on the GUI, have added 3 tabs so can do different actions and be more accessible. Have put lables, buttons, and text fields in the tabs, added arraylists and hashmaps into the code

![image](https://user-images.githubusercontent.com/105176726/185239957-204c2ef1-e07d-46e2-b4fd-da9ce8eba5ce.png)

Shown the stake holder the GUI

![image](https://user-images.githubusercontent.com/105176726/185237392-5a30553b-132c-4fa4-b4b9-8c89b8e04af2.png)
![image](https://user-images.githubusercontent.com/105176726/197099781-083cc189-207a-4f4c-b829-38c523a7457f.png)


## August 20-27
Put the code in for the show info for book and person that prints out what is in the txt files. Made a new class so the GUI can run. When it ran it came to an error that it couldn't find symbol.

![image](https://user-images.githubusercontent.com/105176726/188334562-38d46744-6a7a-44bd-8016-d227fca9afe3.png)
![image](https://user-images.githubusercontent.com/105176726/186784855-deaffa51-fd31-4621-9bee-02733ab30004.png)

## August 28 - September 3
Fixed the error, the spelling for the class had capitals when the GUI class dosnet have capitals. Added the text files into the GUI code so that when show info is run it prints out the stored information. Changed some buttons around, added in the addBook and addPerson methods, used text fields to get the input from the GUI. Changed the ISBN to a string, and made a try and catch for the IOException as the method outside of the action performed needs it as it is writing to the txt file

![image](https://user-images.githubusercontent.com/105176726/188334527-5f6c5efc-0097-4644-a3b6-ae6c953782c2.png)
![image](https://user-images.githubusercontent.com/105176726/197099423-6164cae2-55ef-4789-af45-48cd3dae37a8.png)


### StakeHolder
- Move the buttons to under the text fields and change the text on the button to understand what the button actually does. 
- Space out the text more so the questions and answering are eaiser to read and flow more. As well as so the text fields and the questions match up so the right data is being entered into the right text field

## September 4 - 10
When run the file an error comes up, tested and when get rid of readFileBook it works. Went to the txt files and there were gaps, got rid of and it fixed itself. Added the lending method and used the text fields to get the data and the button to run the method. Added comments to say what is happening.

![image](https://user-images.githubusercontent.com/105176726/188335248-5ce2d4bb-4068-4327-a3c9-325495d5a6f1.png)
![image](https://user-images.githubusercontent.com/105176726/189550405-ab5ce9ed-4ea7-4efd-b40b-21fa61b0177d.png)

When the lending is printed out added Person Map and Book Map before the maps are printed out so that so that understand what is printed out

![image](https://user-images.githubusercontent.com/105176726/190935844-7a3d1f2a-c5f5-49cf-a120-258e5fbe090f.png)

Made it so that the text fields have simple short text inside so that the user understands what is needed in that field. Between the text fields and the lables added more space so that what is read from the labels is easier to read and know for sure what text field to put the asnwer in. Also moved the button so it is under all the lables and text fields on the panels and have the text on the button to have what the action is, like add book.

![image](https://user-images.githubusercontent.com/105176726/190936025-1eaf6762-d0f8-40a1-be49-f5bc35570c9d.png)


### StakeHolder
- When running the lending method and the hashmaps print out add a description when printed so know which one is which. 
- The text fields do not have words in that the stakeholder understands, change them so that is simple like Enter Name for when a name is needed.

## September 12 - 17
When the lending method runs it would add the book id to the person map even if the book was with someone else and the book map would say it is with the new person but not the old in book map but still would in person map. I added a remove bookIdNum so that it removes the id number if it is in the person map but does nothing if there isnt. I have also started to put an arraylsit in the person map so that a person can have multiple books at once, but when I got it working it wasnt working how I intended. This arraylist is connected to every value in the hashmap instead of having seperate ones for each person ID numbers. Need to make it that when lending person and books it only acccepts digits that are allocated to a person.

![image](https://user-images.githubusercontent.com/105176726/190506411-93d4f17b-5b46-4a69-a668-d248c69bf67b.png)
![image](https://user-images.githubusercontent.com/105176726/190526113-f0b6e125-d070-41f7-8834-69a65cc55674.png)
![image](https://user-images.githubusercontent.com/105176726/197098686-cb9ac97f-605c-4156-ba09-ef265db33a6a.png)


### StakeHolder
- The outputs from the GUI like show book or person doesnt print onto the GUI but rather the program output. Make it so that it prints onto the GUI

## September 19 - 24
Made a method that sees if the book id number entered when lending is a valid id number. When I ran the program it kept going when the id number is valid and to fix this if the number is valid it stops the for loop with a break. Did the same with the person id numbers and made a sepreate method to make sure it worked the same. I then added the person method to the book so that it runs at once and added the lending into the new method so that if both the book and person id numbers have people associated with them.

![image](https://user-images.githubusercontent.com/105176726/191141626-f4f51e6c-146c-4f31-b3a6-7f95b6ad0991.png)

Did some testing and when added person or book, and then showed it didnt show the new entry which is meant to be 6:Jazz Smith

![image](https://user-images.githubusercontent.com/105176726/191683663-4bdfdc3a-4f56-4911-a46d-08f0cf1545e8.png)

To fix this, added a line wich takes the data entered from the user and adds it to the arraylist using the class to the add methods for both book and person  

![image](https://user-images.githubusercontent.com/105176726/191686515-97074384-b79e-4936-be3d-16cb0e203edc.png)

From feedback from stakeholder have made it so that text fields for entering data in the GUI is longer and the buttons line up. Also changed the word 'person' to 'borrower' as person can refer to differnt meanings. Also made it so that the id numbers for the person and the book are automatically entered in, this means that the user does not re add or miss a number by accident which the stakeholder suggested. Between each line when the book is printed out there is a gap, also put the id first with the prefix infront.

When I first did set text so that data will print onto the GUI it was only doing the last action as it was in a for loop. So I put the code on one line and changed it to append where it then printed on massive line so added a \n so it prints on a new line and then added in the list of details and did the same so the first name would print on new line

![image](https://user-images.githubusercontent.com/105176726/191844167-789e1c5a-6105-4631-8ed4-d7cc415f0bba.png)
![image](https://user-images.githubusercontent.com/105176726/191920994-2bd55d47-b197-44ed-9b8a-e26e006c852a.png)
![image](https://user-images.githubusercontent.com/105176726/192073390-15ac2bc0-b978-40dc-918c-11e5cafa775c.png)

### StakeHolder
* Text fields longer
* When adding a new person or book have it so you dont enter the id number rather it does it automatically
* Change person to borrower
* When the show book is printed out have it so that there is a prefix and have the ID number at the beginning
* Add spaces between each book when show the list

## October 17 - 22
Made limits when adding a person or book so that the length is more than 2 and less than 50. This means that nothing is put in by accident or too much either. When it is outside of the limit a pop up box shows up say that there are too many charcters. For the isbn the limit is 13 digits and a pop up box shows up saying this. When first tested it when the pop up box showed up it still add the person or book to the text file. So to fix this made a boolean statement that is false that changes to true when the data is inside the limits, this lets the add book or person run fully so only when are all true it appends to the text file.

![image](https://user-images.githubusercontent.com/105176726/196636500-dbc54264-de0f-46ad-b053-defd09ef98c3.png)

When a user enters the data do not want integers in the strings, so after it checks the length it makes sure that there are only letters in the string, and if there is a pop up box says can only contain letters and then it will add to the text file. When _tested_ this the pop up box showed up when there were no digits in there but the space. So I added that a space can be entered into the book and author names. I did the same for isbn number but digits only so that no letters are in there by accident. 

![image](https://user-images.githubusercontent.com/105176726/196841464-c20fdd0c-3c34-4fa5-97e3-84d438cd8a01.png)

When the user is lending and returning the books they can only enter digits, so instead of the error happening did a try and catch with the integers, and also that when a letter is entered a pop up box appears saying that only digits are allowed

From stakeholder feedback have added in when you add a person that when the data for both first and last name is valid (between 1-50 and letters only) that it makes the first letter of both an uppercase.

![image](https://user-images.githubusercontent.com/105176726/197701070-43d9ee25-32ab-4312-951e-a04662b32e73.png)
![image](https://user-images.githubusercontent.com/105176726/197096507-5a5d1589-bdd2-4601-a13e-1df78c1dfd24.png)

### StakeHolder
* When entering a person the first letter should be capital