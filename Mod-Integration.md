STT supports several mods, and more support will be made available as I get around to it.

# Energy Systems

STT has library support for both RF and forge's built-in energy system. While STT does not directly use these, mods based on it (Mainly SuperTech Processing at the moment) can have machines that link into them.

# Content Addition

CraftTweaker support is included, with the following methods:
## mods.supertech.tweaks.addMaterial(String, String, int);
This command adds a new material type, including all of the components based on it. An example usage is as follows:
`mods.supertech.tweaks.addMaterial("Test", "0x00aa00, 7);`
This creates a material named Test with a green color, and a hardness of 7, meaning that you will need  tool that can mine level 7 materials.

# Tinker's Construct
By default, every material is meltable and many can be cast using the smeltery. Future support incoming.