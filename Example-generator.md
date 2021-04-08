## Single mobility request creation
Description of [mobility_request_generation_TRIAS.py](https://github.com/Ride2Rail/trias-example-generator/blob/main/src/mobility_request_generation_TRIAS.py)

First, we split the large XML TRIAS example into TripResults ( totally 559) using the following code:
```python
trias_big_root = etree.parse("../xml_examples/example-offers.xml", parser=parser).getroot()
trip_res_list = trias_big_root.findall(".//ns3:TripResult", NS)
```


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

# selected_merged_trips = [6, 18, 21, 26, 30, 33, 45, 67, 107]
selected_merged_trips = [4, 6, 16, 17, 24, 29, 38, 41, 60, 63, 11]

sel_merged_trips = [merged_trip_res[i] for i in selected_merged_trips]
```

## Enrichment of TRIAS examples by ride sharing 

## Enrichment of TRIAS data by TSP data