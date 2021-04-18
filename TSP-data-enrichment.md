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

### Code structure and running

The structure of the code is as follows:

The factors with corresponding transport modes are stored in the _factors\_modes\_dict_ dictionary, and an inverted dictionary is _modes\_factors\_dict_, where are transport modes as key and list of factors as a value stored. 
Value domain for each factor is stored in _factor\_values\_dict_.
The next important dictionary is _factor\_probabilities\_dict_, storing probability of occurrence for each factor, currently equal for all factors.

The two most important functions are:
* _\enrich\_trip\_result_ - it generates all the required TSP data to a TripResult
* _generate\_examples_ - iterates the _\enrich\_trip\_result_ function, reads and writes the XML files.

The code to run is then behind all the functions on the bottom, where the two dictionaries _all\_examples_ and _rs\_examples_ serve as a configuration for basic examples and RS examples respectively. Then there is _factor\_probability\_values_ list, which stores the required probabilities of occurence.
Next, is the seed is set and examples are generated.

### Help functions
* _err\_print_ - gives error output, currently just outputs text to sys.stderr
* _create\_SubElement_ - adds to an element provided as _\_parent_ a subelement with a given tag, text and attributes.
* _add\_TSP\_info_ - adds provided TSP info to a specified element, as OfferitemContext element with two child Code and Value, where to the Code element is _code parameter added as text with a _legid appended to _code if provided. The _value is added as text to the Value element.
* _change\_append\_user\_id_ - appends the text_append parameter to User or Traveller element's text.


#
***
# ! old text below

Hence, for each of 11 single mobility requests, we created a directory and created 3 versions (3 probability levels) by enriching the request with TSP data. These directories can be found in [extended examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples/basic_examples_TSP).

### TSP enriched ridesharing data
XMLs containing ridesharing data were enriched the same way as the previous single mobility requests and placed into directory [rs_tsp_examples](https://github.com/Ride2Rail/test-cases-generator/tree/master/ridesharing_generator/rs_tsp_examples).
