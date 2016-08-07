# Weakness
 THe current strategy for defining muscle weakness is to create a definition like this:

  'has part' some 
    ('decreased strength'
     and ('inheres in' some 'extra-ocular muscle')
     and ('has modifier' some abnormal))

The problem with this is that reasoners infer that weakness is a morphological abnormality (because the definition is using the E/Q pattern with the entity being a muscle term in uberon and the quality being 'decreased strength' in PATO. Currently, GO terms to describe the function of all the various muscles are not available. 