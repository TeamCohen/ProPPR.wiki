Okay, the plan Malcolm and I decided on is as follows:

We have designed most of what will be needed. Malcolm will implement these additions on his fork and then issue a pull request. I will review the request and meet with him about any needed changes. When we like how it works, I'll accept the pull and port the changes to SVN.

Details below.

-K

We will provide a template class which the programmer-user should extend for each new feature. The abstract implementation provides access to the logic program:

ComplexFeature
+setLogicProgram
+getLogicProgram
+asDict(theta:RenamingSubstitution, int renamedP, Goal featureInstance) <<abstract>>

Each complex feature will be listed with its desired functor label in a properties file:

featuresList.properties
greaterThan=edu.cmu.ml.praprolog.krivard.MyComplexFeature

This properties file will be loaded by Configuration (or ExperimentConfiguration):

--complexFeatures featuresList.properties

The names-to-classes mapping will be interpreted in a library class which will then store singleton copies of each ComplexFeature, accessible statically:

ComplexFeatureLibrary
+ESCAPE_PREFIX="escape__";
#getFeature(String functor):ComplexFeature
#init()
#init(String propsFile)

Rule.featuresAsDict() will call ComplexFeatureLibrary.getFeature() if a feature goal's functor starts with ESCAPE_PREFIX, and process that feature using the ComplexFeature implementation instead.

ComplexFeature should be threadsafe and singleton. If we need one-per-thread in the future, we can change ComplexFeatureLibrary to return a new CF instance every time getFeature() is called. CF should then be lightweight(small memory footprint, negligible construction time). We can also dump the escape string into the properties file if we want, so there's a better connection between the properties file and the syntax used to call the feature in the rules file.