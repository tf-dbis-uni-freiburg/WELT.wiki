The prior probabilities are essential for any EL system as well as the generation of the index of surface forms against which we cross match the mentions. This step is done using **Maven** and modified like any other Java project.

# Contents

The Java project is located under the **prior_probabilities_and_index_generation** folder. This folder contains 4 Java classes: **EntityInOutRelationCounter.java**, **PriorProbabilityCalculation.java**, **LuceneIndexCreation.java** and **Helpers.java**.

1. **Helpers.java** - contains helpful methods used by the other classes.
2. **EntityInOutRelationCounter.java** - counts the in and out going edges by iterating through all the Wikidata items and going though their relations and properties. (Output: vertex-degree-hash-map.ser)
3. **PriorProbabilityCalculation.java** - uses the number of Wikidata sitelinks as the second part of the prior probability. (Output: prior-probability-hash-map.ser)
4. **LuceneIndexCreation.java** - This step relies on the previous two steps, because while generating the index of surface forms, the prior probabilities are used to store them alongside the surface forms.

# Running

