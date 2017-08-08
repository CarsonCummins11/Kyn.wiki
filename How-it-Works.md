## GUI
This was built primarily with the Java swing library. However, some components, such as menus brought up by right clicking, were generated in-house.  

#### File I/O
In order to communicate between the C++ and Java portions of the program, a simple file writer was built to pass data via a .txt file. This blossomed into a Java-based file reader to compliment the C++ based reader, which then allowed users to save and load the trees that they had built. The file reader became the .tree file type. 

#### Member ID Generation
Within the .tree file type, members are referenced by an ID, which is comprised of a generation number followed by a column number. The column number is assigned in order of creation to the members of a generation in order to identify members within their generation. Generation numbers are calculated by recursively searching the tree in order to find the member with the most generations above them. The distance between themselves and this member is the generation number. This method of generation assignment allows a for a much more fluid user experience. 

## Algorithm
For the algorithm, there are three sections. The first is finding the common point.  