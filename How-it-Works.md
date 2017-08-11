## Algorithm

#### Single Branch Analysis

The single branch analysis starts with the affected person and moves its way toward the mystery person. It calculates the probabilities of genotypes for each person as it moves through the tree until it reaches the mystery person.  

#### Multiple Branch Analysis

This is the Java based portion of tree analysis. Each member of the tree becomes a component of the overall algorithm, with knowledge of its “relatives”, a list which includes its partner, parents and children. Each member then calculates its probabilities based on the probabilities of its relatives. This process is repeated continuously, gaining more accuracy each time. Once this process is finished, the two parents of the mystery child have their probabilities calculated and then given to one child, whose values are returned. 

## GUI
The GUI was built primarily with the Java swing library. However, some components, such as the selection menus brought up by right clicking, were generated in-house.  

#### File I/O
In order to communicate between the C++ and Java portions of the program, a simple file writer was built to pass data via a .txt file. This blossomed into a Java-based file reader to compliment the C++ based reader, which then allowed users to save and load the trees that they had built. The file reader became the .tree file type. 

#### Member ID Generation
Within the .tree file type, members are referenced by an ID, which is comprised of a generation number followed by a column number. The column number is assigned in order of creation to the members of a generation in order to identify members within their generation. Generation numbers are calculated by recursively searching the tree in order to find the member with the most generations above them. The distance between themselves and this member is the generation number. This method of generation assignment allows a for a much more fluid user experience. 