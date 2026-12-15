# Réponses

1. **Couches et cache** : `FROM`, `WORKDIR`, `COPY package*.json` et `npm ci` changent rarement, donc restent en cache. `COPY . .` et `npm run build` changent dès que le code change. On copie `package*.json` avant le reste pour ne pas refaire `npm ci` à chaque modification du code.

2. **`.dockerignore`** : sans lui, `COPY . .` copierait aussi `node_modules`, `dist`, `.git` et `.env`. Le build serait plus lourd et les modules de ma machine pourraient écraser ceux du conteneur. Avec le multi-étapes, ces fichiers restent dans l'étape de build car l'image finale ne récupère que `dist`. Dans une image à une seule étape, le `.env` et ses secrets seraient publiés avec l'image.

3. **Image et conteneur** : l'image est un modèle figé, le conteneur est une instance lancée à partir de cette image. Un conteneur arrêté existe toujours (`docker ps -a`) et peut être relancé, sauf avec `--rm` qui le supprime à l'arrêt.

4. **`npm ci` et `npm install`** : `npm ci` installe exactement les versions de `package-lock.json` et échoue s'il ne correspond pas à `package.json`. `package.json` seul donne des plages (`^12.0.1`), donc deux installations peuvent donner des versions différentes.

5. **La taille** : une image lourde est plus longue à envoyer sur GHCR et à télécharger par Render, donc le déploiement est plus lent. Elle contient aussi plus de paquets inutiles, donc plus de failles possibles. Chez moi, l'image passe de 647 Mo à 407 Mo avec le multi-étapes (93 Mo compressée).

6. **`localhost`** : dans un conteneur, `localhost` désigne le conteneur lui-même, et Postgres n'y tourne pas. En local, ça marche car le port 5432 est publié sur ma machine. Dans le conteneur, il faut utiliser `db:5432`, le nom du conteneur Postgres sur le réseau `excuses-net`.
