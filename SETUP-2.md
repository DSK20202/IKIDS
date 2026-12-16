# Mise en place du back end CodeKids (Firebase)

Le front est déjà prêt : il suffit de brancher Firebase. Compte ~10 minutes.

## 1. Créer le projet
1. https://console.firebase.google.com → **Ajouter un projet** (Analytics inutile).
2. **Build → Firestore Database → Créer une base** (mode production, région `eur3` ou `europe-west`).

## 2. Activer l’authentification
**Build → Authentication → Sign-in method** :
- **Anonyme** → activer (les joueurs)
- **E-mail/Mot de passe** → activer (l’administrateur)

Puis onglet **Users → Ajouter un utilisateur** : crée le compte admin
(e-mail + mot de passe de ton choix).

## 3. Récupérer la config web
**Paramètres du projet (⚙️) → Vos applications → Web `</>`** → enregistre l’app,
copie l’objet `firebaseConfig`.

Dans `codekids-site-3.html`, remplace la ligne :

    window.CK_FIREBASE=null;

par (avec tes valeurs) :

    window.CK_FIREBASE={apiKey:"…",authDomain:"…",projectId:"…",appId:"…"};

## 4. Domaines autorisés
**Authentication → Settings → Domaines autorisés** : ajoute le domaine où le site
est hébergé (localhost est déjà autorisé).

## 5. Publier les règles
Dans `firestore.rules`, remplace `TON_EMAIL_ADMIN@exemple.com` par l’e-mail du compte
admin créé à l’étape 2, puis :

- **Console** : Firestore → Règles → colle le fichier → **Publier**, ou
- **CLI** (projet `ikidsga`, déjà indiqué dans `.firebaserc`) : `npm i -g firebase-tools && firebase login && firebase deploy`
  (règles + site). Pour les règles seules : `firebase deploy --only firestore`. Le site est dans `public/index.html`.

## 6. Tester
1. Ouvre le site : le classement doit se remplir après quelques secondes.
2. Ouvre la maison secrète → connexion avec l’e-mail/mot de passe admin → l’onglet admin affiche l’activité des joueurs.
3. Lance une partie en ligne sur deux appareils (code à 5 caractères).

## Collections utilisées
| Chemin | Qui lit | Qui écrit |
|---|---|---|
| `lb/{uid}` | tous les joueurs connectés | le joueur (sa ligne) ; suppression : admin |
| `data/users/{uid}/save` | le joueur | le joueur |
| `activity/{uid}` | admin | le joueur |
| `games/{code}` | joueurs connectés | joueurs de la partie |

## Notes
- Les clés `apiKey` Firebase ne sont pas secrètes : la sécurité vient des règles ci-dessus.
- Les parties terminées restent dans `games/` : supprime-les de temps en temps depuis la console (ou ajoute une politique TTL).
- Limite gratuite (Spark) : 50 000 lectures et 20 000 écritures par jour, largement suffisant pour un petit groupe.
