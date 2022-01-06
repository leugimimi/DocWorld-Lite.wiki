Consider this a dictionary. In order to best utilize this, search for a mod name using CTRL+F(or other search function based on your OS).  
Each file can be toggled in mod settings, nullifying content.  
An example template of each file documentation is setup below.  
I do not document every detail here, but you can get a good idea of which mods interact.  
  
### File_Name:
`Description of File.`

    Mod_Name
        {Content or Mod_Name}
***
***

### Biome_Foraging:
`This file will contain all patches that alter biome foraging. All require Vanilla Plants Expanded, with the exception of Lord of the Rims - Elves.`

    Vanilla Biomes
        {VCE_Bearberry(BorealForest/ColdBog), VCE_RawCherry(Tundra), VCE_RawBanana(TropicalRainforest/TropicalSwamp), VCE_RawPricklyPear(AridShrubland)}
    Lord of the Rims - Elves
        {LotRE_PlantLembas(LotRE_MallornForest)}
    More Vanilla Biomes
        {VCE_RawCherry(ZBiome_AlpineMeadow), VCE_RawPlum(ZBiome_CloudForest), VCE_RawPricklyPear(ZBiome_DesertOasis), VCE_RawApple(ZBiome_Grasslands), VCE_RawPeach(ZBiome_Marsh)}
    Realistic Planets - Fan Update
        {VCE_Bearberry(RRP_Steppes/RRP_Permafrost), VCE_RawPeach(RRP_Savanna), VCE_RawPricklyPear(RRP_TemperateDesert/RRP_Oasis), VCE_RawApple(RRP_Grassland)}
    RimUniverse - Biomes
        {VCE_Bearberry(Permafrost), VCE_RawApple(Grassland), VCE_RawPeach(Savanna), VCE_RawBanana(MoistDeciduousForest)}

### Cloth_Beds:
`This file will contain all patches that add cloth to bed construction recipes, with conditionals if certain mods are installed.`

    Beds patched are from
		{Vanilla, Gloomy Furniture, RIMkea, Vanilla Furniture Expanded, Vanilla Furniture Expanded - Spacer Module.}
	Mods that nulify the changes are 
		{Beds Need Bedding, Modern Bed, [T] MoreBedsCloth and [JPT] Soft Warm Beds.}

### Enhanced_Miniaturisation:
`This file will contain all patches that replace/change the ability to miniaturize objects for Vanilla and Mods.`

    Vanilla
        {Torch_Lamp, CommsConsole, GroundPenetratingScanner, LongRangeMineralScanner, MoisturePump, MultiAnalyzer, PodLauncher, Sarcophagus, ChemfuelPoweredGenerator, PowerSwitch, SolarGenerator, WindTurbine, WoodFiredGenerator, ElectricCrematorium, Hopper, HydroponicsBasin, Cooler, PassiveCooler, Vent}
    Apothecary (Continued)
        {AYCharcoalFiredGenerator}
    Dubs Bad Hygiene
        {WindPump}
    Genetic Rim
        {GR_CryostabilizedEngine}
    RimPlas
        {RPGrapheneSolarGenerator, RPGrapheneWindTurbine}
    Smokeleaf Industry Reborn
        {HempSolarGenerator, HempolineGenerator}
    Vanilla Factions Expanded - Settlers
        {Windmill}
    Vanilla Furniture Expanded - Production
        {VFE_ComponentFabricationBench}
    Vanilla Furniture Expanded - Power
        {VFE_AdvancedWindTurbine, VFE_AdvancedSolarGenerator, VPE_HelixienGenerator, VPE_IndustrialHelixienGenerator, VFE_IndustrialWoodFiredGenerator, VFE_IndustrialChemfuelPoweredGenerator}

