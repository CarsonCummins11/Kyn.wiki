<a href="https://ibb.co/iQ6Qga"><img src="https://preview.ibb.co/nHaJ1a/Kyn_logo_1.png" alt="Kyn_logo_1" border="0"></a>

### What is Kyn?
Kyn is a program that allows a user to create a family tree and input the known characteristics of each family member, which are then used to calculate the likelihood of an offspring possessing a certain genetic disease or trait. The user is able to search for a disease or trait from an established database, and the program will output whether the trait is dominant or recessive, as well as whether is it autosomal or chromosomal. A pedigree and its results can be saved and accessed at a later time.

### What Does it Do?
The user inputs all data they wish to include in a pedigree through a GUI created with Java, and the data is written into a file. A C++ algorithm then analyzes the data and outputs a percentage to the user that represents the likelihood of the selected offspring displaying the trait or disease they chose. The algorithm tells the user whether the offspring will be affected and display symptoms, be a carrier, or be unaffected based on patterns calculated from the pedigree and information drawn from the disease database.

### History of the Project:
Kyn was created in three weeks for the 2017 Northwest Advanced Programming Workshop (NWAPW).

**Week 1:**
* Built basic GUI that allows user to to create new family members and connect them by either marriage or parent/child relationships
* Database of diseases started where a key is used instead of listing information (ex: 0 = recessive autosomal)
* User able to Search database by full disease name only, but allows small spelling mistake
* Classes were set up and input was allowed in the algorithm

**Week 2:**
* Added new graphics to GUI
* Allowed saving and loading of family trees
* Continued to work on algorithm

**Week 3:**
* 5 or 9 data set input reader on both Java and C++ side
* Insertion sort array members by age on C++ side
* Replaced side menu with menu bar across the top
* Database searching became more intelligent, capable of correcting user

