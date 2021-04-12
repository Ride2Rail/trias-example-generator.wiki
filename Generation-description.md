This page describes the process of the TRIAS single mobility request extraction, together with ridesharing data generation and enrichment of examples with TSP DATA.

## Single mobility request extraction
As all the 559  TripResults (each representing a single trip) in the provided example [example-offers.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/example-offers.xml) were under the same mobility request, but many were at different days and different locations, we decided to group them based on two similarity conditions:
- same Start and End StopPoint(or Addresss)
- start time within +- 1 hour

This was done using the code [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py). This way we obtained 129 single mobility requests (grouped of TripResults), and from these, we have chosen 11 examples based on used transport modes and counts of TripResults. Each of these single mobility requests is stored in a an  XML file in the directory [basic_examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples/basic_examples), and coactive:UserId in each single mobility request ends with its number, e.g. for [sing_mob_exmpl_3.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/basic_examples/sing_mob_exmpl_3.xml) the UserId is: '8d6ba330-fefd-44ef-87a5-exmpl3'.
* Note, that if you do not have access to [Ride2Rail/trias-generator-xml-examples](https://github.com/Ride2Rail/trias-generator-xml-examples/) private repository containing these examples, some of these links will not work. 

## Ridesharing data
We have chosen 3 single mobility requests  {[sing_mob_exmpl_1.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/basic_examples/sing_mob_exmpl_1.xml), [sing_mob_exmpl_3.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/basic_examples/sing_mob_exmpl_3.xml), [sing_mob_exmpl_10.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/basic_examples/sing_mob_exmpl_10.xml)}, and generated ridesharing (RS) data {[rs_exmpl_1.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/RS_examples/rs_exmpl_1.xml), [rs_exmpl_3.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/RS_examples/rs_exmpl_3.xml), [rs_exmpl_10.xml](https://github.com/Ride2Rail/trias-generator-xml-examples/blob/main/xml_examples/RS_examples/rs_exmpl_10.xml)}.

The RS data was added the following way:
We took a trip from the single mobility request, and changed one or two TripLegs to a single ridesharing leg as ContinuousLeg based on the agreed form from the RS xsd scheme. We added suffix 'rs' to each UserId of ridesharing single mobility request, e.g. '8d6ba330-fefd-44ef-87a5-rs-exmpl3'. 
Each leg has its Id with the file ID appended, e.g. rs_exmpl_3.xml has a ridesharing leg with id 'RS-leg-id-3'. Also, the OfferId and TickedId for ridesharing both end with suffix 'rs1'. The 3 ridesharing enriched TRIAS XMLs are in the directory [RS_examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples/RS_examples).

## Description of generated examples
Each of the single mobility requests we have enriched with TSP data (considering transport modes) with three probability levels of occurence, which we encoded in the filename using the following codes: {v_1 = 0.25, v_2 = 0.5, v_3 = 0.75}, e.g. in file 'enriched_example_0_v_2.xml' has each TSP factor probability of occurrence = 0.5 (so the higher number the more factors each TripResult in the file should have). Also, the the code of probability is added to the coactive:UserId, e.g. '8d6ba330-fefd-44ef-87a5-exmpl3-v-2' for 0.5 probability. The factors were generated to the Ticket element ns3:Extension, if the ticket was not a dummy or pure walking ticket in the following way:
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


For more information please read "R2R description.docx"

.csv and .xml files in the folder [output_files](https://github.com/Ride2Rail/test-cases-generator/tree/master/output_files) are outputs of the example analyses
