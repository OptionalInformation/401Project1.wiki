# A: Description
## A.1)State of System:
This is an address book / personnel saving program. It can read in data from a file, add entries manually, delete entries, and search by last name. It does not have a method for saving changes to the address book - you will have to keep the program running forever.

## A.2)List of Classes: 
This project is composed of 4 classes: AddressBookApplication, AddressBook, AddressEntry, and Menu.

The AddressBookApplication class is the main run program, containing operators creating an AddressBook and Menu to facilitate functionality.

The AddressBook hosts a tree map to store all our AddressEntry objects. This is due to its pre-sorted nature, which increases our efficiency in searching, adding, and deleting entries to O(n) time. As we list in alphabetical order, this reduces the need to sort again, and we don't save anyway yet so complexity is irrelevant.

The AddressEntry class stores our address information, containing strings for first name, last name, street, city, state, phone, email, and integer zip code as independent variables, which forms O(1) time for access.

The menu class is an excessive piece with functions for printing out a menu and manual addition of new AddressEntries.


# Section B: JavaDoc URL: Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.

# Section C: UML/Design: contains the following
C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

# Section D: Working Screenshots: 
## D.1) Work Instance 1: Read in entries from data file followed by listing.
![](https://i.ibb.co/6bdxvQR/D1.png)

## D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing.

![](https://i.ibb.co/thCy7GT/D2.png)

## D.3) Work Instance 3: immediately following D.2 do a removal of a entry followed by a listing.

![](https://i.ibb.co/YBG99KF/D3.png)

## D.4) Work Instance 4: immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.

![](https://i.ibb.co/Fh81Swd/D41.png)
![](https://i.ibb.co/qjJTmJy/D42.png)

Section E: Commit Hisotry Screen shots showing the GitHub repository commits, Show Code tree

Section F: https://www.youtube.com/watch?v=GdgR2qY3JSc

