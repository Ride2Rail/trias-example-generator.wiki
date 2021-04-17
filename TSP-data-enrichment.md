A provided TRIAS single mobility request is enriched with TSP data in the following way. The TSP data enrichment consists in generating factors and values with a certain probability to the ticket of non-walking legs.

## Description of examples enrichment with TSP data

As mentioned before, the TSP data is artificially generated the following way:
1. Each transport mode except walking has a set of factors (they differ mostly between ridesharing and public transports).
2. Each factor has one of the following value domain: {real, integer, binary, date}.
3. Each factor has a probability of occurrence in the given ticket. This probability is equal for all factors in the example.

The factors with values were added to the corresponding Ticket under Extension element as a new coactive:OfferItemContext element. The element consists of: 
1. coactive:Code element, which text consists of factor name and LegId (as the ticket can consist of several legs) which are separated by ":"
2. coactive:Value with the factor value stored as a text

An example of factor with its value added to Extension is below:
```xml
<coactive:OfferItemContext>
  <coactive:Code>likelihood_of_delays:ID7d11b2be-3e31-4ea4-8461-c09a41bf2a65</coactive:Code>
  <coactive:Value>0.66</coactive:Value>
</coactive:OfferItemContext>
```
Each of the single mobility requests was enriched with TSP data (considering transport modes) with three probability levels of occurrence, which we encoded in the filename using the following codes and probabilities: {v_1 = 0.25, v_2 = 0.5, v_3 = 0.75}, e.g. in file 'enriched_example_0_v_2.xml' has each TSP factor probability of occurrence = 0.5. Therefore, the higher the probability the more factors each TripResult in the file should have.

The code used to enrich TRIAS data with TSP data is stored in [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py).

The structure of the code is as follows:

The factors with corresponding transport modes are stored in the _factors\_modes\_dict_ dictionary, and an inverted dictionary is _modes\_factors\_dict_, where are transport modes as key and list of factors as a value stored. 
Value domain for each factor is stored in _factor\_values\_dict_.
The next important dictionary is _factor\_probabilities\_dict_, storing probability of occurrence for each factor, currently equal for all factors.



Hence, for each of 11 single mobility requests, we created a directory and created 3 versions (3 probability levels) by enriching the request with TSP data. These directories can be found in [extended examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples/basic_examples_TSP).

### TSP enriched ridesharing data
XMLs containing ridesharing data were enriched the same way as the previous single mobility requests and placed into directory [rs_tsp_examples](https://github.com/Ride2Rail/test-cases-generator/tree/master/ridesharing_generator/rs_tsp_examples).
