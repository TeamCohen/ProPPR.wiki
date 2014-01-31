### Adding Arbitrary Variable Features to a Rule
Strategy is to force *lazy-evaluation* of features.

This fails:

per_cities_of_residence(X,Y) :- entityInDocSent(X,A),hasEntityInDocSent(A,Y) #f(Y) .

because when the rule component (Java object created for "per_cities_of_residence(X,Y)") is activated, which spawns new goals "entityInDocSent(X,A)" and "hasEntityInDocSent(A,Y)", the feature f(Y) will be instantiated. However, since Y will still be a variable, it will be impossible to create a concrete feature. This causes the ProPPR to crash.

However, this works:

per_cities_of_residence(X,Y) :- entityInDocSent(X,A),hasEntityInDocSent(A,Y),constraints(A,X,Y) .
constraints(A,X,Y) :- #f(Y) .

because there are no features on "per_cities_of_residence(X,Y)", no features are created when it is expanded. The goal "constraints(A,X,Y)"  will be expanded last (because it's at the end of the goal list). When it is expanded, there will *already* be a constant value substituted in for Y, since there must have been a constant for Y to satisfy "hasEntityInDocSent(A,Y)", which is required before "constraints(A,X,Y)" could be attempted.

Moreover, since "constraints(A,X,Y)" has no premeses, it is always true. In this way, this pattern serves as a general method for generic feature-producing, which allows one to add arbitrary variable features to a rule.

### Using Arbitrary Goal Predicates as Features
The key is to get ProPPR to use interchangeable parts of rules as features and then learn which changeable parts are most effective.

Suppose we want to use NER tags in our answer. Our first pass might have that we want a hard constraint that all of our answers Y must have a LOCATION NER tag:

per_cities_of_residence(X,Y) :- entityInDocSent(X,A),hasEntityInDocSent(A,Y),hasNER(A,Y,n_LOCATION)

What if we want to learn whether or not this LOCATION tag is useful for answering "per_cities_of_residence"? hasNER is a predicate that is looked-up in a *.facts file (i.e. a database lookup). Thus, it must be satisfied with a predicate. We cannot dynamically create a feature to satisfy hasNER. However, we can use some indirection & branching to achieve the same effect. Consider this following rewrite:

per_cities_of_residence(X,Y) :- entityInDocSent(X,A),hasEntityInDocSent(A,Y),constraint(A,Y) .
constraint(A,Y) :- hasNER(A,Y,n_LOCATION) .
constraint(A,Y) :- .

The goal "constraint(A,Y)" can be satisfied in more than one way. ProPPR may use "hasNER(A,Y,n_LOCATION)" or it may use the writing where constraint needs no premises. Since ProPPR will create a distinct and unique feature for each rule invocation, there will be one feature for the "hasNER" writing and one feature for the premise-less writing. During training, ProPPR will learn which writing of the constraint rule was more effective in answering queries. We can expand on this idea to have arbitrarily complex feature-rule weighting:

per_cities_of_residence(X,Y) :- entityInDocSent(X,A),hasEntityInDocSent(A,Y),constraintNER(A,Y),constraintPOS(A,Y),constraintWords(X,A,Y),features(X,A,Y) .
constraintNER(A,Y) :- hasNER(A,Y,n_LOCATION)  .
constraintNER(A,Y) :- .
constraintPOS(A,Y) :- hasPOS(A,Y,p_NN) .
constraintPOS(A,Y) :- hasPOS(A,Y,p_NNS) .
constraintPOS(A,Y) :- hasPOS(A,Y,p_NNP) .
constraintPOS(A,Y) :- hasPOS(A,Y,p_NNPS) .
constraintPOS(A,Y) :- .
constraintWords(X,A,Y) :- words_text_classified-person(A,X) .
constraintWords(X,A,Y) :- words_text_classified-city(A,Y) .
constraintWords(X,A,Y) :- words_text_classified-per_cities_of_residence(X,A,Y) .
constraintWords(X,A,Y) :- .
features(X,A,Y) :- #f(X),f(A),f(Y) .

Where hasNER and hasPOS are database lookups and words_text_classified-* are lookups to pre-computed values by trained category and relation text classifiers.

This can get complex fast. Each time a rule predicate can branch will impact the running time. The provers have a maximum depth parameter. Each time a predicate is "consumed" during proving, the current depth is increased by 1. If the branching factor of the i-th goal-predicate, g_i, is #branch(g_i), then the total depth of a rule r is:

branch(r) = \prod_{i=1}^{N}{branch(g_i)}

And each rule is decomposed recursively if it has more cases. If it doesn't, i.e. has a fixed # of cases at some point, then the # of cases is the branching factor for the specific instance of the goal-predicate.

For example, take the last (complex) definition of "per_cities_of_residence":

branch(per_cities_of_residence) = 1 * 1 * 2 * 5 * 4 * 1 = 40