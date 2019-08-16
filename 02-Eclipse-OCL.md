The Object Constraint Language (OCL) is an extension of the Meta-Object Facility (MOF), which provides a four-level architecture for building models and metamodels (see [Fig. 2.a](#fig-meta-object-facility)). In essence, MOF comprises a self-conforming class diagram (M3 layer) that can be instantiated into build metamodels (M2 layer), which in turn are instantiated into models (M1 layer) of real-world objects (M0 layer). OCL extends MOF by supporting the specification of:

1. Invariants on classes.
1. Bodies of query operators.
1. Pre- and post-conditions of other operators.
1. Initial and derived values of properties.

For this project, the features of OCL will be illustrated using the Eclipse Modeling Framework (EMF), which provides a variant of MOF for metamodelling (viz. ECore). Once a metamodel is built in ECore, Eclipse can automatically generate Java code from it, including code for a basic editor that can be used to instantiate specific models.

The remaining sections document the implemented metamodel for safety cases along with the associated OCL constraints, the source code for which can all be found in .ecore file [here](https://github.com/nlsfung/ModelBasedSpecifications/blob/master/EclipseOCL/edu.toronto.cs.se.modelepedia.basicsafetycase/model/basicsafetycase.ecore).

# The Safety Case Metamodel
[Fig. 2.b](#fig-safety-case-metamodel) shows the implemented metamodel in EMF, which can be created by following the instructions on the [Vogella tutorial](https://www.vogella.com/tutorials/EclipseEMF/article.html). Note that:

1. Yellow boxes represent concrete classes, while grey boxes are abstract.
1. To instantiate a model element (e.g. a goal) using the generated editor, they must be connected directly or indirectly to the model root (e.g. safety case) via containment relations.
1. Noun phrases in a class represent attributes, while verb phrases are operations.
1. The **supportedBy** and **supports** references are set to be opposites of each other. This means that given a **supportedBy** reference, Eclipse will automatically complete the corresponding **supports** reference and vice versa.
1. The **/** before the **count** attributes indicate that their values are set to be derived and not determined by the user.

# Tools for Eclipse OCL
The following subsections described three different ways in which OCL constraints can be incorporated into a model or metamodel.

## OCLinEcore
OCLinEcore allows the user to embed OCL constraints directly into the .ecore metamodel in the form of annotations. To invoke the OCLinEcore editor, right click the .ecore file and select Open With > OCLinEcoreEditor (see [Fig. 2.c](#fig-oclinecore-editor)). You may be prompted to add the OCL nature to the project, but it can be ignored. 

[Fig. 2.d](#fig-oclinecore-example) shows an example OCL constraint on the SafetyCase class. Once a model is created (see the [Vogella tutorial](https://www.vogella.com/tutorials/EclipseEMF/article.html#create-your-model) for instructions), the constraint can be checked by right-clicking the model root and selecting Validate or OCL > Validate (see [Fig. 2.e](#fig-executing-oclinecore). Right-clicking the root ensures that all OCL constraints are checked.

## Complete OCL
Complete OCL provides a language for specifying OCL constraints in a separate .ocl file from the .ecore metamodel that it complements. To create this file, right click a folder in the project (typically model) and select New > Other... and search for Complete OCL File. Give the .ocl file an appropriate name and click Finish (see [Fig. 2.f](#fig-complete-ocl-file)). As with using OCLinEcore, you may ignore any prompt for adding the OCL nature to the project.

[Fig. 2.g](#fig-complete-ocl-example) shows an example OCL constraint that is equivalent to the one shown in [Fig. 2.d](#fig-oclinecore-example). Since the OCL constraints reside in a file separate from the metamodel, they must be loaded into the model before execution. To do so, right-click the model, select OCL > Load Document, search for the .ocl file and click OK (see [Fig. 2.h](#fig-loading-complete-ocl)). The OCL constraints can then be executed by right-clicking the root and selecting Validate.

## OCL Console
Eclipse provides a console for evaluating OCL expressions interactively, which can be opened by right-clicking on the model and selecting OCL > Show OCL Console (see [Fig. 2.i](#fig-ocl-console)). To evaluate a constraint, select the model element on which it applies and enter it into the console. [Fig. 2.j](#fig-ocl-console-example) shows an example equivalent to the ones shown in [Fig. 2.d](#fig-oclinecore-example) and [Fig. 2.g](#fig-complete-ocl-example).
