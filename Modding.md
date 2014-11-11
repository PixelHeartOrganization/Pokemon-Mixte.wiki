Note : Le tutoriel peut être mauvais ainsi que le résultat car le jeu n'a pas encore établis "vraiment" son vrai système de mods donc seul une partie est disponible.

Bienvenue dans le tutoriel pour apprendre à créer un mod Pokemon Mixte.
Voici le sommaire pour créer le mod :

1. Préparation
2. Une nouvelle Espèce
3. Les Attaques
4. Les Natures
5. Nouveau Type
6. Résultat

### Préparation
Pour commencer, télécharger Unity 3D, et télécharger les sources de jeu sur GitHub et installez-les.

Maintenant nous allons créer notre premier MonoBehaviour,  déclarer d'abord une variable :
<code>var ExampleMod:Mod;</code>

Puis déclarons dans la fonction Start(), les paramètres de notre variable :
<code>function Start ()</code>

<code>{</code>

<code>ExampleMod = Mod("MyMod");</code>

<code>}</code>

Voilà, la préparation est terminée, maintenant regardez la suite !