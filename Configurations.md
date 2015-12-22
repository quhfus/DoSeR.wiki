###Default Parameters for DoSeR

1. PageRank
  * Iterations=50
  * Graph reduction=25%
  * Jump Probability alpha=0.1

2. RandomWalk Corpus Creation RDF-KB
  * Jump Probability alpha=0.1
  * Number of Walks=50000000

3. Word2Vec
  * Architecture=Skip-Gram
  * Vector-dimensions=400 (as suggested by Mikolov et al.)
  * Window-Size=8
  * Min-Occurrences=1
  * No sampling

###Some Links to Gerbil Result Sheets
  1. CoreKB: DBpedia (without categories) - Baseline [Gerbil Sheet](http://139.18.2.164:1235/gerbil/experiment?id=201512110005)
  2. CoreKB: DBpedia (With categories), Optional KB: Wikipedia - [Gerbil Sheet](http://gerbil.aksw.org/gerbil/experiment?id=201507040000) (MSNBC-OLD)
     
###Links to other entity disambiguation systems:
1. [Wikifier](https://cogcomp.cs.illinois.edu/page/software_view/Wikifier)
2. [AIDA](https://www.mpi-inf.mpg.de/departments/databases-and-information-systems/research/yago-naga/aida/downloads/)
3. [AGDISTIS](http://aksw.org/Projects/AGDISTIS.html)