### Glass_Requisites (Glass+Lights mod required):
`This file will contain all patches that replace/change glass requirements for Vanilla and Mods using Glass+Lights as the base glass mod.`

    Vanilla
        {Lamps and Sun Lamp require glass}
    Ceiling Lights
        {Ceiling light and Grow light require glass}
    Dubs Bad Hygiene
        {Ceiling Fans require glass}
    Dubs Skylights
        {Skylights require glass. Also removes "Dubs Skylights" glass resource.}
    Glitter Tech, Glitter Tech (No Surgery)
        {Floodlight requires glass}
    Industrial Age - Objects and Furniture
        {Lamps require glass}
    More Furniture
        {Lamps and endtables require glass}
    Raise The Roof
        {Transparent roofs require glass}
    RIMkea
        {Kageshain lamps require glass}
    Rimplas, RimPlas (Continued)
        {CeilingLights require glass}
    Smokeleaf Industry Reborn
        {GrowLamps require glass}
    Static Quality Plus
        {Sun lamps require glass}
    Vanilla Factions Expanded - Settlers
        {Chemlamps require glass}
    Vanilla Furniture Expanded
        {Lamps require glass}
    Vanilla Furniture Expanded - Spacer Module
        {Lamps require glass, Vanilla outdoor lamps have equal lighting and resource requirements}
    Wall Light
        {Lamps require glass}
    UN-Colony (Continued), UN-Colony [1.2]
        {Remove and replace all UN-Colony glass}
	Simple Utilities: Ceiling
		{Lamps require glass}


### Linkables:
`This file will contain all linkable patches that allow furniture from various mods to utilize modded linkables, based on Vanilla counterparts.`

    Change Dresser
        {Vanilla EndTable support}
    Smokeleaf Industry Reborn
        {RimPlas (Continued), Vanilla Furniture Expanded - Production}
    Sparkling Worlds - Full Mod / Sparkling Worlds - Modular Core - Reduced features
        {Rimatomics}
    Vanilla Furniture Expanded
        {Vanilla EndTable support}
    Vanilla Furniture Expanded - Medical Module
        {Vanilla VitalsMonitor support}
    Vanilla Furniture Expanded - Production
        {Apothecary (Continued), Medical System Expansion - Revived, What the hack?!, Rimatomics, Sparkling Worlds - Full Mod, Sparkling Worlds - Modular Core - Reduced features, Swords (Continued)}
    Vanilla Furniture Expanded - Spacer Module
        {Vanilla EndTable support}
    Wall Vitals Monitor
        {Vanilla VitalsMonitor support}
	Medical IV's
		{Vanilla VitalsMonitor support}

### Misc:
`This file will contain all miscellaneous patches that replace/change all sorts of things from various mods.`

    Vanilla
        {Add a melting mechanoid recipe for low tech colonies}
    Expanded Roofing
        {Get rid of the annoying square shadows with glass roof}
    Fishing Nets
        {Increase fish spawn randomness, ensure minimum meat count per trap, and increase/further randomize the possible lifespan of all traps}
    Industrial Age - Objects and Furniture
        {Make gas lamps from require chemfuel}
    Mamuffalo
        {Use Vanilla muffalo leather}
    RIMkea
        {Nerf RIMkea furniture comfort and beauty}
    Rim of Madness - Bones
        {Wall nerf by 50 hitpoints}
    Roof Support
        {Minor edits, allow cover}
	SeedsPlease
		{Healroot recipes onto production benches}

