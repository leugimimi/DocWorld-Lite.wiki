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
`This file will contain all patches that alter biome foraging. All but Lord of the Rims - Elves require [Vanilla Plants Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2134308522).`

    Vanilla Biomes + [Vanilla Plants Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2134308522)
        {VCE_Bearberry(BorealForest/ColdBog), VCE_RawCherry(Tundra), VCE_RawBanana(TropicalRainforest/TropicalSwamp), VCE_RawPricklyPear(AridShrubland)}
    [Lord of the Rims - Elves](https://steamcommunity.com/sharedfiles/filedetails/?id=1400234784)
        {LotRE_PlantLembas(LotRE_MallornForest)}
    More Vanilla Biomes
        {VCE_RawCherry(ZBiome_AlpineMeadow), VCE_RawPlum(ZBiome_CloudForest), VCE_RawPricklyPear(ZBiome_DesertOasis), VCE_RawApple(ZBiome_Grasslands), VCE_RawPeach(ZBiome_Marsh)}
    Realistic Planets - Fan Update
        {VCE_Bearberry(RRP_Steppes/RRP_Permafrost), VCE_RawPeach(RRP_Savanna), VCE_RawPricklyPear(RRP_TemperateDesert/RRP_Oasis), VCE_RawApple(RRP_Grassland)}
    RimUniverse - Biomes
        {VCE_Bearberry(Permafrost), VCE_RawApple(Grassland), VCE_RawPeach(Savanna), VCE_RawBanana(MoistDeciduousForest)}

### Cloth_Beds:
`This file will contain all patches that add cloth to bed construction recipes, with conditionals if certain mods are installed.`

    Vanilla
    Gloomy Furniture
    Rim Job World
    RIMkea
    Vanilla Furniture Expanded
    Vanilla Furniture Expanded - Spacer Module

### Enhanced_Miniaturisation:
`This file will contain all patches that replace/change the ability to miniaturize objects for Vanilla and Mods.`

    Vanilla
        {Torch_Lamp, CommsConsole, GroundPenetratingScanner, LongRangeMineralScanner, MoisturePump, MultiAnalyzer, OrbitalTradeBeacon, PodLauncher, Sarcophagus, ChemfuelPoweredGenerator, PowerSwitch, SolarGenerator, WindTurbine, WoodFiredGenerator, BiofuelRefinery, FabricationBench, HiTechResearchBench, ElectricCrematorium, Hopper, HydroponicsBasin, Cooler, PassiveCooler, Vent}
    Apothecary (Continued)
        {AYCharcoalFiredGenerator}
    Dubs Bad Hygiene
        {WindPump}
    Genetic Rim
        {GR_CryostabilizedEngine}
    High Tech Laboratory Facilities (Continued)
        {LabStation, LabTerminal}
    Medical Training
        {IF_MeditrainTable}
    Repair Workbench
        {ElectricTableRepair}
    RimPlas
        {RPGrapheneSolarGenerator, RPGrapheneWindTurbine}
    Simple Chains: Lumber
        {Owl_CarpentersTrestle, Owl_WoodDryingRack}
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
        {Lamps require glass, Minor grammar correction}
    Ceiling Lights
        {Ceiling light and Grow light require glass}
    Dubs Bad Hygiene
        {Ceiling Fans require glass}
    Dubs Skylights
        {Skylights require glass. Also removes "Dubs Skylights" glass resource.}
    Glitter Tech
    Glitter Tech (No Surgery)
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
    UN-Colony
        {Remove and replace all UN-Colony glass}

### Linkables:
`This file will contain all linkable patches that allow furniture from various mods to utilize modded linkables, based on Vanilla counterparts.`

    Change Dresser
        {Vanilla EndTable support}
    More Furniture
        {Vanilla EndTable support. Vanilla Furniture Expanded remove redundancy.}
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

### Misc:
`This file will contain all miscellaneous patches that replace/change all sorts of things from various mods.`

    Vanilla
        {Patch Vanilla flooring if Concrete exists, Add a melting mechanoid recipe for low tech colonies, Allow butcher spot and crafting spot to be placed on furniture}
    Concrete Walls
        {Use concrete from other mods}
    Expanded Roofing
        {Get rid of the annoying square shadows with glass roof}
    Expanded Materials - Metals
        {Return concrete flooring to normal}
    Fish Industry
        {Allow rotation of aquaculture basin (microfungus texture edited due to this), Stuff the pier}
    Fishing Nets
        {Increase fish spawn randomness, ensure minimum meat count per trap, and increase/further randomize the possible lifespan of all traps}
    Industrial Age - Objects and Furniture
        {Make gas lamps from require chemfuel}
    Lulu's Bones and Chitin
        {Bring Lulu's bones closer to Vanilla wood stats}
    Mamuffalo
        {Use Vanilla muffalo leather}
    Open The Windows
        {Allow regular windows to be made of stone}
    Power Switch
        {Remove hidden conduits}
    RIMkea
        {Nerf RIMkea furniture comfort and beauty}
    Rim of Madness - Bones
        {Wall nerf by 50 hitpoints}
    Roof Support
        {Minor edits, allow cover}
	SeedsPlease
		{Healroot recipes onto production benches}
	Simple Chains: Leather
		{Increase Max Capacity of tanning vat, Vanilla animal leather replacement}
    Simple Chains: Lumber
        {Make green lumber stats in-line with Vanilla lumber}
	Simple Chains: Steel
		{Create Bulk Recipes for steel, Add coal/charcoal to steel smelting list}
	Save Our Ship 2
		{Increase pod launcher range}
    Vanilla Armour Expanded
        {Allow armor to be made of woody stuff}
    Vanilla Factions Expanded - Medieval
        {Allow armor to be made of woody stuff}
    Vanilla Weapons Expanded
        {Balance tools: Hatchet, Pickaxe, Hammer, Shovel, Wrench, Cleaver (they should not be better than real weapons)}
    VGP Garden Gourmet
        {Stuff items}

### Multi_Mod_Support:
`This file will contain all patches that replace/change items based off whether or not multiple mods are loaded.`

    Ceramics
        {Expanded Woodworking, Fertile Fields, Vanilla Furniture Expanded - Production}
    Coal Expanded
        {Simple Chains: Lumber}
    Cupro's Stones
        {Simple Chains: Steel, RIMkea, MBS Faux Rock Wall, Simply More Bridges}
    DDA Security and More
        {Doors Expanded}
    Dubs Bad Hygiene
        {Apothecary (Continued), Vanilla Furniture Expanded - Farming, Fertile Fields, Fermenter, Fermenter (Continued)}
    Empire
        {Realistic Planets - Fan Update}
    Expanded Materials - Metals
        {Simple Chains: Lumber, VGP Garden Fabrics}
    Expanded Woodworking
        {Simple Chains: Leather, Survivalist's Additions}
    Extended Storage
        {Base, Rim Cuisine 2, Rim of Madness - Bones}
    Fertile Fields
        {Vanilla Plants Expanded}
    Floored
        {Simply More Bridges (Continued)}
    Glass+Lights
        {Raise The Roof, Rimatomics}
    Gloomy Vanilla Overhaul
        {Gloomy Extra - Kitchen}
    Harvest Organs Post Mortem
        {Alpha Animals, VGP Garden Medicine}
    Industrial Age - Objects and Furniture
        {VGP Garden Gourmet, Lord of the Rims - Dwarves (Continued), Lord of the Rims - Elves (Continued), Vanilla Furniture Expanded}
    Lulu's Bones and Chitin
        {Simple Chains: Lumber, Vanilla Factions Expanded - Insectoids}
    Medical Training
        {Thanks For All The Fish}
    More Planning
        {Circle And Oval}
    [T] MoreFloors
        {Stuffed Floors}
    Project RimFactory Revived
        {LWM's Deep Storage}
    ReGrowth: Biomes of The Rim
        {Expanded Woodworking}
    Repair Workbench
        {[LC] Survival Tools}
    Rimatomics
        {Vanilla Furniture Expanded - Power, Sparkling Worlds - Full Mod, Sparkling Worlds - Modular Core - Reduced features}
    RIMkea
        {Stuffed Floors}
    RimOverhaul
        {Simple Chains: Leather}
    Simple Chains: Leather
        {[SYR] Universal Fermenter, Vanilla Animals Expanded — Arid Shrubland, Vanilla Animals Expanded — Desert, Vanilla Animals Expanded — Ice Sheet, Vanilla Animals Expanded — Tropical Rainforest, Vanilla Factions Expanded - Vikings}
    Simple Chains: Lumber
        {Vanilla Furniture Expanded}
	Simply More Bridges (Continued)
        {Roads of the Rim, Roads of the Rim (Continued), Simple Concrete, Industrialisation}
    Slightly More Realistic Wool Production Revived
        {[HLX] ReGrowth - Extinct Animals Pack, Vanilla Animals Expanded — Extreme Desert, Vanilla Animals Expanded — Tundra, Vanilla Factions Expanded - Vikings}
    Smokeleaf Industry Reborn
        {Vanilla Brewing Expanded}
    Standalone Hot Spring
        {Dubs Bad Hygiene}
    UN-Colony
        {Industrialisation}
    Vanilla Armour Expanded
        {Dragons Not Included, NightVision}
    Vanilla Factions Expanded - Medieval
        {Dragons Not Included, Medieval Madness: Tools of the Trade}
    Vanilla Factions Expanded - Vikings
        {Dragons Not Included}
    Vanilla Furniture Expanded
        {Simple Chains: Leather, Misc. Training, Combat Training, Fertile Fields}
    Vanilla Furniture Expanded - Production
        {Apothecary (Continued), Medical System Expansion - Revived, Smokeleaf Industry Reborn, What the hack?!}
    Vanilla Furniture Expanded - Spacer Module
        {[WD] Reinforced Doors}
    Vanilla Weapons Expanded
        {Dragons Not Included}
    VGP Garden Fabrics / VGP Garden Fabrics Simplified
        {Vanilla Animals Expanded — Extreme Desert, Vanilla Animals Expanded — Tundra, Vanilla Factions Expanded - Vikings, [HLX] ReGrowth - Extinct Animals Pack, Vanilla Animals Overhaul Reloaded, MendAndRecycle, SeedsPlease}
    ZARS Production Spots
        {Thanks For All The Fish}

### Research_Projects:
`This file will contain all patches that replace/change research requirements for Vanilla and Mods.`

    Aquarium (Continued)
        {Allow you to feed your pet fish in Medieval era}
    Dragons Not Included
        {Change armor research}
    Extended Storage
        {Put Extended Storage behind Complex Furniture Tech (excluding food basket and wooden pallet)}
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
Ceramics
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