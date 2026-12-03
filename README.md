# Après-midi de Noël — appli des 3e

Appli web pour gérer l'après-midi de Noël des 3e. Elle fonctionne sur iPad, téléphone et ordinateur, et s'installe sur l'écran d'accueil comme une appli.

- **Inscriptions sur tablette.** Les élèves cherchent leur nom dans la liste et choisissent une activité : bricolage (15 places et 10 en liste d'attente), EHPAD (20), goûter (15), reporter photo (10) ou Défis de Noël (équipes de 4 à 6, 25 équipes au plus).
- **Espace enseignant** (code `1225`) : inscriptions, élèves non inscrits, planning des défis, fiches équipes, résultats, réglages.
- **Espace référents d'ateliers** (code `2512`) : minuteur de la période, qui passe au rouge 2 minutes avant la fin, et classement des équipes en les touchant dans l'ordre d'arrivée.

Le site est hébergé gratuitement sur **GitHub Pages**. Les données (inscriptions, classements, liste des élèves) sont dans **Firebase**, le service gratuit de Google, pour que toutes les tablettes voient les mêmes informations en direct.

Prévoir environ 20 minutes pour la mise en place.

---

## 1. Créer le projet Firebase

1. Va sur <https://console.firebase.google.com> avec un compte Google, puis **Créer un projet**, par exemple `noel-3e`. Google Analytics n'est pas utile.
2. Dans le menu **Créer › Firestore Database**, clique sur **Créer une base de données**.
   - Emplacement : **europe-west9 (Paris)**, ou `eur3 (Europe)`.
   - Mode : **production**.
3. Dans le menu **Créer › Authentication**, clique sur **Commencer**, puis active **Anonyme** (onglet « Mode de connexion »). L'appli se connecte ainsi toute seule : personne n'a d'identifiant à saisir.

## 2. Coller les règles d'accès

Dans Firebase, va dans **Firestore Database › Règles**, colle tout le contenu du fichier `firestore.rules`, puis clique sur **Publier**.

## 3. Relier l'appli à ton projet

1. Dans Firebase, ouvre la **roue dentée › Paramètres du projet**. Dans la partie **Vos applications**, clique sur l'icône **Web `</>`**, donne un nom, puis **Enregistrer l'application**. Pas besoin de Firebase Hosting.
2. Copie les valeurs de `firebaseConfig` (`apiKey`, `authDomain`, `projectId`, etc.) dans le fichier **`firebase-config.js`**.

## 4. Mettre en ligne sur GitHub Pages

1. Sur <https://github.com>, clique sur **New repository**, par exemple `noel-3e`.
2. **Add file › Upload files** : glisse tous les fichiers et le dossier `icons` (`index.html`, `firebase-config.js`, `manifest.json`, `sw.js`, `.nojekyll`, `icons/`), puis **Commit changes**. Inutile d'envoyer `firestore.rules` et ce guide.
3. Dans **Settings › Pages**, choisis **Source : Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Au bout d'une à deux minutes, l'adresse s'affiche, du type `https://ton-identifiant.github.io/noel-3e/`.
5. De retour dans Firebase, va dans **Authentication › Paramètres › Domaines autorisés** et ajoute `ton-identifiant.github.io`.

## 5. Premier lancement

1. Ouvre l'adresse.
2. En bas de la page, ouvre **Espace enseignant** (code `1225`), puis **Réglages**. Dans Excel, copie les colonnes **Nom, Prénom, Classe** de la liste des 3e, colle-les dans le champ prévu, puis **Enregistrer**.
3. L'onglet **Installer l'appli** affiche un QR code de l'adresse et la marche à suivre pour les iPads, les référents et les ordinateurs.

### Sur chaque iPad

1. Ouvre l'adresse dans Safari.
2. Touche **Partager**, puis **Sur l'écran d'accueil**. L'icône « Noël 3e » apparaît et l'appli s'ouvre en plein écran.
3. Pour que les élèves ne puissent pas sortir de l'appli : **Réglages › Accessibilité › Accès guidé**, active-le avec un code, puis fais un triple-clic sur le bouton latéral une fois dans l'appli.

---

## Modifier les codes ou les horaires

Tout se trouve au début du script, dans `index.html` :

| Élément | Ligne à chercher |
|---|---|
| Codes enseignant et référents | `const PIN='1225',PIN_REF='2512'` |
| Date de l'événement | `const JOUR=[2026,11,18]` (le mois commence à 0 : 11 = décembre) |
| Début des 5 périodes | `const START=[850,870,890,910,930]` (en minutes depuis minuit : 850 = 14h10) |
| Activités et places | `const ACTS=[…]` |
| Ateliers et salles | `const AT=[…]` |

Après une modification, renvoie `index.html` sur GitHub. Les appareils chargent la nouvelle version à la prochaine ouverture.

**Attention : sans connexion, toute personne qui a le lien peut ouvrir l'appli**, voir les noms des élèves inscrits et modifier les données. Les codes 1225 et 2512 sont visibles dans le code du site : ils gardent seulement les élèves hors des espaces enseignant et référents sur la tablette. Pour limiter les risques :
- ne diffuse le lien qu'aux tablettes et aux référents (pas sur l'ENT ni par mail aux familles) ;
- si GitHub te le propose, garde le dépôt **privé** ;
- efface les données juste après l'événement (voir plus bas).

## Données personnelles (RGPD)

- La liste des élèves n'est **pas** dans le dépôt GitHub. Elle est seulement dans Firebase, lisible à travers l'appli par quiconque a le lien.
- Choisis un emplacement en Europe pour la base (étape 1).
- Fais valider l'usage par ton chef d'établissement ou par le délégué à la protection des données.
- **Après l'événement**, supprime les données : dans Firebase, ouvre **Firestore Database › Données**, puis supprime les collections `inscriptions`, `classements`, `orga` et `verrous`. Tu peux aussi supprimer tout le projet.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli (pages élèves, enseignant et référents) |
| `firebase-config.js` | Les identifiants de ton projet Firebase, à remplir |
| `firestore.rules` | Les règles d'accès à coller dans Firebase |
| `manifest.json`, `sw.js`, `icons/` | Ce qui permet d'installer l'appli (icône, plein écran) |
| `.nojekyll` | Fait servir les fichiers tels quels par GitHub Pages |
