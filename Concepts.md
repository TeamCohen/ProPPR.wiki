
(page in progress)

* [Glossary]()


# Glossary

* **Logic Program** -
    1. A set of if-then statements defining the conditions under which certain relations between variables are true. ProPPR adds the ability to label each statement with one or more features, which can be used in machine learning.
    1. The set of files required to execute (i), including (i) itself plus any facts the program needs to look up.
* **Query**
* **Rule**
* **Goal**
* **Feature**
* **Parameter** - A feature in the context of the parameter vector, the learned set of weights that optimizes performance of the logic program.
* **Hyperparameter** - A tunable setting of the ProPPR machinery.
* **Example**
* **Label**
* **Logic Program State**
* **Proof Graph** - a directed graph rooted at the query whose nodes are logic program states and whose edges are labeled with the features assigned to the rule used to transition from the source node to the destination node. Successful terminal paths represent solutions to the query.
* **Personalized PageRank** - The algorithm used to rank query solutions based on the proof graph.
* **Power Iteration** - The implementation of PageRank used in *PprProver* and most *SRW* classes. Very accurate but can be slow depending on the graph size.
* **PageRank-Nibble** - The implementation of PageRank used in *DprProver* and *DprSRW*. Accurate to *epsilon* (hyperparameter) and is much faster for large graphs.




![Logic programs, queries, labeled examples, logic program states, and the proof graph](http://www.cs.cmu.edu/~krivard/files/proppr-github/forResearchers.png)