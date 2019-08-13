A safety case is defined as "a structured argument, supported by a body of evidence, that provides a compelling, comprehensible and valid case that a system is safe for a a given application in a given environment." Adopting a simplified version of the Goal Structuring Notation (GSN), these safety cases can be modelled as comprising two types of elements:

1. Goals, which are claims "forming part of the argument".
1. Solutions, which refer to "an evidence item or items" that establishes the truth of the associated claim.

As exemplified in [Fig. 1.1](#fig-safety-case-example), a safety case is typically organised into a tree, with the rectangles representing goals and circles representing solutions. The root is the overall goal to be satisfied, and it is typically supported by some smaller sub-goals. These sub-goals may in turn be decomposed further until they are directly supported by solutions, which form the leaves of the tree.

Thus, to summarise, any formal model of safety cases should exhibit the following properties:
1. A safety case consists of goals and solutions.
1. A goal can be supported by other goals and solutions.
1. Solutions cannot be supported by anything.
1. A safety case only has one root (which must be a goal).
1. Supported-by relations cannot form a cycle. For example, if A is supported by B, then B cannot be supported by A.

[[[https://github.com/nlsfung/ModelBasedSpecifications/wiki/images/SafetyCaseExample.png]]](https://github.com/nlsfung/ModelBasedSpecifications/wiki/images/SafetyCaseExample.png)
**<a name="fig-safety-case-example">Fig. 1.1</a>** A simplified example of a safety case.

