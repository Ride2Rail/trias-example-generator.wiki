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

## Code description
Here, we describe the code for single mobility request generation from the provided TRIAS example, RS data addition and TSP data generation.
To run these scripts, you need to add [xml_examples](https://github.com/Ride2Rail/trias-generator-xml-examples/tree/main/xml_examples) directory to the root of this directory.

### Single mobility request extraction
Description of [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py)

First, we split the large XML TRIAS example into TripResults ( totally 559) using the following code:
```python
trias_big_root = etree.parse("../xml_examples/example-offers.xml", parser=parser).getroot()
trip_res_list = trias_big_root.findall(".//ns3:TripResult", NS)
```

We iteratively merge the tripResults, if they have equal first and last stops (or addresses) (_start\_stop\_equal_) and if they start +-1 hour from the first tripRequest (_time\_within\_range_).

```python
merged_trip_res = [[trip_res_list[0]]]
# merge the trips having similar start time and same first and last stop into a list
for trip_res_1 in trip_res_list[1:]:
    merged = False
    for merged_group in merged_trip_res:
        trip_res_2 = merged_group[0]
        if start_stop_equal(trip_res_1[1], trip_res_2[1]) and time_within_range(trip_res_1[1], trip_res_2[1]):
            merged_group.append(trip_res_1)
            merged = True
            break
    if not merged:
        merged_trip_res.append([trip_res_1])

```
As the next step we examined the groups of trips belonging to a single mobility request, we picked 11 of them, which will serve as examples - stored in a list _sel\_merged\_trips
```python
selected_merged_trips = [4, 6, 16, 17, 24, 29, 38, 41, 60, 63, 11]

sel_merged_trips = [merged_trip_res[i] for i in selected_merged_trips]
```
For each of these trips we create an XML structure:
```python
ggg_parent = etree.Element('{http://www.vdv.de/trias}Trias', nsmap=NS)
gg_parent = etree.Element('{http://www.vdv.de/trias}ServiceDelivery', nsmap=NS)
g_parent = etree.Element('{http://www.vdv.de/trias}DeliveryPayload', nsmap=NS)
parent = etree.Element('{http://www.vdv.de/trias}TripResponse', nsmap=NS)

ggg_parent.append(gg_parent)

# append the user info
for t_el in trias_big_root[0]:
    if t_el.tag == '{http://www.vdv.de/trias}DeliveryPayload':
        break
    gg_parent.append(deepcopy(t_el))

gg_parent.append(g_parent)
```

Next, we write each TRIAS example belonging to a single mobility request. As first, we add locations and addresses to the beginning of the file, then we copy the TripResults and write the file into _xml\_examples_ directory, with names _sing\_mob\_exmpl\_i\_.xml, where _i_ is the number of example.
```python
for i, mer_trip_res in enumerate(sel_merged_trips):
    parent = etree.Element('{http://www.vdv.de/trias}TripResponse', nsmap=NS)
    g_parent.append(parent)
    # get stop references from trip list
    my_loc_list = get_loc_list(mer_trip_res)
    # get list of full locations
    stop_ref_list = get_stop_ref_list(my_loc_list, location_dict)
    loc_element = create_Locations_element(stop_ref_list)

    parent.append(loc_element)
    # deepcopy the trips into parent TripResponse
    for trip_res in mer_trip_res:
        parent.append(deepcopy(trip_res))
    # change the user ID according to the example
    change_user_id(gg_parent, i)
    et = etree.ElementTree(ggg_parent)
    et.write('../xml_examples/basic_examples/sing_mob_exmpl_' + str(i) + '.xml', pretty_print=True,
             xml_declaration=True, encoding='UTF-8', standalone='yes')
    # remove reference from parents
    parent.getparent().remove(parent)
```

If you change the _merged\_trip\_stats_ variable to _True_, the script will also output the statistics about the trips, tickets, transport modes etc.

### Enrichment of TRIAS examples by ride-sharing 
For generation of ridesharing data were used examples _sing\_mob\_exmpl\_1.xml_, _sing\_mob\_exmpl\_3.xml_, _sing\_mob\_exmpl\_10.xml_  using code from
[ridesharing_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/ridesharing_generator.py) and manual amendments.

### Enrichment of TRIAS data by TSP data
To enrich the TRIAS data with Travel Service Provider (TSP) data, we used the following script:
[TSP_data_generator.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/TSP_data_generator.py).
At first, we used dictionary _factor\_probabilitites\_dict_ to define probabilities of factors, and _factors_modes_dict_ to define available transport modes for the factors, _factors\_values\_dict_ sets the domain values for the factors.

The following code at the end of the file is called to generate the examples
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
The first two dictionaries (_all\_examples_, _rs\_examples_) are used for configuration the paths and names for the input and output XML files. Next, the 
seed is set and _generate\_examples_ function is called to generate TSP data.

```python
def generate_examples(path_dict, probabilities=[0.25, 0.5, 0.75]):
    for enriched_ver in range(1, 4):
        for key in factor_probabilitites_dict.keys():
            factor_probabilitites_dict[key] = probabilities[enriched_ver - 1]
        # directory with single mobility request examples
        # add sing_mob_exmpl_10.xml to the end
        for i in path_dict['file_num']:
            file = path_dict['example_path'] + str(i) + '.xml'
            if os.path.isfile(file):
                example_root = etree.parse(file, parser=parser).getroot()
                change_append_user_id(example_root, '-v-' + str(enriched_ver))
                for trip_res in example_root.findall(".//ns3:TripResult", NS):
                    enrich_trip_restult(trip_res)
                path = path_dict['generation_dir'] + path_dict['xml_name']
                if path_dict['generation_dir'] == '../output_files/basic_examples_TSP/example_':
                    path = path_dict['generation_dir'] + str(i) + "/" + path_dict['xml_name']
                etree.ElementTree(example_root).write(path + str(i) + '_v_' + str(enriched_ver) + '.xml',
                                                      pretty_print=True, xml_declaration=True, encoding='UTF-8',
                                                      standalone='yes')
            else:
                print(file + 'seems not like a valid file', file=sys.stderr)
```
This method generates for each non-walking ticket of each example factors with random values from the specified domains. The probability of occurrence of each factor is specified in _probabilities_ variable and is iterated so that for each of _probabilities_ value are examples generated. For more details of the generation see _enrich\_trip\_result_ method. This script works for both - with and without RS examples.
