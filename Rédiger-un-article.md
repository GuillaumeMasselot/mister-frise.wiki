# Format de rédaction

Les articles du site sont rédigés au format [Yaml](https://yaml.org/).

Les bases du Yaml : [https://learnxinyminutes.com/docs/fr-fr/yaml-fr/]

## API
Article :
```
author: String, // Nom de l'auteur de l'article
imgUrl: String, // L'URL de l'image de l'article
intro: String, // texte d'introduction
events: [Event] // Liste des événements dont traite l'article (leur structure est décrite ci-dessous)
tags: [String], // Liste des mots-clé en lien avec l'article (sert à la recherche)
sources: [String], // Liste des liens vers les sources de l'article
links: [String], // (optionnel) Liste des liens vers des articles/livres/etc... en lien avec le sujet traité par l'article
notes: [String], // (optionnel) Liste de notes qui servent à contextualiser l'article ou ajouter quelques points non temporels
```

Event :
```
start: String, // Date de l'événement au format YYYY ou MM/YYYY ou DD/MM/YYYY
end: String, // (optionnel) Date de fin de l'événement (ne rien renseigner si l'événement ne s'étend pas sur une plage de temps)
dateLabel: String, // Texte pour décrire la(les) date(s) de l'événement. Par ex : Début du IIIe siècle.
title: String, // Titre de l'événement
subtitle: String, // (optionnel) Sous titre de l'événement
img: String, // (optionnel) Image associée à l'événement
details: String, // (optionnel) Texte qui décrit l'événement
group: String // (optionnel) Plusieurs événements appartenant au même groupe seront affichés sur la même ligne dans la timeline intéractive
```

## Exemple d'article :

```yaml
title: Mon titre
intro: >
  Une intro
  sur plusieurs
  lignes
imgUrl: https://ak7.picdn.net/shutterstock/videos/13856177/thumb/1.jpg
events:
  - event: 
      title: Un événement particulier
      subtitle: Un sous titre #optionnel
      start: -2000
      end: -1000
      dateLabel: Tout le deuxième millénaire avant notre ère #optionnel
      group: Un label pour lier des événements sur la timeline interactive #optionnel
      details: Des détails croustillants sur mon événement #optionnel
  - event: 
      title: Un autre événement
      start: 30/04/1856
      end: 31/04/1856
notes:
  - Une note
  - Une autre note
  #...
```
# Outils de rédaction

## Visual Studio Code
Je conseille d'utiliser [Visual Studio Code](https://code.visualstudio.com/) pour un confort de dev/rédaction d'articles optimal.

## Utiliser mes snippets
Un snippet est un raccourci de génération de code. Je propose ici un snippet qui va créer un événement qu'on n'aura qu'à compléter pour se faciliter la vie dans la rédaction dans VSCode :

Ctrl+MAJ+P > Configure user snippets > new global snippet file > donner un nom (friseEvenement par exemple) et copier le code ci-dessous à la place du contenu pré-généré :
```json
{
    "YamlFriseEvent":{
        "prefix":"fe",
        "scope": "yaml",
        "body":[
            "- event: ",
            "    title: ${1}",
            "    subtitle: ${2}",
            "    start: ${3:01/01/100}",
            "    end: ${4:31/12/199}",
            "    dateLabel: ${5}",
            "    group : ${6}",
            "    details : ${7}"
        ]
    }
}
```

Ce que dit ce code c'est que dans mon éditeur, si je suis dans un fichier Yaml (scope: yaml), lorsque je tape au clavier "fe" (prefixe: fe), une petite boite de dialogue me sera proposée. Si j'appuie sur "enter" pour valider la proposition, du code sera généré (ce qui est écrit dans le body). Ne me restera donc plus qu'à compléter les champs qui m'intéressent.

Donc en gros, dans ma rédaction, je vais écrire mon article et quand j'arriverai à la section events 
```yaml
...
events:
fe // je tape ici fe et je valide la proposition de VSCode
```
le code suivant sera généré :
```yaml
...
events:
  -event: 
    title: ,
    subtitle: ,
    start: ,
    end: ,
    dateLabel: ,
    group: ,
    details: 
```
