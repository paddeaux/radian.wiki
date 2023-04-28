RADIAN is controlled via the `parameters.json` file, allowing for granular control of the generation process, including the spatial patterns being implemented and the metadata being added.

## **filename**
The path of the polygon within which points are to be generated, given in GeoJSON format eg. *"scenarios/glasgow/2579.geojson"*

## **total_pts**
The total number of points to be generated. The number of primary and secondary points is derived from this value based on the value of *ratio*

## **gen_type** 
This determines the type of *secondary* generation that should take place. The possible values are as follows:
* 0 - No secondary generation
* 1 - Secondary generation with *equal* area polygons, and an equal number of points assigned to each.
* 2 - Secondary generation with *variable* area polygons, and an *equal number* of points assigned to each.
* 3 - Secondary generation with *variable* area polygons, and points are assigned to polygons based on their size.

## **ratio**
Given a value between 0 and 100, this alters the number of points assigned to the primary and secondary generation stages, e.g. 75 = 75% primary, 25% secondary etc.

## **vor_num**
The number of voronoi polygons to be generated in the secondary generation phase.

## **table_name**
The name given to the resulting SQL table when the dataset is outputted to a PostgreSQL dump file.

## **default_vars**
Boolean value that includes the "default" variables in the dataset (true = yes, false = no)

## **rand_var_types**
List of additional variable types, including "ts" - timestamp, "int" - integer, "str" - string. E.g. ["ts", "int", "str"]

## **rand_var_names**
List of names for the additional variables as will appear in the outputted datasets. E.g. ["timestamp_one", "integer_one"]

## **rand_var_params**
List of ranges/parameters for the additional variables, given as ranges for timestamps and integers, and lengths for strings. E.g. [["2022-01-01 00:00:00", "2022-12-31 23:59:59"],[1,999], 25],

## **rand_centroid"**
Boolean value that determines if the original polygon centroid (**False**) is used in the creation of the primary generation buffers, or if a randomly generated "moving" centroid is used.

## **int_range**
To be removed

## **string_len**
To be removed

## **timestamp_range**
To be removed

## **to_sql**
Boolean value used to output the dataset to a PostgreSQL dump file.

## **to_geojson**
Boolean value used to output the dataset to a GeoJSON file.

## **to_png**
Boolean value used to output the plotted dataset to a .png file.

## **vor_to_geojson**
Boolean value used to output the secondary voronoi regions to a GeoJSON file.

## **vor_to_sql**
Boolean value used to output the secondary voronoi regions to a PostgreSQL dump file.

## **png_filename**
Filename used for the outputted .png file.

## **plot**
Boolean variable used to plot the resulting dataset.

## **breakdown**
Boolean variable used to plot the primary/secondary breakdown and the voronoi buffer regions in the plotted output.

## **basemap**
Boolean variable used to plot a contextily basemap under the data (doesn't appear when breakdown is used)

## **extra_var**
Boolean variable used to include extra csv-based variables.

## **extra_var_types**
List of types of the additional csv variables. E.g. ["str", "str"]

## **extra_var_name**
List of names given to each additional csv variable. E.g. ["var_string", "string_equal_dist"]

## **extra_var_file**
List of filenames of the csv file(s) to be pulled from for the extra variables. E.g. ["restaurant.csv", "restaurant_no_weights.csv"]

## **set_seed**
Boolean variable to use a set seed for generation

## **seed**
Seed value for random generation.
