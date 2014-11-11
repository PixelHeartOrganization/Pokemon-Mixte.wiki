Note : Le tutoriel peut être mauvais ainsi que le résultat car le jeu n'a pas encore établis "vraiment" son vrai système de mods donc seul une partie est disponible.

Bienvenue dans le tutoriel pour apprendre à créer un mod Pokemon Mixte.
Voici le sommaire pour créer le mod :

1. Préparation
2. Nouveau Type
3. Une nouvelle Espèce
4. Les Attaques
5. Les Natures
6. Résultat

# Préparation
Pour commencer, télécharger Unity 3D, et télécharger les sources de jeu sur GitHub et installez-les.

Maintenant nous allons créer notre premier MonoBehaviour,  déclarer d'abord une variable :

<code>var ExampleMod:Mod;</code>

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

# Les Types
Maintenant que nous avons préparer les principales affaires, il est temps de créer : un nouveau Type !

Pour commencer, créons une nouvelle variable :

<code>var ExampleType:Type;</code>

Maintenant, dans la fonction Start() ou InitType(), rajoutons ceci :

<code>ExampleType = Type(id, nom);</code>

id reprèsente l'id (int) de notre type (les id de -1 à 19 sont déjà pris dans le jeu).
nom reprèsente son appelation (String).

Note : Les faiblesses et resistances ne sont pas encore implémentés dans le jeu, cet article sera modifiés plus tard pour les insérer.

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
       ExampleType = Type(20, "Gravité");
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

# Une nouvelle Espèce
Dans cette partie nous allons apprendre à créer une nouvelle Espèce de Pokémon.

Commençons par déclarer une nouvelle variable dans notre class :

<code>var ExampleEspece:Espece;</code>

Maintenant fais, nous allons rajoutez dans la fonction Start() ou InitEspece() cette ligne :
<code>ExampleEspece = Espece(type1, type2, pv, att, atts, def, defs, vitesse, nom);</code>
Aussi remplacez ces paramètres par les stats de bases (int) de vôtre espèce (voir Poképédia ou Bulbapédia pour savoir à quoi sert les stats de bases).
Remplacez type1 et type2 par les variables (Type) construits auparavant.
Et bien sur, nom est le nom de l'espèce (String);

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
    }

# Les Attaques
Yes, j'ai mon Espèce, mon Type, et maintenant nous allons créer une nouvelle attaque !

Comme d'habitude, une variable à déclarer :

<code>var ExampleAttaque:Attak;</code>

Puis une ligne à ajouter dans Start() ou InitAttaque() :

<code>ExampleAttaque = Attak(nom, type, pss, pui, prec, pp);</code>

Page en construction...