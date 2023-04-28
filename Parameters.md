RADIAN is controlled via the `parameters.json` file, allowing for granular control of the generation process, including the spatial patterns being implemented and the metadata being added.

## **Parameters**

`filename`: The path of the polygon within which points are to be generated, given in GeoJSON format eg. *"scenarios/glasgow/2579.geojson"*

`total_pts`: The total number of points to be generated. The number of primary and secondary points is derived from this value based on the value of *ratio*

`gen_type`: This determines the type of *secondary* generation that should take place. The possible values are as follows:
   * 0 - No secondary generation
   * 1 - Secondary generation with *equal* area polygons, and an equal number of points assigned to each.
   * 2 - Secondary generation with *variable* area polygons, and an *equal number* of points assigned to each.
   * 3 - Secondary generation with *variable* area polygons, and points are assigned to polygons based on their size.

	"ratio":50,
	"vor_num": 16,
	"table_name":"osm_comparison_radian",
	"default_vars" : false,
	"rand_var_types" : ["ts", "int"],
	"rand_var_names" : ["timestamp_one", "integer_one"],
	"rand_var_params" : [["2022-01-01 00:00:00", "2022-12-31 23:59:59"],[1,999]],
	"rand_centroid":false,
	"int_range": [1,1000],
	"string_len": 15,
	"timestamp_range": ["2022-01-01 00:00:00", "2022-12-31 23:59:59"],
	"to_sql":true,
	"to_geojson":true,
	"to_png":false,
	"vor_to_geojson":true,
	"vor_to_sql":false,
	"png_filename":"",
	"plot":false,
	"breakdown":true,
	"basemap": false,
	"extra_var":true,
	"extra_var_types" : ["str", "str"],
	"extra_var_name":["var_string", "string_equal_dist"],
	"extra_var_file":["restaurant.csv", "restaurant_no_weights.csv"],
	"set_seed": false,
	"seed" : 1878019349
}
