## Algorithm

#### Single Branch Analysis

The single branch analysis algorithm has three sections. The first is finding the common point.  

#### Multiple Branch Analysis

This is the Java based portion of tree analysis. Each member of the tree becomes a component of the overall algorithm, with knowledge of its “relatives”, a list which includes its partner, parents and children. Each member then calculates its probabilities based on the probabilities of its relatives. This process is repeated continuously, gaining more accuracy each time. Once this process is finished, the two parents of the mystery child have their probabilities calculated and then given to one child, whose values are returned. 

