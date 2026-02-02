# Évaluation Git & GitHub
Projet réalisé dans le cadre d'une évaluation Git & GitHub pour débutant

# git-github-evaluation
Exam Git/GitHub 

Ici je vais écrire toutes les commandes que j'ai apprise aujourd'hui.

1) git init
Pour initialiser le depot git.
Initialise un nouveau dépôt Git dans le dossier courant.

2) git add .
Pour ajouter tous les fichiers.
Ajoute **tous** les fichiers modifiés.

3) git add "nom du fichier"
Pour ajouter un seul fichier.
Ajoute **un fichier spécifique**.

4) git commit -m "Premier commit"
Crée un commit avec un message.

5) git commit -am "Message"
Pour commit les modifications ajoutées.
Ajoute **et** commit en une seule commande (uniquement pour les fichiers déjà suivis).

6) git status
Pour regarder l'état de son projet.
Affiche les fichiers modifiés, suivis, non suivis.

7) git log
Pour afficher tous les commits en hach.
Affiche l’historique complet des commits. 

8) git log --oneline
Pour afficher le dernier commit. 
Affiche un historique condensé (1 ligne par commit).

9) git log --all
Affiche un historique condensé (1 ligne par commit).

10) git config --list 
Pour identifier l'auteur des commits.
Affiche la configuration (nom, email, etc.).

11) git rm nom du fichier
Pour supprimer un fichier.
Supprime un fichier **et** prépare la suppression pour le commit.

12) git branch nom_branche
Pour créer une nouvelle branche.

13) git checkout -b nom_branche
        switch -c
Pour creer et changer de branche.
Crée **et** se déplace sur la branche.

14) git branch -d nom_branche
Pour supprimer une branche.
Supprime une branche locale.

15) git reset --hard id_du_commit
Replace le projet **et l’historique** au commit donné (dangereux).

16) git checkout hash_du_commit
Pour revenir à une version précédente.
Permet de naviguer dans l’historique sans modifier la branche.

17) git remote add origin
Associe le dépôt local à GitHub.

18) git branch -M main
Renomme la branche actuelle en `main`.

19) git push --set-upstream origin nom_branche
                -u
Pour pousser sa branche.
Envoie la branche sur GitHub et définit la branche distante par défaut.
  (équivalent : `git push -u origin nom_branche`)

20) Il faut toujours faire un pull request pour que le chef compare et valide.
 Toujours faire une **Pull Request** pour que le responsable valide et fusionne la branche.

