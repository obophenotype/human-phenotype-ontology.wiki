# Design Patterns for Lab Values

We are still working out the optimal design patterns to computationally define lab values. In essence, there are two main ways of referring to the items that are being measured by lab tests.

 1. Activity (e.g., GO:0070186 ! growth hormone activity)
 2. A molecular entity (e.g., growth hormone). Here, the PRO andthe ChEBI ontologies offer many terms

There are a number of abnormalities that are measured by lab tests that are represented in the HPO, including

 - increased/decreased level of X
 - increased/decreased secretion of X
 - increased/decreased response of X level to stimulus
 - abnormal modification of X (e.g., addition of a sugar group to a protein, e.g., HbA1c)
 - presence of a molecule that is not normally present in the body

This page should be used to develop guidelines for the computational definitions of these molecules.

# Hormones
We have used _hormone_ in a logical def. But hormone is a biological role in ChEBI.

It is possible possible to model something like: 'molecular entity' and ('has role' some 'hormone')

(Note: this issue is still unresolved).