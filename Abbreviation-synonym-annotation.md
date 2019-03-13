Many terms used in clinical, research, and in the general public have common use abbreviations.  Though these abbreviations are exact synonyms to the main terms, abbreviations may have more than one meeting, so there is potential for repeated synonym terms.  In order to control for this, abbreviation synonyms need to be annotated in a particular way to not trigger the 'duplicate terms' warning in the QC pipeline.

The method for creating these annotations is very similar to [Layperson synonym annotations](https://github.com/obophenotype/human-phenotype-ontology/wiki/Layperson-synonym-annotation).

[[img/AbbreviationAnnotation.png]]

Above is a graphic for how to annotate the abbreviation synonym.  First, we add a new Annotation for has_exact_synonym. In order to mark the synonym as an abbreviation, we add hasSynonymType annotation.  The value must be the annotation property 'abbreviation' through the "Annotation Properties" window. The following graphic shows how to select this properly. 