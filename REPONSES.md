# Réponses

1. **Couches et cache** : `FROM`, `WORKDIR`, `COPY package*.json` et `npm ci` changent rarement, donc restent en cache. `COPY . .` et `npm run build` changent dès que le code change. On copie `package*.json` avant le reste pour ne pas refaire `npm ci` à chaque modification du code.

2. **`.dockerignore`** : sans lui, `COPY . .` copierait aussi `node_modules`, `dist`, `.git` et `.env`. Le build serait plus lourd et les modules de ma machine pourraient écraser ceux du conteneur. Avec le multi-étapes, ces fichiers restent dans l'étape de build car l'image finale ne récupère que `dist`. Dans une image à une seule étape, le `.env` et ses secrets seraient publiés avec l'image.

3. **Image et conteneur** : l'image est un modèle figé, le conteneur est une instance lancée à partir de cette image. Un conteneur arrêté existe toujours (`docker ps -a`) et peut être relancé, sauf avec `--rm` qui le supprime à l'arrêt.

4. **`npm ci` et `npm install`** : `npm ci` installe exactement les versions de `package-lock.json` et échoue s'il ne correspond pas à `package.json`. `package.json` seul donne des plages (`^12.0.1`), donc deux installations peuvent donner des versions différentes.

5. **La taille** : une image lourde est plus longue à envoyer sur GHCR et à télécharger par Render, donc le déploiement est plus lent. Elle contient aussi plus de paquets inutiles, donc plus de failles possibles. Chez moi, l'image passe de 647 Mo à 407 Mo avec le multi-étapes (93 Mo compressée).

6. **`localhost`** : dans un conteneur, `localhost` désigne le conteneur lui-même, et Postgres n'y tourne pas. En local, ça marche car le port 5432 est publié sur ma machine. Dans le conteneur, il faut utiliser `db:5432`, le nom du conteneur Postgres sur le réseau `excuses-net`.

# Réponses séance 2

1. **`checkout` et `setup-node`** : `checkout` copie le code du dépôt sur le runner, qui démarre vide. Sans lui, `npm ci` ne trouve pas `package.json` ni `package-lock.json`. `setup-node` installe la version de Node demandée et l'ajoute au `PATH`. Sans lui, on utiliserait la version déjà présente sur le runner, qui peut être différente de la 24.

2. **`sha-…` et `latest`** : `sha-…` désigne l'image d'un commit précis, alors que `latest` change à chaque publication. Avec le sha, on sait exactement ce qui tourne en production. Pour revenir en arrière, il suffit de redéployer un ancien tag, sans reconstruire l'image.

3. **`GITHUB_TOKEN` et PAT** : `GITHUB_TOKEN` est créé automatiquement pour chaque job et expire à la fin. Il est limité à ce dépôt et aux droits écrits dans `permissions`. Un PAT dure plus longtemps et peut donner accès à tous mes dépôts, donc une fuite est plus grave. La limite de `GITHUB_TOKEN` est qu'il ne marche pas en dehors du workflow ni, en général, sur d'autres dépôts.

4. **Secrets et variables** : toute personne qui a l'URL de `RENDER_DEPLOY_HOOK` peut lancer un déploiement, donc c'est un secret, masqué dans les logs. `APP_URL` est l'adresse publique du site, donc une variable suffit. Si le hook fuite, il faut le régénérer dans Render et mettre à jour le secret GitHub.

5. **CI et CD** : `test` vérifie le code avant la fusion, c'est la CI. `deploy` met la nouvelle version en production, c'est le CD. En livraison continue, l'image est prête mais quelqu'un doit lancer le déploiement. En déploiement continu, tout est automatique. Mon pipeline fait du déploiement continu, car une fusion sur `main` met le site à jour.

6. **`if: failure()`** : sur le job, il surveille les jobs `test`, `image` et `deploy` listés dans `needs`. Dans un step, il ne verrait que les échecs des étapes précédentes du même job. Sans condition sur le job, `notify-ko` serait ignoré dès qu'un job échoue, donc le step ne serait jamais lancé.

# Séance 3

## Prédictions

| Patch | Job qui va échouer | Pourquoi |
|---|---|---|
| 1. `fix: compteur de votes` | `test` | les tests unitaires et e2e vérifient qu'un vote ajoute exactement 1 |
| 2. `chore: outil de debug` | `image` | Trivy devrait trouver une faille dans la dépendance ajoutée |
| 3. `feat: client GitHub` | `security` | gitleaks devrait trouver un jeton dans le code |
| 4. `refactor: tirage aléatoire` | aucun | aucun test ne vérifie `/excuses/random` |
