# Introduction

Le biome est la brique de base de toutes les dimensions que vous pourrez créer avec l'API.
Créer un biome n'est pas complexe, à l'inverse de sa configuration : beaucoup de paramètres sont disponibles.

Je vais les détailler en prenant pour exemple le biome _Desert Mountains_ (classe: DBiomeDesertMountains).

# Créer le biome

Pour créer un biome, il est préférable de le faire dans une classe héritant de l'objet **DBiome**. L'instanciation est possible mais je préfère cette méthode par soucis de lisibilité et de possibilité de modifications.

Notre classe ressemble donc à cela :   
`public class DBiomeDesertMountains extends DBiome{}`

Créons maintenant un constructeur sans paramètres, et commençons par appeler le constructeur de la classe DBiome :  
`super(id, biome, climate, allowRivers)`

Effectivement, il existe deux constructeur pour DBiome, mais nous utiliserons ici le plus simple.

Ainsi, dans ce constructeur, nous avons 4 paramètres à renseigner :
* **id** (_String_) : ID du biome. C'est avec ce paramètre que Dimensions reconnaîtra le biome. Faites donc attention à ce qu'elle ne soit pas identique à celle d'un autre biome ! Il est préférable de l'écrire en suivant la convention des énumérations, c'est à dire **"BIOME_ETRANGE"**.
* **biome** (_Biome_) : Biome vanilla. Il sert à définir la couleur de l'herbe et la météo.
* **climate** (_Climate_) : Influe sur la génération uniquement : il permet de répartir les biomes en fonction de leur climat (sauf si instruction contraire dans les paramètres de la Dimension). [Voir la liste](https://github.com/Poslovitch/Dimensions/wiki/Climate/)
* **allowRivers** (_boolean_) : Influe sur la génération : autorise ou non la génération de rivières au sein ou à proximité du biome.

Voici ce que ça donne pour notre biome :  
`super("DESERT_MOUNTAINS", Biome.DESERT_HILLS, Climate.DESERT, false);`

# BiomeGenerationRules : Paramétrer la génération

BiomeGenerationRules (que je vais abréger en BGR) est l'objet qui stocke TOUS les paramètres de génération. Il est littéralement l'apparence de votre biome. Cela implique que vous passerez la majorité de votre temps dessus à expérimenter des valeurs afin d'obtenir le résultat que vous cherchez.

## Instancier et appliquer au biome

BGR s'instancie comme tout autre objet. Son constructeur ne contient pas d'arguments.  
`BiomeGenerationRules bgr = new BiomeGenerationRules();`

Ensuite, pour appliquer BGR au biome, on utilise la méthode `setBiomeGenerationRules(BiomeGenerationRules generationRules)` :  
`this.setBiomeGenerationRules(bgr);`

## Les valeurs par défaut de BGR

Tous les paramètres de BGR sont ceux par défaut lorsqu'il est instancié. Ce système permet de ne pas avoir à tout spécifier à chaque fois et donc de ne modifier que ce qui nous intéresse.  
Dans la liste ci-dessous, j'énumère les méthodes "getter" et la valeur par défaut.

* getAverageSizeInChunks() : **32**
* getTerrain() : **HashMap vide**
* generateCaves() : **true**
* generateRavines() : **true**
* generateFossils(): **true**
* generateMineshafts() : **true**
* generateVillages(): **true**
* generateTemples() : **true**
* generateDungeons() : **true**
* generateWaterLakes() : **true**
* generateLavaLakes() : **true**
* getGroundMaterial() : **new MaterialData(Material.GRASS)**
* getAverageGroundLayers() : **3**
* getTrees() : **HashMap vide**
* getTreesOnAverage() : **0**
* getStructures() : **HashMap vide**
* getStructuresOnAverage() : **0**
* getVegetation() : **HashMap vide**
* getVegetationDistribution() : **Vegetation.NORMAL**
* generateLeavesOnCliffs() : **false**
* getErosion() : **Erosion.NONE**
* RESSOURCES TODO

## Les paramètres obligatoires !

Les paramètres exigeant l'assignation d'une valeur sont signalés par un **[!]**.  
Si ceux-ci ne sont pas paramétrés, le biome ne pourra pas être généré.

## Modifier la taille moyenne du biome

Valeur par défaut : 32 chunks.  
Méthode à utiliser : `setAverageSizeInChunks(int size);`  
Info : La valeur attribuée est une valeur moyenne et de référence. Il est à noter que le paramètre **BiomeSize** dans les paramètres de la Dimension influe sur cette valeur en la divisant ou en la multipliant.

## [!] Modifier le terrain

Valeur par défaut : HashMap vide.  
Méthode à utiliser : `setTerrain(HashMap<TerrainType, TerrainSettings> terrain);`

### TerrainType

### TerrainSettings

## la suite...

# BiomeSpawnRules : paramétrer le spawn naturel d'entités

# Effets : paramétrer des effets (potions)

Ces options sont inspirées des _Instabilités_ de MystCraft (souvenir, souvenir...).  
Il vous est possible de paramétrer des effets de potions qui seront appliqués au joueur lorsqu'il est dans le biome, lorsqu'il est à la surface ou quand il nage (toujours en étant dans le biome pour ces derniers ^^).

Les possibilités sont seulement limitées par ce que Minecraft propose. Mais c'est déjà pas mal !  
Pour l'exemple, reprenons notre biome _Desert Mountains_ et voyons voir ce que nous pouvons faire :
* Il faut chaud dans les déserts. Cette chaleur fait transpirer le joueur, qui mine alors plus lentement (effet de biome)
* Les grains de sable volent à la surface, et on s'enfonce dans le sable à chaque pas... Quelle galère pour avancer ! (effet d'exposition au ciel)
* L'eau est rare, et quand on en trouve, diantre qu'elle est salée et brûlante ! (effet de nage)

**A noter:** même si une durée peut avoir été spécifiée dans le `PotionEffect`, elle ne sera pas utilisée.

## Effets de biome

Ces effets sont permanents de l'entrée du biome à la sortie de celui-ci.  
Méthode à utiliser: `setPermanentEffects(List<PotionEffect> effects)`

## Effets d'exposition au ciel

Ces effets sont appliqués quand le joueur est exposé au ciel, qu'il fasse jour ou nuit, et s'estompent peu de temps après s'il n'est plus sous le ciel.  
Méthode à utiliser: `setSkyExposureEffects(List<PotionEffect> effects)`

## Effets de baignade dans l'eau

Ces effets sont appliquées quand le joueur nage dans de l'eau, et s'estompent peu de temps après s'il sort de l'eau.  
Méthode à utiliser: `setWaterEffects(List<PotionEffect> effects)`