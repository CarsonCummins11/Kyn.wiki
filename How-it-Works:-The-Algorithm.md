## Algorithm

#### Single Branch Analysis

The single branch analysis starts with the affected person and moves its way toward the mystery person. It calculates the probabilities of genotypes for each person as it moves through the tree until it reaches the mystery person.  

#### Multiple Branch Analysis

This is the Java based portion of tree analysis. Each member of the tree becomes a component of the overall algorithm, with knowledge of its “relatives”, a list which includes its partner, parents and children. Each member then calculates its probabilities based on the probabilities of its relatives. This process is repeated continuously, gaining more accuracy each time. Once this process is finished, the two parents of the mystery child have their probabilities calculated and then given to one child, whose values are returned. 

