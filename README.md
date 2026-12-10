# Ma TV — mises à jour

Dépôt public utilisé par l'appli **Ma TV** (Android TV) pour se mettre à jour toute seule.

- `version.json` : numéro de la dernière version, adresse du fichier et empreinte SHA-256.
- `MaTV.apk` : l'appli signée.

La TV lit `https://raw.githubusercontent.com/ribouboureima7-bit/ma-tv/main/version.json`, télécharge `MaTV.apk`,
vérifie l'empreinte, le nom du paquet (`ci.ribou.matv`) et la signature, puis l'installe.
Une appli signée avec une autre clé est refusée par Android : personne d'autre ne peut publier une fausse mise à jour.

Ce dépôt ne contient **ni la clé de signature, ni aucune clé ou mot de passe**.
