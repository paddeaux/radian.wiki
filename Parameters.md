RADIAN is controlled via the `parameters.json` file, allowing for granular control of the generation process, including the spatial patterns being implemented and the metadata being added.

# Generation

## **filename**
The path of the polygon within which points are to be generated, given in GeoJSON format eg. *"scenarios/glasgow/2579.geojson"*

## **set_seed**
Boolean variable to use a set seed for generation

## **seed**
Seed value for random generation.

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

# Output

## **table_name**
The name given to the resulting SQL table when the dataset is outputted to a PostgreSQL dump file.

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

# Additional Variables

## **random_vars**
Boolean value that includes the "default" variables in the dataset (true = yes, false = no)

## **random_var_dict**
A list of dictionaries for adding randomly generated *integers, strings, and timestamps* to generated data. Each item in the list should be a dictionary, with the following keys:
* type: specify the variable to be created, int/str/timestamp.
* name: specify the name of the variable/column.
* params: specify relevant parameter values:
   * Integers: A range for the generated values, e.g. [0,10]
   * Strings: An whole number length of the generated string.
   * Timestamp: A range indicating the earliest, and latest timestamps possible, e.g. [2023-11-20 00:00:00, 2023-11-21 00:00:00] 

## **rand_centroid**
Boolean value that determines if the original polygon centroid (**False**) is used in the creation of the primary generation buffers, or if a randomly generated "moving" centroid is used.

## **extra_var**
Boolean variable used to include extra csv-based variables.

## **extra_var_dict**
A list of dictionaries for adding extra, csv-generated variables. Each item in the list should be a dictionary, with the following keys:
* type: Str for strings, int for integers.
* name: Name of the variable/column.
* source: Directory of the .csv file being used for this variable.
