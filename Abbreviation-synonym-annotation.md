Many terms used in clinical, research, and in the general public have common use abbreviations.  Though these abbreviations are exact synonyms to the main terms, abbreviations may have more than one meeting, so there is potential for repeated synonym terms.  In order to control for this, abbreviation synonyms need to be annotated in a particular way to not trigger the 'duplicate terms' warning in the QC pipeline.

The method for creating these annotations is very similar to [Layperson synonym annotations](https://github.com/obophenotype/human-phenotype-ontology/wiki/Layperson-synonym-annotation).

[[img/AbbreviationAnnotation.png]]
 
1. Click Annotations '+' in the Class Annotations window, then scroll through the left panel select 'has_exact_synonym', and in the write panel write the new abbreviation synonym (make sure you are on the 'Literal' tab. [[img/Abbreviation1.png]]

1. On the newly created synonym annotation, click the '@' symbol to designate what type of synonym was created. [[img/Abbreviation2.png]]

1. In the new window, click the '+' symbol at the top of the box. [[img/Abbreviation3.png]]

1. In the left-hand panel, scroll to 'has_synonym_type' [[img/Abbreviation4.png]]

1. In the right-hand panel, select 'Entity IRI' tab [[img/Abbreviation5.png]]

1. Then select the 'Annotation Properties' tab (on the right), scroll down to the 'synonym_type_property', select 'abbreviation' below that property. [[img/Abbreviation6.png]]

1. Click 'OK' and you are done!
