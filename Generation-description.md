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


For more information please read "R2R description.docx"

.csv and .xml files in the folder [output_files](https://github.com/Ride2Rail/test-cases-generator/tree/master/output_files) are outputs of the example analyses
