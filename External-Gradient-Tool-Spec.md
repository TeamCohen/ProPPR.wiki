This is the spec for a tool which will allow us to "farm out" updates to certain features using a method other than ProPPR's stochastic gradient descent. The basic sketch was designed by William Cohen, William Y. Wang, and Katie Mazaitis on 8 April, 2015.

All code mentions below refer to branch [externalGradientTool](https://github.com/TeamCohen/ProPPR/tree/externalGradientTool).

# Data Types

Graph: `edu.cmu.ml.proppr.graph.ArrayLearningGraph`

    // looping through all edges with a particular label:
    ArrayLearningGraph g = ...;
    for (int i=0; i<g.label_feature_id.length; i++) {
        // test feature string against some condition
        if (meetsCondition( g.featureLibrary.getSymbol(g.label_feature_id[i]) )) {
            // update feature edge weight in graph
            g.label_feature_weight[i] = ...;
        }
    }


