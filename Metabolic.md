# Design patterns for metabolic abnormalities

The following design pattern is recommended for phenotypes that represent an increased or decreased concentration of some metabolite or ion in a bodily fluid. For instance, oligosacchariduria (HP_0010471) is defined as
~~~
'has part' some 
    ('increased amount'
     and ('inheres in' some 
        (oligosaccharide
         and ('part of' some urine)))
     and ('has modifier' some abnormal))
~~~
Note that the HPO previously has used a different design pattern, e.g., for hyperglycemia (HP_0003074):
~~~
 'has part' some 
    ('increased amount'
     and ('inheres in' some blood)
     and (towards some glucose)
     and ('has modifier' some abnormal)
     and ('has modifier' some pathological))
~~~
This pattern is deprecated, and the definitions will be migrated to the preferred pattern.
