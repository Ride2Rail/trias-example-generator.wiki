# TSP data enricher and Generator of TRIAS examples 

This repo serves for the [TRIAS](https://www.vdv.de/ip-kom-oev.aspx) data enrichment with travel service provider (TSP) data, as well as extraction and generation of TRIAS XML examples. Due to sensitive data protection, all the data files are stored in the private [trias-generator-xml-examples](https://github.com/Ride2Rail/trias-generator-xml-examples) repo. 
There are 3 main python code files to work with the examples:
1. Code for enriching the TRIAS examples with TSP data [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py)
2. Code for generating mobility requests from the large TRIAS examples [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py)
3. Code for generation of single mobility requests with ridesharing [ridesharing_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/ridesharing_generator.py) - Although the final ones have been manually changed.


For TSP data enriching head to the [TSP data enrichment](https://github.com/Ride2Rail/trias-example-generator/wiki/TSP-data-enrichment) page.
For the description of single mobility request extraction head to the [TRIAS example extraction](https://github.com/Ride2Rail/trias-example-generator/wiki/TRIAS-example-extraction) page.