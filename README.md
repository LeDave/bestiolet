# Bestiolet

Jeu de cartes de combat de bestioles (12 créatures originales dessinées en SVG), jouable sur téléphone.

- **Contre l'ordinateur** ou **en ligne avec un ami**.
- Decks de 20 cartes tirés au hasard à chaque partie, revanche en un toucher.
- Installable sur l'écran d'accueil (Chrome : menu ⋮ → « Ajouter à l'écran d'accueil »).

Jouer : https://ledave.github.io/bestiolet/

## En ligne

Projet Firebase dédié (`bestiolet-8f86e`) : comptes e-mail/mot de passe créés par l'organisateur, et parties à code (façon Among Us).

- Seuls les comptes listés dans `members` (Realtime Database) peuvent jouer. Règles : `database.rules.json`.
- Ajouter un joueur : Authentication → Users → Add user, puis dans Realtime Database → Données, ajouter `members/<UID du joueur> : true`.
- Retirer un joueur : désactiver son compte (Authentication → Users), ou supprimer sa ligne dans `members`.
- Une partie : « Créer une partie » donne un code (ex. `LOUP-7K`) et un lien `…/bestiolet/#c=LOUP7K` à partager.
