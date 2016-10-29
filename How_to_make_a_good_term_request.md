# How to make a good term request

## Does the term you are looking for already exist?
First, please look at the current HPO and check whether the term is already there. There are several online browsers that you can use, and it is also possible to use Protege.
* [HPO Browser](http://compbio.charite.de/hpoweb/showterm?id=HP:0000118)
* [European Bioinformatics Institute OLS Browser for HPO](https://www.ebi.ac.uk/ols/ontologies/hp)
* [Ontobee Browser for HPO](http://www.ontobee.org/ontology/HP)
* [Monarch Initiative Phenotype Browser](https://monarchinitiative.org/phenotype) (Contains additional information on model organism phenotypes)
* [NCBO Browser for HPO](https://bioportal.bioontology.org/ontologies/HP/?p=classes&conceptid=root)

## Is the term you are looking for a synonym of an existing term?
If you do not immediately find the term you are looking for, please look for synonyms. One way of doing this with one of the HPO browser listed above is to go to a likely parent of the term and peruse all of the children to spot a likely synonym. For instance, if you are looking for a term entitled swollen finger and do not find it, go to the term _Abnormality of finger_ in one of the above browsers and look through all of the children.

If you find such a term, then make a term request SYNONYM Request: Please add "_My synonym_" to existing HPO term "_Term_"

## Bundled terms
If you find a description in a publication such as "Sparse eyebrows and eyelashes", note that the description is refering to two separate phenotypic features. The HPO would encode this using two different terms, _Sparse eyebrows_ and _Sparse eyelashes_. The idea is that one HPO term should refer to an "atomic" phenotypic abnormality rather than to a collection of abnormalities observed in an individual patient. Please "debundle" the description and proceed as described above.

## Anatomy of an HPO term
Once you have convinced yourself that the item you need is not already present in the HPO, please provide us with the following information
1. Preferred Label: What is the name of the term? This should be the name most commonly used by the community.
2. Synonyms. If you are aware of synonyms for you term, please include them in your term request.
3. Definition. Please try to formulate a definition of your term that will be comprehensible to non-specialists.
4. References. Please include a PubMed id if possible, so that other users of the HPO can find more information about your term.
5. Parent term. If possible, please suggest where your new termshould be place within the existing ontology. It is sufficient to write the name of the term (i.e., you do not need to tell us the HPO ID, e.g., HP:1234567)