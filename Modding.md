Note : Le tutoriel peut être mauvais ainsi que le résultat car le jeu n'a pas encore établis "vraiment" son vrai système de mods donc seul une partie est disponible.

Bienvenue dans le tutoriel pour apprendre à créer un mod Pokemon Mixte.
Voici le sommaire pour créer le mod :

1. Préparation
2. Les Maps
3. Nouveau Type
4. Une nouvelle Espèce
5. Les Attaques et les Natures
6. Résultat

# Préparation
Pour commencer, télécharger Unity 3D, et télécharger les sources de jeu sur GitHub et installez-les.

Maintenant nous allons créer notre premier MonoBehaviour,  déclarer d'abord une variable :

<font color="red"><code>var ExampleMod:Mod;</code></font>

Puis déclarons dans la fonction Start(), les paramètres de notre variable :

    function Start ()
    {
       ExampleMod = Mod("MyMod");
    }

Voilà, la préparation est terminée, attachée vôtre MonoBehaviour à un GameObject comme la Caméra, maintenant regardez la suite !

### Mon organisation + class finale
Je vous conseille de faire une fonction pour les espèces, une pour les attaques, une pour les natures et une pour les types comme cette class :

    var ExampleMod:Mod;
    
    function Start ()
    {
       ExampleMod = Mod("MyMod");
       
       InitEspece();
       InitAttaque();
       InitNature();
       InitType();
    }
    
    function InitEspece()
    {
       
    }
    
    function InitAttaque()
    {
       
    }
    
    function InitNature()
    {
       
    }
    
    function InitType()
    {
       
    }

