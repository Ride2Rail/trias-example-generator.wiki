# Generation of TRIAS examples 

This repo serves for the extraction and generation of TRIAS XML examples. Due to sensitive data protection, all the data files are stored in the private (trias-generator-xml-examples)[https://github.com/Ride2Rail/trias-generator-xml-examples] repo. 
There are 3 main python code files to work with the examples:
1. Code for generating mobility requests from the large TRIAS examples [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py)
2. Code for generation of single mobility requests with ridesharing [ridesharing_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/ridesharing_generator.py) - Although the final ones have been manually changed.
3. Code for enriching the TRIAS examples with TSP data [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py)