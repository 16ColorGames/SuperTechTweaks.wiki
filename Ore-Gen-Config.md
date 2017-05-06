First off, all .json files in the supertechtweaks config folder will have a read attempted on them.

There are currently 3 kinds of ore generation: Veins, Clusters, and Plates. Veins generate as large veins of material that can span several chunks if the size is set large enough. Clusters are similar to vanilla generation. Plates are large, circular discs that only occupy a single y level.

A sample vein follows:

`"cuprite": {

        "generator": "vein",

        "ore": [{"ore": "Copper", "weight": 1.0}, {"ore": "Osmium", "weight": 0.01}, {"ore": "Cadmium", "weight": 0.01}],
		"size": 4,

        "chance": 10,
        "minHeight": 32,
        "maxHeight": 80,
		"properties": {
			"branchLength": 5
		}
    }`