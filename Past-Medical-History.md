# Past Medical History

As the HPO develops resources for common disease and precision medicine, we would like to be able to capture data about past medical history. It seems there are two major ways of doing this

1 Keep a snapshop (phenopacket) of each medical encounter of a patient (ideal but clearly not always possible)
2 Develop some data structure and inference algorithms that would be able to encompass the past medical history (PMH) that is typically recorded as a part of many medical encounters.

In a very broad sense, the medical phenotype of a patient includes the PMH, which comprises any information that might have an influence on the current illness. Therefore, it would be useful to have an ontological structure to capture this information, although it will require a lot of thought on how to model many of the items mentioned below (if we want to link out to other ontologies). If it would be helpful for the UDP right now, we could start off with a simple is-a hierarchy and then begin to worry about adding semantic links when the need arises.

## Past Medical History

- Major illnesses, beginning in childhood
- Hospitalizations
- Surgeries
- Significant injuries
- Medications
- Allergies
- Immunizations
- Transfusions
- Gynecologic and obstetric (women)
- Psychiatric history


## Typical terms we would like to express as a part of the PMH
- indicate when a person was conceived using in vitro fertilization. 