### Multi_Mod_Support:
`This file will contain all patches that replace/change items based off whether or not multiple mods are loaded.`

    Ceramics VEF
        {Expanded Woodworking, Fertile Fields, Vanilla Furniture Expanded - Production}
    Cupro's Stones
        {Simple Chains: Steel, RIMkea, MBS Faux Rock Wall}
    Dubs Bad Hygiene
        {Fertile Fields, Fermenter, Fermenter (Continued)}
    Empire
        {Realistic Planets - Fan Update}
    Expanded Materials - Metals
        {Simple Chains: Lumber, VGP Garden Fabrics}
    Expanded Woodworking
        {Simple Chains: Leather, Survivalist's Additions}
    Extended Storage
        {Base, Rim Cuisine 2, Rim of Madness - Bones}
    Floored
        {Simply More Bridges (Continued)}
    Harvest Organs Post Mortem
        {Alpha Animals, VGP Garden Medicine}
    Industrial Age - Objects and Furniture
        {VGP Garden Gourmet, Lord of the Rims - Dwarves, Lord of the Rims - Elves}
    Medical Training
        {Thanks For All The Fish}
    More Planning
        {Circle And Oval}
    ReGrowth: Biomes of The Rim
        {Expanded Woodworking}
    Repair Workbench
        {[LC] Survival Tools}
    Smokeleaf Industry Reborn
        {Vanilla Brewing Expanded}
    Standalone Hot Spring
        {Dubs Bad Hygiene}
    Vanilla Furniture Expanded
        {Simple Chains: Leather, Fertile Fields}
    VGP Garden Fabrics / VGP Garden Fabrics Simplified
        {Vanilla Animals Expanded — Extreme Desert, Vanilla Animals Expanded — Tundra, Vanilla Factions Expanded - Vikings, [HLX] ReGrowth - Extinct Animals Pack}

### Research_Projects:
`This file will contain all patches that replace/change research requirements for Vanilla and Mods.`
	
    DDA Security and More
        {Doors Expanded}
    Glass+Lights
        {Raise The Roof}
    Vanilla Armour Expanded
        {[O21] Dragons Not Included}
    Vanilla Factions Expanded - Medieval
        {[O21] Dragons Not Included, Medieval Madness: Tools of the Trade}
	Vanilla Factions Expanded - Vikings
		{[O21] Dragons Not Included, Change armor research}
	Vanilla Furniture Expanded - Spacer Module
		{[WD] Reinforced Doors}
	Vanilla Weapons Expanded
		{[O21] Dragons Not Included}
	[O21] Dragons Not Included
		{change armor research}
    Fertile Fields [1.1]
        {Allow all terraforming in Medieval era}
    Glass+Lights
        {Disallow lights until electricity is researched, Remove Redundancies, Vanilla Furniture Expanded - Spacer Module}
    High Tech Laboratory Facilities (Continued)
        {Require Research for countertop}
    Industrial Age - Objects and Furniture
        {Telescope requires complex furniture}
    Industrial Rollers
        {Rollers require complex furniture and electricity}
    Medieval Madness: Tools of the Trade
        {Change weapon requirements}
    Medieval Medicines
        {Unlock drug lab buildable at first medicine research}
    RoofBomb
        {Shaped Charges require IEDs}
	Smoked meat
		{Make Smoked meat available after researching Pemmican, and hide the Smokehouse behind Complex Furniture}

### Stuffed_Items:
`This file will contain all patches that replace/change item stuffability for Vanilla and Mods.`

    Vanilla
        {Vent, Butcher Table, Tool Cabinet}
    VGP Garden Gourmet
        {Stuff items}
    Fish Industry
        {Stuff the pier}


*******
# Supported Mods in RimWorld 1.3
*******
```
Advanced Polyamory Beds
Alpha Animals
Alpha Biomes
Animal Medical Bed
Apothecary
Apothecary (Continued)
Aquarium (Continued)
Architect Expanded - Fences
Atlas Materials
CTS - Complete Tech Solutions (Continued)
Ceiling Lights
Ceramics VEF
Change Dresser
Charcoal
Circle And Oval
Clutter Structures
Coal Expanded
Colony Leadership
Combat Training
Concrete Walls
Cupro's Stones
DDA Security and More
DeCore
Door Mat
Doors Expanded (Dev)
Dragon's Descent
Dubs Bad Hygiene
Dubs Skylights
Empire
Expanded Materials - Metals
Expanded Roofing
Expanded Woodworking
Extended Storage
Extended Storage Extended
Extended Woodworking
Fantastic Decor
Fast regen 1.1
Fences And Floors
Fences And Floors (Continued)
Fences And No Floors
Fermenter
Fermenter (Continued)
Fertile Fields
Fish Industry
Fishing Industry
Fishing Nets
Floor Lights
Floored
Genetic Rim
Geyser Cooker
Give up your building
Glass+Lights
Glitter Tech
Glitter Tech (No Surgery)
Glitter Tech {No Surgery}
Gloomy Extra - Kitchen
Gloomy Furniture
Gloomy Vanilla
Gloomy Vanilla Overhaul
GloomyFurniture
Glowstone
Harvest Organs Post Mortem
High Density Hydroponics
High Tech Laboratory Facilities (Continued)
Industrial Age - Objects and Furniture (Continued)
Industrial Rollers
Industrialisation
Insulation
Insulation (Continued)
Invisible Animal Beds
JetPack
JetPack (Continued)
Jurassic Rimworld
LED Lights
LWM's Deep Storage
Large Animal Beds
Larger Solar Panels
Lord of the Rims - Dwarves (Continued)
Lord of the Rims - Elves (Continued)
Lulu's Bones and Chitin
MBS Faux Rock Wall
Mechalit Core
Medical Supplements
Medical Supplements (Continued)
Medical System Expansion - Revived
Medical Training
Medieval - Vanilla
Medieval Medicines
MendAndRecycle
Metallic Batteries
Misc. Training
Mitz's Chicken Coop Mod
More Furniture [1.1 + 1.2]
More Hydroponics
More Linkables
More Planning
More Vanilla Biomes
NPDTiers - The Nutrient Paste Expansion Mod (Continued)
Natural Lakes
Natural Paths
Neon Rim: The Rimworld Signs Pack
NightVision
Open The Windows
Outdoor Lighting
Over-Wall Nutrient Paste Dispenser
Plant Growing Wall Light
Polyamory Beds
Polyamory Beds (Vanilla Edition)
Power Switch
Preemptive Strike
Preemptive Strike (Fork)
Primitive Storage
Project RimFactory Revived
Questionable Ethics Enhanced
RIMkea
Raise The Roof 1.2
ReGrowth: Biomes of The Rim - Boreal Expansion
ReGrowth: Biomes of The Rim - Tundra Expansion
ReGrowth: Biomes of The Rim - Wasteland
Realistic Planets - Fan Update
RedistHeat
Remote Tech
Repair Workbench
Replace Stuff
Revia Race
Rim Cuisine 2
Rim of Madness - Bones
RimBees
RimFridge
RimJobWorld
RimOverhaul
RimPlas
RimPlas (Continued)
RimWriter
Rimatomics
Rimefeller
Rimoleum
Rimoleum (Continued)
Roads of the Rim
Roof Support
RoofBomb
Save Our Ship 2
Science Never Stops: Ambition of the Cosmic
SeedsPlease
Simple Chains: Leather
Simple Chains: Lumber
Simple Chains: Steel
Simple Coal
Simple Concrete
Simply More Bridges
Simply More Bridges (Continued)
Slightly More Realistic Wool Production Revived
Smarter Vanilla Food
Smoked meat
Smokeleaf Industry Reborn
Sparkling Worlds - Full Mod
Sparkling Worlds - Modular Core - Reduced features
Standalone Hot Spring
Static Quality Plus
Steam Light
Storage Solutions
Stuffed Floors
Survival Meals Expanded
Survivalist Additions
Survivalist's Additions
Thanks For All The Fish
Training Rack
UN-Colony (Continued)
Utility Columns
VFE-Production
VGP Garden Canning
VGP Garden Drinks
VGP Garden Fabrics
VGP Garden Fabrics Simplified
VGP Garden Gourmet
VGP Garden Medicine
VGP Garden Tools
VGP Soylent Production
VGP Vegetable Garden
Vanilla Animals Expanded — Arid Shrubland
Vanilla Animals Expanded — Desert
Vanilla Animals Expanded — Extreme Desert
Vanilla Animals Expanded — Ice Sheet
Vanilla Animals Expanded — Tropical Rainforest
Vanilla Animals Expanded — Tundra
Vanilla Animals Overhaul Reloaded
Vanilla Armour Expanded
Vanilla Books Expanded
Vanilla Brewing Expanded
Vanilla Brewing Expanded - Coffees and Teas
Vanilla Cooking Expanded
Vanilla Cooking Expanded - Stews
Vanilla Cooking Expanded - Sushi
Vanilla Factions Expanded - Medieval
Vanilla Factions Expanded - Settlers
Vanilla Factions Expanded - Vikings
Vanilla Furniture Expanded
Vanilla Furniture Expanded - Farming
Vanilla Furniture Expanded - Medical Module
Vanilla Furniture Expanded - Power
Vanilla Furniture Expanded - Production
Vanilla Furniture Expanded - Props and Decor
Vanilla Furniture Expanded - Security
Vanilla Furniture Expanded - Spacer Module
Vanilla Plants Expanded
Velcroboy's Japanese Revival
Wall Light
Wall Sun Lamp
Wall Vitals Monitor
What The Hack
ZARS Production Spots
Zen Garden
[D] Thermodynamics - Hot Meals
[ELIF] Flooring and Decorative Options
[JDS] Simple Storage
[JPT] Soft Warm Beds
[LC] Survival Tools
[O21] Dragons Not Included
[RF] Fishing
[SYR] Doormats
[T] MoreFloors
[WD] Fueled Heaters
[WD] Reinforced Doors
[sd] Chicken Nest (Continued)
[sd] Goodnight (Continued)
【1.1】Animalstrawbed
```