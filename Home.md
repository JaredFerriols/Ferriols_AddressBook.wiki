# Description

## State of System
All of the non-test classes in the project work as the directions require. The AddressEntry, AddressBook, AddressBookApplication, and Menu classes have working methods that work together which simulate an Address Book and allow the user to manipulate that Address Book through loading through files which contain preloaded data, adding, deleting, listing, and finding entries.  The AddressEntry class works as intended by allowing the data that make up an entry to be loaded and to return their respective values in in terms of first name, last name, street, city, state, zip, phone number and email address.  The AddressBook class works as intended by allowing the multiple AddressEntry objects to be manipulated based on loading through files which contain preloaded data, adding, deleting, listing, and finding entries.  The AddressBookApplication class works as intended by allowing the classes to work together to simulate an Address Book Application program. The Menu class works as intended by displaying the selection of options to manipulate the AddressBook object.

The test classes in the project which require a comparison of output for each of the methods were successful. The AddressEntryTest, AddressBookTest, and MenuTest classes have working test cases that compare the expected output and the actual output. For the MenuTest class, working test cases were made by redirecting the console output and turning that output into a string to compare the expected output and the actual output.

## List of Classes
The project contains the following classes(excluding test classes): AddressEntry, AddressBook, Menu, and AddressBookApplication,. The purpose of the AddressEntry class is to contain the data that is needed to represent an entry in an address book in terms of first name, last name, street, city, state, zip, phone number, and email address. The AddressEntry class contains one getter and one setter for each of these data as well as two constructors. One which initializes the data to the values passed to it and one which initializes the data to the default values of the data types in terms of empty strings and a zip code of zero. The purpose of the AddressBook class is to store multiple AddressEntry objects and provide the methods necessary to add, remove, find, load, and list the entires. The purpose of Menu class is to prompt the user to enter in data to initialize an AddressEntry object and to prompt the user to enter and choose a selection of commands which operate on an AddressBook object. The class has no constructor because all class methods are static and the class is supported by the AddressEntry class. The purpose of the AddressBookApplication class is to manipulate the console in terms of reading and writing so that the user can properly interact with the classes. The data structure selected for this task was a TreeMap<String, TreeSet>. These multiple data structures were selected because they both provide efficient lookups, deletions, and insertions in O(log n). They also sort the data entered by the unique key value in terms of the last name. Since they need unique key values, this means that there can be no duplicate keys based on the same last name. However, this can be changed by overriding the compareTo method in TreeSet by allowing the key values to be sorted based on the multiple data values in AddressEntry. For example, if the last name is the same, then you just need to check if the first name is the same, or the street, and so on. Therefore, two entries with the same last name can be entered, but the other data values needed to be different. In terms of the performance in Big O notation for TreeMap<String, TreeSet>, let n be the number of entries in the total AddressBook and let m be the entries in a particular TreeMap node which contains a TreeSet. The efficiencies of the important functions of the AddressBook using this data structure are as follows: loading: O(n log n log m), addition: O(log n log m), removal: O(m log n), find: O(m log n), and listing: O(n). 

# JavaDoc URL
https://jaredferriols.github.io/Ferriols_AddressBook/index.html

# UML/Design
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/AddressBookApplicationUMLDesign.png)
# Working Screenshots
https://drive.google.com/file/d/1yyl9MOxRCYN69W6HMJ7vq0NxSrowSGzX/view?usp=sharing

## Work Instance 1: Read in entries from data file
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance11.png)
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance12.png)
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance13.png)
## Work Instance 2: An addition of an entry by the user
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance21.png)
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance22.png)
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance23.png)

## Work Intsance 3: An removal of an entry by the user
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance31.png)
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance32.png)

## Work Instance 4: Find entries using input from the user
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance41.png)
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/WorkingInstance42.png)

# Commit History
<img src="https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/Commits.png" width="3000" height="500">

# Commit History
![](https://github.com/JaredFerriols/Ferriols_AddressBook/blob/main/CodeTree.png)
# Demonstrate Project
https://youtu.be/s4LhyYu8UXA



