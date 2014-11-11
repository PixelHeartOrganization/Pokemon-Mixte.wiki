Note : Le tutoriel peut être mauvais ainsi que le résultat car le jeu n'a pas encore établis "vraiment" son vrai système de mods donc seul une partie est disponible.

Bienvenue dans le tutoriel pour apprendre à créer un mod Pokemon Mixte.
Voici le sommaire pour créer le mod :

1. Préparation
2. Une nouvelle Espèce
3. Les Attaques
4. Les Natures
5. Nouveau Type
6. Résultat

## Préparation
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

## Une nouvelle Espèce
Dans cette partie nous allons apprendre à créer une nouvelle Espèce de Pokémon.

Commençons par déclarer une nouvelle variable dans notre class :
<code>var ExampleEspece:Espece</code>

Maintenant fais, nous allons rajoutez dans la fonction Start () ou Espece cette ligne :
<code>ExampleEspece = Espece(pv, att, atts, def, defs, vitesse);</code>
Aussi remplacez ces paramètres par les stats de bases (int) de vôtre espèce (voir Poképédia ou Bulbapédia pour savoir à quoi sert les stats de bases).

Cela nous donne pour un Salamèche :
<code>ExampleEspece = Espece(39, 52, 60, 43, 50, 65);</code>

Maintenant c'est fait ! Une nouvelle Espèce a été ajouté au jeu !

### Class finale

    var ExampleMod:Mod;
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
       ExampleEspece = Espece(pv, att, atts, def, defs, vitesse);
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