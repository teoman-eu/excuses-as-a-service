# Séance 1

1. Cache : package.json et npm ci changent rarement, le code change souvent. On copie package.json en premier pour ne pas tout réinstaller à chaque fois.

2. .dockerignore : sans lui, on copie des fichiers inutiles comme node_modules, dist ou .git. Le .env avec les mots de passe pourrait aussi se retrouver dans l'image.

3. Image et conteneur : l'image est le modèle, le conteneur est l'image qu'on a lancée. Un conteneur arrêté existe encore, sauf si on a mis --rm.

4. npm ci : il installe exactement les versions du package-lock.json. Avec package.json seul, on peut avoir des versions différentes.

5. Taille : une grosse image est plus longue à envoyer et à télécharger. La mienne est passée de 647 Mo à 407 Mo.

6. localhost : dans un conteneur, localhost c'est le conteneur lui-même. Il faut mettre db, le nom du conteneur Postgres.

# Séance 2

1. checkout et setup-node : checkout récupère mon code, sinon npm ci ne trouve pas package.json. setup-node installe la bonne version de Node. Sans lui, on aurait peut-être une autre version.

2. sha-… et latest : avec sha-… on sait quelle version est en ligne, alors que latest change tout le temps. Pour revenir en arrière, on redéploie un ancien sha-….

3. GITHUB_TOKEN et PAT : GITHUB_TOKEN est créé tout seul, marche seulement pour ce dépôt et expire à la fin du job. Un PAT dure plus longtemps et donne accès à plus de choses, donc c'est plus grave s'il fuite.

4. Secrets et variables : avec le deploy hook, n'importe qui peut lancer un déploiement, donc c'est un secret. APP_URL est juste l'adresse du site, donc une variable suffit. Si le hook fuite, il faut en générer un nouveau.

5. CI et CD : test vérifie le code, c'est la CI. deploy met le site en ligne, c'est le CD. En livraison continue, quelqu'un doit lancer le déploiement. Chez moi tout est automatique, donc c'est du déploiement continu.

6. if: failure() : sur le job, il se lance si un des autres jobs a échoué. Dans un step, il ne verrait que les erreurs de son propre job.

# Séance 3

## Prédictions

| Patch | Job qui va échouer | Pourquoi |
|---|---|---|
| 1 | test | un test vérifie qu'un vote ajoute 1 |
| 2 | image | Trivy devrait trouver une faille |
| 3 | security | gitleaks devrait trouver un jeton |
| 4 | aucun | /excuses/random n'est pas testé |

## Constats

| Patch | Job en échec | Log | Cause | Prédiction |
|---|---|---|---|---|
| 1 | test | Expected: 3, Received: 4 | excuses.service.ts ligne 35 : un vote ajoute 2 au lieu de 1 | juste |
| 2 | image | CVE-2021-44906 CRITICAL | package.json ligne 33 : minimist 1.2.5 a une faille | juste |
| 3 | security | leaks found: 1 | github.ts ligne 3 : un jeton est écrit dans le code | juste |
| 4 | aucun | erreur 42883 sur Render | /excuses/random répond 500 | juste |

Smoke test : je pense que image sera rouge et que le site ne sera pas déployé. C'est bien le cas avec le patch 4. Sans le patch, tout est vert.

## Fiche d'incident : /excuses/random ne marche plus

- Date / Auteur de la fiche : 15/12/2026, Teoman
- Commit / PR incriminé : PR n° 9, commit 22ec683
- Symptôme observé : /excuses/random répond 500, les autres routes marchent
- Job(s) en échec : aucun
- Cause racine : src/excuses/excuses.service.ts ligne 21, RAND() à la place de RANDOM(). RAND() n'existe pas dans PostgreSQL.
- Garde-fou qui aurait dû l'attraper : un smoke test
- Pourquoi il est passé : aucun test n'appelle cette route
- Correctif : retour à la version sha-06c086a, puis annulation du patch
- Action préventive : smoke test ajouté, et un test e2e à faire sur cette route

## Sous le capot

1. Tag ou SHA : un tag peut être déplacé vers du code piégé, et mon pipeline le lancerait sans que je le sache. Un SHA correspond toujours au même code.

2. Faux positif et faux négatif : un faux positif est une fausse alerte, par exemple gitleaks qui signale une clé d'exemple. Un faux négatif est un vrai problème pas détecté, par exemple une faille que Trivy ne connaît pas encore. Le faux négatif est le plus dangereux, car on croit que tout va bien.

3. Tester l'image : c'est l'image qui est en ligne, pas seulement mon code. Trivy a trouvé 22 failles dans le npm de l'image Node, alors que npm audit ne regarde que les dépendances du projet.

4. Où mettre les garde-fous : lint, tests unitaires et e2e dans test, gitleaks dans security, puis Trivy et le smoke test dans image avant de publier. Pour /excuses/random, les plus utiles sont le test e2e et le smoke test, car ils appellent vraiment la route.

5. Patchs 1 à 3 :
   - patch 1 : les tests, car le code marche mais le résultat est faux
   - patch 2 : Trivy, car le problème vient d'une dépendance et pas du code
   - patch 3 : gitleaks, car le jeton n'empêche pas le code de marcher
