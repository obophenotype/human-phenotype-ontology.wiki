Layperson synonyms are meant to be in plain language that can be understood by  the general public. We add these synonyms in the same way as we add all synonyms, except that we mark them as being layperson and use use has_exact_synonym. The following graphic shows what this should look like in Protege

[[img/laypersonSynonym.png]]

In order to mark the synonym as being layperson, we add an **hasSynonymType** annotation. The value must be the annotation property 'layperson term' (i.e. do not write the text "layperson term",but choose the annotation property from the tab "Annotation Properties"). The following graphic shows how to select this properly. Once you have opened the _Create annotation_ window, select **hasSynonymType**, open the _entity IRI_ tab and the _Annotation properties_ subtab. Select 'layperson term', which is a descendent of _SynonymTypeProperty_.

[[img/laypersonSynonymPanel.png]]

Finally, don't forget to put your name or [ORCID](http://orcid.org) as annotation database_cross_reference.