# Les Maps
Dans cette partie nous nous consacrerons aux maps. Donc tout d'abord télécharger ce logiciel :
[PokeMap](http://www.mediafire.com/download/pw7st9hl61d001m/PokeMap+0.1+Beta.RAR).

Venez dans l'OS (C:), et créer un dossier se nommant "Pokemap", à l'intérieur créer un fichier se nommant "map.js" et un autre "le nom de votre map.js" (je vous le conseille pour mieux s'organiser).
Maintenant fait, créer une nouvelle scène dans Unity 3D représentant la scène de vôtre map.
Créez un javascript et copiez coller ce code ci :

    var grass:GameObject;
    var water:GameObject;
    var sand:GameObject;
    var wood:GameObject;
    
    function CreateDecor(rotation:Vector3, posX:int, posZ:int, object:GameObject, bool:boolean)
    {
        if (bool)
        Instantiate(object, Vector3(posX, object.transform.localScale.y/2, posZ), Quaternion.Euler(rotation.x, rotation.y, rotation.z));
        
        else
        Instantiate(object, Vector3(posX, 0, posZ), Quaternion.Euler(rotation.x, rotation.y, rotation.z));
    }
    
    function Start()
    {
        
    }

Assignez le fichier a un GameObject et les variables depuis l'inspecteur en les cherchant dans le dossier GameObject et ImportAssets (minTree pour wood, grass, water, et sand1).

Après, ouvrez PokeMap et personnaliser vôtre map comme vous le voulez.

/!\ Attention /!\
N'appuyer jamais deux fois ou plus sur une case (sauf avec l'arbre ou seul trois fois et plus font des problèmes.

Maintenant fait, copiez le contenu de map.js et collez le dans la function Start() du fichier et aussi dans celui ci "le nom de votre map.js".

Rajoutez le personnage (GameObject/Characters).

Lancez le jeu, et regardez vôtre map !

###Résultat
![](http://www.pixenli.com/images/1417/1417982575071597900.png)

# Les Types
Maintenant que nous avons préparer les principales affaires ainis que la map, il est temps de créer : un nouveau Type !

Pour commencer, créons une nouvelle variable :

<code>var ExampleType:Type;</code>

Maintenant, dans la fonction Start() ou InitType(), rajoutons ceci :

<code>ExampleType = Type(id, nom);</code>

id reprèsente l'id (int) de notre type (les id de -1 à 19 sont déjà pris dans le jeu).
nom reprèsente son appelation (String).

C'est une chose de faite, maintenant, rajoutons les faiblesses et resistances (à votre choix).

    ExampleType.AddFaiblesse(faiblesse, nombre);
    ExampleType.AddResistance(resistance, nombre);

faiblesse représente l'id du type auquel il y a une faiblesse.
resistante représente l'id du type auquel il y a une resistante.
Et nombre représente la place de la faiblesse/resistance, elle varie de 0 à 4, c'est-à-dire que vous pouvez mettre jusqu'à 5 faiblesses/resistance à vôtre type.

Par exemple ceci :

    ExampleType.AddFaiblesse(2, 0);
    ExampleType.AddFaiblesse(3, 1);
    ExampleType.AddFaiblesse(7, 2);
    
    ExampleType.AddResistance(5, 0);
    ExampleType.AddResistance(8, 1);

Notre type et enfin créer ! Regardons comment créer une Espèce.

### Class finale

    var ExampleMod:Mod;
    var ExampleType:Type;
    
    function Start ()
    {
       ExampleMod = Mod("MyMod");
       
       InitEspece();
       InitAttaque();
       InitNature();
       InitType();
    }
    
    function InitEspece()
    {
       
    }
    
    function InitAttaque()
    {
       
    }
    
    function InitNature()
    {
       
    }
    
    function InitType()
    {
       ExampleType = Type(20, "Gravité");
       
       ExampleType.AddFaiblesse(2, 0);
       ExampleType.AddFaiblesse(3, 1);
       ExampleType.AddFaiblesse(7, 2);
       
       ExampleType.AddResistance(5, 0);
       ExampleType.AddResistance(8, 1);
    }

# Une nouvelle Espèce
Dans cette partie nous allons apprendre à créer une nouvelle Espèce de Pokémon.

Commençons par déclarer une nouvelle variable dans notre class :

<code>var ExampleEspece:Espece;</code>

Maintenant fais, nous allons rajoutez dans la fonction Start() ou InitEspece() cette ligne :
<code>ExampleEspece = Espece(type1, type2, pv, att, atts, def, defs, vitesse, nom);</code>
Aussi remplacez ces paramètres par les stats de bases (int) de vôtre espèce (voir Poképédia ou Bulbapédia pour savoir à quoi sert les stats de bases).
Remplacez type1 et type2 par les variables (Type) construits auparavant.
Et bien sur, nom est le nom de l'espèce (String).

Cela donne pour moi ça :

<code>ExampleEspece = Espece(ExampleType, null, 59, 68, 95, 25, 55, 55, "Graviton");</code>

Maintenant c'est fait ! Une nouvelle Espèce a été ajouté au jeu !

### Class finale

    var ExampleMod:Mod;
    var ExampleType:Type;
    var ExampleEspece:Espece
    
    function Start ()
    {
       ExampleMod = Mod("MyMod");
       
       InitEspece();
       InitAttaque();
       InitNature();
       InitType();
    }
    
    function InitEspece()
    {
       ExampleEspece = Espece(ExampleType, null, 59, 68, 95, 25, 55, 55, "Graviton");
    }
    
    function InitAttaque()
    {
       
    }
    
    function InitNature()
    {
       
    }
    
    function InitType()
    {
       ExampleType = Type(20, "Gravité");
       
       ExampleType.AddFaiblesse(2, 0);
       ExampleType.AddFaiblesse(3, 1);
       ExampleType.AddFaiblesse(7, 2);
       
       ExampleType.AddResistance(5, 0);
       ExampleType.AddResistance(8, 1);
    }

# Les Attaques et les Natures
Yes, j'ai mon Espèce, mon Type, et maintenant nous allons créer une nouvelle attaque  et une Nature !

## Les Attaques
Comme d'habitude, une variable à déclarer :

<code>var ExampleAttaque:Attak;</code>

Puis une ligne à ajouter dans Start() ou InitAttaque() :

<code>ExampleAttaque = Attak(nom, type, pss, pui, prec, pp);</code>

nom, représente le nom de l'attaque (String).
type, bah, son type.
pss représente la catégorie de l'attaque (int) qui est soit 0 (Physique), 1 (Spécial), ou 2 (Status).
pui représente la puissance de l'attaque.
prec est la précision de l'attaque.
pp reprèsente le nombre de points de pouvoir du Pokémon.

Ca peut donner par exemple ceci :

<code>ExampleAttaque = Attak("Nouvelle Comète", ExampleType, 1, 80, 100, 10);</code>

## Les Natures
Les Natures, c'est super simple, juste une variable :

<code>var ExampleNature:Nature;</code>

Ainsi que le constructeur de la class Nature a appeler (Dans Start() ou InitNature()).

<code>ExampleNature = Nature(att, atts, def, defs, vitesse);</code>

Remplacer ces noms par vôtre choix entre ces trois chiffres : 1(Augmentation), 0(Rien), -1(Diminution).

Chez moi c'est sa :

<code>ExampleNature = Nature(0, 1, 0, 0, -1);</code>

### Class finale

    var ExampleMod:Mod;
    var ExampleType:Type;
    var ExampleEspece:Espece
    var ExampleAttaque:Attak;
    var ExampleNature:Nature;
    
    function Start ()
    {
       ExampleMod = Mod("MyMod");
       
       InitEspece();
       InitAttaque();
       InitNature();
       InitType();
    }
    
    function InitEspece()
    {
       ExampleEspece = Espece(ExampleType, null, 59, 68, 95, 25, 55, 55, "Graviton");
    }
    
    function InitAttaque()
    {
       ExampleAttaque = Attak("Nouvelle Comète", ExampleType, 1, 80, 100, 10);
    }
    
    function InitNature()
    {
       ExampleNature = Nature(0, 1, 0, 0, -1);
    }
    
    function InitType()
    {
       ExampleType = Type(20, "Gravité");
       
       ExampleType.AddFaiblesse(2, 0);
       ExampleType.AddFaiblesse(3, 1);
       ExampleType.AddFaiblesse(7, 2);
       
       ExampleType.AddResistance(5, 0);
       ExampleType.AddResistance(8, 1);
    }

Page en construction...