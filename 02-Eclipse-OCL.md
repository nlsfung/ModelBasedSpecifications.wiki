The Object Constraint Language (OCL) is an extension of the Meta-Object Facility (MOF), which provides a four-level architecture for building models and metamodels (see [Fig. 2.a](#fig-meta-object-facility)). In essence, MOF comprises a self-conforming class diagram (M3 layer) that can be instantiated into build metamodels (M2 layer), which in turn are instantiated into models (M1 layer) of real-world objects (M0 layer). OCL extends MOF by supporting the specification of:

1. Invariants on classes.
1. Bodies of query operators.
1. Pre- and post-conditions of other operators.
1. Initial and derived values of properties.

For this project, the features of OCL will be illustrated using the Eclipse Modeling Framework (EMF), which provides a variant of MOF for metamodelling (viz. ECore). Once a metamodel is built in ECore, Eclipse can automatically generate Java code from it, including code for a basic editor that can be used to instantiate specific models.

The remaining sections document the implemented metamodel for safety cases along with the associated OCL constraints, the source code for which can all be found in .ecore file [here](https://github.com/nlsfung/ModelBasedSpecifications/blob/master/EclipseOCL/edu.toronto.cs.se.modelepedia.basicsafetycase/model/basicsafetycase.ecore).

# Creating the Metamodel
[Fig. 2.b](#fig-safety-case-metamodel) shows the implemented metamodel in EMF, which can be created by following the instructions on the [Vogella tutorial](https://www.vogella.com/tutorials/EclipseEMF/article.html). Note that:

1. Yellow boxes represent concrete classes, while grey boxes are abstract.
1. To instantiate a model element (e.g. a goal) using the generated editor, they must be connected directly or indirectly to the model root (e.g. safety case) via containment relations.
1. Noun phrases in a class represent attributes, while verb phrases are operations.
1. The **supportedBy** and **supports** references are set to be opposites of each other. This means that given a **supportedBy** reference, Eclipse will automatically complete the corresponding **supports** reference and vice versa.
1. The **/** before the **count** attributes indicate that their values are set to be derived and not determined by the user.

 
