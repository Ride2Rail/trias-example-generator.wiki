# TSP data enricher and Generator of TRIAS examples 

This repository is for processing [TRIAS](https://www.vdv.de/ip-kom-oev.aspx) data. As one of the goals of WP3.1 was the specification of the required travel service provider (TSP) data, it was not included in TRIAS examples provided. Therefore, we had to generate it to the TRIAS examples, based on the agreed format. Code for enriching the TRIAS examples with generated TSP data can be found in [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py).

As we analyzed the comprehensive TRIAS XML file provided to WP3.1, and found that it contained various trips, which most likely belong to different trip requests, as they often happened at different days and started and ended at different stops, but with certain reoccurrence, we decided to merge such trip into single mobility requests. More about this merging is written on [TRIAS example extraction](https://github.com/Ride2Rail/trias-example-generator/wiki/TRIAS-example-extraction) page and the code for merging is in [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py).

As the TRIAS examples contained no ridesharing data, we also generated ride-sharing trip legs based on the pre-defined xsd scheme, from the existing trips in the data. Ridesharing data is on page [Ridesharing data](https://github.com/Ride2Rail/trias-example-generator/wiki/TRIAS-example-extraction#ridesharing-data) and the generator is in file [ridesharing_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/ridesharing_generator.py).
-----------------------------

This repo serves for the [TRIAS](https://www.vdv.de/ip-kom-oev.aspx) data enrichment with travel service provider (TSP) data, as well as extraction and generation of TRIAS XML examples. Due to sensitive data protection, all the data files are stored in the private [trias-generator-xml-examples](https://github.com/Ride2Rail/trias-generator-xml-examples) repo. 
There are 3 main python code files to work with the examples:
1. Code for enriching the TRIAS examples with TSP data [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py)
2. Code for generating mobility requests from the large TRIAS examples [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py)
3. Code for generation of single mobility requests with ridesharing [ridesharing_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/ridesharing_generator.py) - Although the final ones have been manually changed.

For TSP data enriching head to the [TSP data enrichment](https://github.com/Ride2Rail/trias-example-generator/wiki/TSP-data-enrichment) page.
For the description of single mobility request extraction head to the .