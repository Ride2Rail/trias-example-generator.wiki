A provided TRIAS single mobility request is enriched with TSP data in the following way. The TSP data enrichment consists in generating factors and values with a certain probability to the ticket of non-walking legs.

## Description of examples enrichment with TSP data
Each of the single mobility requests was enriched with TSP data (considering transport modes) with three probability levels of occurrence, which we encoded in the filename using the following codes: {v_1 = 0.25, v_2 = 0.5, v_3 = 0.75}, e.g. in file 'enriched_example_0_v_2.xml' has each TSP factor probability of occurrence = 0.5 (so the higher number the more factors each TripResult in the file should have). Also, the the code of probability is added to the coactive:UserId, e.g. '8d6ba330-fefd-44ef-87a5-exmpl3-v-2' for 0.5 probability. The factors were generated to the Ticket element ns3:Extension, if the ticket was not a dummy or pure walking ticket in the following way:
 - As first was element coactive:OfferItemContext added
 - its first child is coactive:Code, which consists of the factor name and corresponding leg id separated by a ':', e.g. 'likelihood_of_delays:ID781192645', where 'likelihood_of_delays' is the factor and 'ID781192645' is the leg ID
 - its second child is coactive:Value, which is the value of the attribute, e.g. 0.2
Then the previous example of added factor 'likelihood_of_delays' with value '0.2' looks like: 
```xml
<coactive:OfferItemContext>
  <coactive:Code>likelihood_of_delays:ID781192645</coactive:Code>
  <coactive:Value>0.2</coactive:Value> 
</coactive:OfferItemContext>
```
Hence, for each of 11 single mobility requests, we created a directory and created 3 versions (3 probability levels) by enriching the request with TSP data. These directories can be found in [extended examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples/basic_examples_TSP). Code used for TSP enriching is [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py).


### TSP enriched ridesharing data
XMLs containing ridesharing data were enriched the same way as the previous single mobility requests and placed into directory [rs_tsp_examples](https://github.com/Ride2Rail/test-cases-generator/tree/master/ridesharing_generator/rs_tsp_examples).
