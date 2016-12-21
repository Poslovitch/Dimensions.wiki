# Introduction

Le biome est la brique de base de toutes les dimensions que vous pourrez créer avec l'API.
Créer un biome n'est pas complexe, à l'inverse de sa configuration : beaucoup de paramètres sont disponibles.

Je vais les détailler en prenant pour exemple le biome _Desert Mountains_ (classe: DBiomeDesertMountains).

# Créer le biome

Pour créer un biome, il est préférable de le faire dans une classe héritant de l'objet **DBiome**. L'instanciation est possible mais je préfère cette méthode par soucis de lisibilité et de possibilité de modifications.

Notre classe ressemble donc à cela : 

`public class DBiomeDesertMountains extends DBiome{}`

Créons maintenant un constructeur sans paramètres, et commençons par appeler le constructeur de la classe DBiome : 

`super(id, biome, climate, poisonousWater, allowRivers)`

Effectivement, il existe deux constructeur pour DBiome, mais nous utiliserons ici le plus simple.

Ainsi, dans ce constructeur, nous avons 5 paramètres à renseigner :
* **id** (_String_) : ID du biome. C'est avec ce paramètre que Dimensions reconnaîtra le biome. Faites donc attention à ce qu'elle ne soit pas identique à celle d'un autre biome ! Il est préférable de l'écrire en suivant la convention des énumérations, c'est à dire **"BIOME_ETRANGE"**.
* **biome** (_Biome_) : Biome vanilla. Il sert à définir la couleur de l'herbe et la météo.
* **climate** (_Climate_) : Influe sur la génération uniquement : il permet de répartir les biomes en fonction de leur climat (sauf si instruction contraire dans les paramètres de la Dimension). [Voir la liste](https://github.com/Poslovitch/Dimensions/wiki/Climate/)
* **poisonousWater** (_boolean_) : Rend la baignade dans les eaux du biome moins agréable...
* **allowRivers** (_boolean_) : Influe sur la génération : autorise ou non la génération de rivières au sein ou à proximité du biome.

Voici ce que ça donne pour notre biome : 

`super("DESERT_MOUNTAINS", Biome.DESERT_HILLS, Climate.DESERT, false, false);`

# BiomeGenerationRules : Paramétrer la génération

BiomeGenerationRules (que je vais abréger en BGR) est l'objet qui stocke TOUS les paramètres de génération. Il est littéralement l'apparence de votre biome. Cela implique que vous passerez la majorité de votre temps dessus à expérimenter des valeurs afin d'obtenir le résultat que vous cherchez.

## Instancier et appliquer au biome

BGR s'instancie comme tout autre objet. Son constructeur ne contient pas d'arguments.

`BiomeGenerationRules bgr = new BiomeGenerationRules();`

Ensuite, pour appliquer BGR au biome, on utilise la méthode _setBiomeGenerationRules()_ :

`this.setBiomeGenerationRules(bgr);`

## Les valeurs par défaut de BGR