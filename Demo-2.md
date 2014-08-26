## Demo 2: Learning and Inference with the WebKB data

Before you do this walkthough, you should have ProPPR installed and on your Java classpath.  You'll also want to set up a shell variable that points to the root of the ProPPR installation, so you can call scripts easily: for instance, you might use something like:

    % export PROPPR_HOME=~/code/Praprolog

### Inference, Queries, Answers and Provers ###

_Inference_ with ProPPR is our name for using ProPPR to answer _queries_.  To answer queries, you need to supply a _database_, and you will also usually supply a set of _rules_.  To do inference, ProPPR uses something called a _prover_.  There are several implemented provers, with different pros and cons.  We're going to working with a smallish database which was produced from the classic [WebKB dataset](http://www.cs.cmu.edu/~webkb/).  Step one is to download [a copy of that database in the ProPPR format](http://www.cs.cmu.edu/~wcohen/proppr/webkb-full.graph), maybe with

    % wget http://www.cs.cmu.edu/~wcohen/proppr/webkb-full.graph

This is one format for a ProPPR database, called a _graph file_.  A graph file contains triples, somewhat like RDF triples, consisting of a _relation name_, a _source node_, and a _destination node_.  As an example, if you type

    % grep -w r98 webkb-full.graph

you will see all the triples concerning the node r98, which look like this:

    hasTerm r98     algorithm
    hasTerm r98     approach
    hasTerm r98     cern
    hasTerm r98     check
    hasTerm r98     comput
    ...
    inDoc   algorithm       r98
    inDoc   approach        r98
    inDoc   cern    r98
    ...
    linkFrom        r98     r237
    linkTo  r237    r98

Not to be too mysterious about this, r98 represents a web page, the hasTerm triples are stemmed versions of words extracted from that page, and the linkFrom triples is a hyperlink from r98 to another page, r237.  For every triple, there is an inverse of it (with the relation inDoc or linkTo, and the source and destination nodes swapped).  The purpose of storing both of these is that graph databases are indexed specially: ProPPR will be able to go quickly from a node (like r98) to nodes that it is directly connected (like r237, or the node for the word _algorithm_). 

To submit some queries against this database, edit the file _tutorial1.queries_ to contain

    linkFrom(r98,Parent)                                                            |
    linkTo(r98,Child)                                                               |
    hasTerm(r98,Stem)                                                               |
    inDoc(databas,DocId)  

these      