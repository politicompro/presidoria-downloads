# Presidoria — jeu de cartes gratuit pour Windows

Site officiel et point d'entrée : https://presidoria.fr/telecharger/

Ce dépôt sert uniquement à distribuer les versions compilées et leurs documents. Le code source propriétaire de Presidoria n'y est pas publié. Sur GitHub Releases, choisissez le fichier **Presidoria_win64_VERSION.zip**, et non les archives automatiques «Source code», qui contiennent uniquement les documents de ce dépôt.

## Télécharger et installer

1. Partir de la page officielle ; relever la version, le nom exact, la taille et le SHA-256 annoncés.
2. Télécharger le ZIP Windows associé, hébergé sur GitHub Releases. Vérifier son empreinte dans PowerShell avec `Get-FileHash -LiteralPath 'CHEMIN_DU_ZIP' -Algorithm SHA256` et comparer les64caractères.
3. Si l'empreinte diffère ou si le fichier est retiré, ne pas l'exécuter ; consulter la page officielle ou contacter l'assistance.
4. Extraire **tout** le ZIP dans un dossier personnel accessible en écriture. Lancer `Presidoria.exe` depuis ce dossier, avec le PCK et les notices à côté. Ne pas lancer le jeu dans le ZIP.
5. Ne désactiver aucune protection Windows. La configuration minimale et les informations de signature figurent sur la page de la version effectivement approuvée ; aucune compatibilité universelle n'est promise ici.

## Jouer hors ligne ou avec un compte

Le mode hors ligne fonctionne sans compte. Les fichiers restent sur votre ordinateur. Le mode connecté gratuit demande une adresse confirmée, la déclaration d'au moins15ans et l'acceptation des CGU. Une vérification de sécurité s'ouvre dans le navigateur ; revenez ensuite dans le jeu. Ouvrez le dernier e-mail de confirmation, confirmez l'adresse, puis connectez-vous dans Presidoria.

Les données connectées et hors ligne sont séparées. Les pièces/cartes locales ne sont pas importées automatiquement sur le serveur. Les boosters utilisent les pièces gagnées ; **aucun achat en argent réel** n'est proposé dans cette version. En cas de maintenance, le mode hors ligne reste disponible.

Pour un mot de passe oublié : utiliser la récupération dans le jeu, ouvrir le nouveau lien et définir un mot de passe privé de12à128caractères. Ne partager aucun lien, code ou mot de passe. Attendre lorsqu'une limite est atteinte ; une demande interrompue ne justifie pas des renvois répétés. Après modification, revenir au jeu pour se connecter.

## Sauvegardes et mise à jour

Fermer le jeu et conserver une copie de vos fichiers locaux avant de changer de version. Les données se trouvent sous `%APPDATA%\Godot\app_userdata\Presidoria`. Préserver également l'ancre de sécurité associée ; ne pas effacer de dossier caché pour contourner un refus. Extraire la nouvelle version dans un autre dossier ; ne pas remplacer un PCK pendant l'exécution.

Retirer les fichiers d'installation ne constitue pas une demande de suppression de compte. Pour supprimer les données connectées ou contester une sanction, écrire à contact@presidoria.fr. Cela n'efface pas vos sauvegardes hors ligne.

## Crédits et droits

Ridoux Créations. Des portraits et illustrations ont été créés avec l'IA. Jeu indépendant, ludique et satirique, sans affiliation à un parti ni aux personnes représentées. Les valeurs des cartes relèvent des mécaniques du jeu, pas d'une évaluation objective des personnalités.

Licence propriétaire gratuite : voir LICENSE.md. Les notices Godot et des composants tiers fournies avec le jeu restent applicables. Captures/vidéos/streams de gameplay, y compris monétisés, autorisés sous réserve des droits de tiers. Partager le lien officiel plutôt que réhéberger l'archive.

Assistance : contact@presidoria.fr. Indiquer version, mode connecté/hors ligne et code d'erreur, sans mot de passe, lien Auth, jeton ou sauvegarde personnelle par défaut.

Après « Se déconnecter », attendre la confirmation distante. En cas de confirmation non reçue, conserver le code expurgé et contacter l’assistance ; ne pas supposer que la seule fermeture du jeu révoque une session distante.

Audio minimal rc.4 : six effets originaux approuvés et 65 chemins provisoirement silencieux. Les musiques et sons Suno/Pixabay historiques ne sont pas inclus dans ce candidat.
