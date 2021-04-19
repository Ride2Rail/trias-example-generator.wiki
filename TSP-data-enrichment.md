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

## Code structure and running

The code used to enrich TRIAS data with TSP data is stored in [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py). To run the code just copy the whole directory [XML examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples) _trias-generator-xml-examples_ repository into root of this repository, i.e. the whole xml_examples directory with its content. Then just run the [TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py) as a script and all the files should be generated. 
Below, we describe the structure and a more detailed look at the running of the code.

The factors with corresponding transport modes are stored in the _factors\_modes\_dict_ dictionary, and an inverted dictionary is _modes\_factors\_dict_, where are transport modes as key and list of factors as a value stored. 
Value domain for each factor is stored in _factor\_values\_dict_.
The next important dictionary is _factor\_probabilities\_dict_, storing probability of occurrence for each factor, currently equal for all factors.

The two most important functions are:
* _enrich\_trip\_result_ - it generates all the required TSP data to a TripResult
    * it iterates over all the legs of the TripResult, if the trip leg transport mode is 'walk' or 'unknown' it skips the leg
    * for the legs that were not skipped are factors randomly selected (with the provided probability), and a value for each factor is generated.
    * after factor generation, are the factors added to the Tickets Extension
* _generate\_examples_ - iterates the _enrich\_trip\_result_ function, reads and writes the XML files.
    * for each of the provided probabilities it iterates the following steps
    * for each file number provided in the path_dict dictionary it does the following:
    * reads the corresponding XML file containing a single mobility request and iteratively enriches all TripResults with randomly generated TSP data using _enrich\_trip\_result_ function
    * then it writes the enriched single mobility request into a new XML file

The code to run is then behind all the functions on the bottom, where the two dictionaries _all\_examples_ and _rs\_examples_ serve as a configuration for basic examples and RS examples, respectively. Then there is _factor\_probability\_values_ list storing the required probabilities of occurrence.
Next, is the seed is set, and examples are generated.
The code:
```python
# for all examples
all_examples = {
    'example_path': '../xml_examples/basic_examples/sing_mob_exmpl_',
    'file_num': list(range(0, 11)),
    'generation_dir': '../xml_examples/basic_examples_TSP/example_',
    'xml_name': 'enriched_example_'
}

# for examples with RS data
rs_examples = {
    'example_path': '../xml_examples/RS_examples_/rs_exmpl_',
    'file_num': [1, 3, 10],
    'generation_dir': '../xml_examples/RS_examples_TSP/',
    'xml_name': 'rs_tsp_example_'
}

# set seed
random.seed(123)

# generate TSP data
generate_examples(all_examples)
# generate ridesharing TSP data
generate_examples(rs_examples)
```

### Help functions
* _err\_print_ - gives error output, currently just outputs text to sys.stderr
* _create\_SubElement_ - adds to an element provided as _\_parent_ a subelement with a given tag, text and attributes.
* _add\_TSP\_info_ - adds provided TSP info to a specified element, as OfferitemContext element with two child Code and Value, where to the Code element is _code parameter added as text with a _legid appended to _code if provided. The _value is added as text to the Value element.
* _change\_append\_user\_id_ - appends the text_append parameter to User or Traveller element's text.
* _get\_mode_ - finds the mode of the leg which ID is provided as legid, inside a TripResult provided as a parameter trip_res and returns it as a string. If the mode is not found, an error message is printed and 0 returned.
* _datetime\_to\_unix_ - function to convert datetime to Unix timestamp if the time is below Unix 0 (negative) add it to Unix time
* _random\_date_ - random date generation for a given range (start, end) in a provided format. The prop parameter is the probability serving as a proportion between start and date, which specifies exactly the date.
* _generate\_value_ - generate a value for a given factor, where the val_dict is a dictionary with factor names as keys and list of [domain, from, to] as values. The range domain is taken from the 0 index and the range from 1 and 2 indices of the list. If the domain is not from {'real', 'int', 'date'}, where int is also for binary values, it returns an error.


