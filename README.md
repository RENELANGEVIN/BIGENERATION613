# Analyse bi-génération – aide à la décision

Outil web autonome (un seul fichier `index.html`) pour analyser un projet de transfert familial de propriété avec ajout d'un logement bi-génération : valeur marchande, prix d'entente, hypothèque, coûts d'agrandissement, chauffage, équipements, répartition des charges, équité entre enfants et projection dans le temps.

## Confidentialité

- **La page ne contient aucune donnée.** Elle peut être publiée sur GitHub Pages sans risque.
- Les données vivent dans un fichier JSON que vous enregistrez vous-même (Dropbox, OneDrive, etc.).
- Le fichier peut être **chiffré (AES-256-GCM, clé dérivée PBKDF2)** avec un mot de passe. Sans le mot de passe, il est illisible.
- Aucun appel réseau : rien n'est envoyé sur Internet.
- Le `.gitignore` exclut tous les fichiers `.json` pour éviter de publier les données par erreur.

## Mise en ligne sur GitHub Pages

1. Créer un dépôt (public ou privé) et y déposer seulement `index.html`, `README.md` et `.gitignore`.
2. Dans le dépôt : **Settings → Pages → Branch : main / root → Save**.
3. L'outil est accessible à `https://<utilisateur>.github.io/<depot>/`.

## Utilisation

1. Onglet **Données → Ouvrir un fichier…** pour charger votre JSON (entrer d'abord le mot de passe s'il est chiffré).
2. Compléter les onglets ; les résultats se recalculent en direct.
3. **Enregistrer le fichier** (avec ou sans mot de passe) et le déposer dans Dropbox.
4. Sur cellulaire : **Partager** permet d'envoyer directement le fichier vers l'application Dropbox. Pour rouvrir, **Ouvrir un fichier…** donne accès à Dropbox via le sélecteur de fichiers.

## Avertissement

Outil d'aide à la réflexion seulement. Les aspects fiscaux et juridiques doivent être validés par un notaire et un fiscaliste.
