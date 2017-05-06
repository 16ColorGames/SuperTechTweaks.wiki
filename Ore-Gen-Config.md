First off, all .json files in the supertechtweaks config folder will have a read attempted on them.

There are currently 3 kinds of ore generation: Veins, Clusters, and Plates. Veins generate as large veins of material that can span several chunks if the size is set large enough. Clusters are similar to vanilla generation. Plates are large, circular discs that only occupy a single y level.

A sample vein follows, please note that all comments (sections started with //) must be removed before the file will work properly:

    "cuprite":{
      "generator": "vein", //Set the generation to the vein type
      "ore": [{"ore": "Copper", "weight": 1.0}, {"ore": "Osmium", "weight": 0.01}, {"ore": "Cadmium", "weight": 0.01}], //See below for more info on this one
      "size": 4, //In this case, the number of branches for the vein
      "chance": 10, //Determines the rarity of this generation, approx. once per x chunks, where x is this value
      "minHeight": 32, //The minimum y to spawn at
      "maxHeight": 80, //The maximum height to generate at
      "properties": {
        "branchLength": 5 //The length of each branch
      }
    }

