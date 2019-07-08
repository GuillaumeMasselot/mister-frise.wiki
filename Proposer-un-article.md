2 solutions sont possibles :

# [Écrire un article au format Yaml](https://github.com/GuillaumeMasselot/mister-frise/wiki/R%C3%A9diger-un-article) et me l'envoyer par mail
C'est la solution la plus simple pour les gens qui ne veulent rien installer sur leur poste ou qui n'ont aucune notion de dev informatique (et qui ne veulent pas investir de temps à l'apprendre).

# Faire une Pull Request
Une pull request est une proposition de modification de mon code source. Pour en faire une, vous pouvez suivre le [tutoriel suivant](https://code.visualstudio.com/Docs/editor/versioncontrol)

Sinon, en voici un résumé :

1. Installer [Git](https://git-scm.com/download)
2. Installer [Visual Studio Code](https://code.visualstudio.com/)
3. Dans VSCode, ouvrir la palette de commandes (Ctrl+Shift+P) et taper "Git: Clone" (sélectionner la proposition au besoin)
4. Coller: https://github.com/GuillaumeMasselot/mister-frise.git
5. A ce stade, vous allez importer le code source du projet, dont les articles
6. Ouvrir la palette de commandes à nouveau et taper cette fois "Git: Create Branch" et donnez lui le nom de votre article au format "train case" (c-est-a-dire-comme-ca). Par exemple : les-civilisations-anciennes
7. Vérifier dans le coin inférieur gauche de VSCode, dans la partie bleue, que vous êtes bien sur la branche que vous venez de créer (le nom y figure). Si vous êtes sur master, cliquez dessus et sélectionnez votre branche dans les propositions qui apparaissent à l'écran.
8. Ouvrir la palette de commandes et taper "Git: Checkout to" et sélectionner votre branche.
9. Créez votre article dans le dossier "articles" à la racine du projet (cliquez sur les petits fichiers en haut à gauche de VSCode)
10. Dans l'onglet Source Control (le 3eme en partant du haut, à gauche, le genre de Y avec des petits ronds aux extrémités) vous avez les modifications que vous avez effectué qui s'affichent. Si c'est bien ce que vous avez modifié, vous pouvez clic droit dessus et faire "stage", puis cliquer sur la petite coche (un check)