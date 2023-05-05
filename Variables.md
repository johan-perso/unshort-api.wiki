## Liste des variables d'environnements

Certaines variables d'environnements peuvent être définies pour personnaliser UnshortAPI lorsque vous l'hébergez vous-même, voici la liste :

#### Base de données

* `SUPABASE_LINK`
* `SUPABASE_PUBLIC_KEY`

Ces variables doivent être remplies si vous souhaitez utiliser l'enregistrement des liens dans une base de donnée.

Pour comprendre comment les définir, lisez la page du [wiki](https://github.com/johan-perso/unshort-api/wiki/H%C3%A9berger) pour héberger UnshortAPI vous-même.

#### Vérification des liens

* `SAFE_BROWSING_KEY`

Active l'utilisation de la [Navigation sécurisée Google](https://transparencyreport.google.com/safe-browsing/overview) pour vérifier et renvoyer si les liens sont potentiellement suspects ou non.

#### Autres

* `REQUEST_TIMEOUT` | Temps en ms avant d'abandonner la vérification d'un lien | Défaut : `8000` (recommandé de ne pas définir une valeur plus haute si vous utilisez Vercel)
* `PORT` | Port à utiliser pour l'hébergement du serveur web | Défaut : `3000`