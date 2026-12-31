## Git

Git est un système de gestion de versions distribué qui conserve l'historique des modifications d'un projet.

La commande git init crée un nouveau dépôt Git dans le dossier courant.

La commande git clone URL copie un dépôt distant, avec son historique, sur votre machine.

La commande git add FICHIER place les modifications dans l'index, la zone de préparation du prochain commit.

La commande git commit -m "message" enregistre dans l'historique les modifications placées dans l'index.

La commande git status affiche la branche courante et les fichiers modifiés, indexés ou non suivis.

La commande git log affiche l'historique des commits, et git log --oneline le résume à une ligne par commit.

La commande git switch -c NOM crée une branche et s'y place.

La commande git merge BRANCHE intègre les changements de la branche indiquée dans la branche courante.

La commande git push envoie les commits locaux vers le dépôt distant.

La commande git pull récupère les commits du dépôt distant et les intègre à la branche courante.

La commande git fetch télécharge les nouveautés du dépôt distant sans modifier vos branches locales.

La commande git revert COMMIT crée un nouveau commit qui annule le commit indiqué, sans réécrire l'historique.

La commande git stash met de côté les modifications non commitées, et git stash pop les restaure.

Le fichier .gitignore liste les fichiers et dossiers non suivis que Git doit ignorer.

## Docker

Docker est une plateforme qui exécute des applications dans des conteneurs isolés, avec leurs dépendances.

Une image Docker est un modèle en lecture seule, composé de couches, à partir duquel on crée des conteneurs.

Un conteneur est une instance d'une image, un processus isolé qui partage le noyau de la machine hôte.

Un Dockerfile est un fichier texte qui contient les instructions pour construire une image.

La commande docker build -t NOM . construit une image à partir du Dockerfile du dossier courant et la nomme.

La commande docker run IMAGE crée et démarre un nouveau conteneur à partir d'une image.

L'option -p HOTE:CONTENEUR de docker run publie un port du conteneur sur un port de la machine hôte.

La commande docker ps liste les conteneurs en cours d'exécution, et docker ps -a inclut les conteneurs arrêtés.

La commande docker logs NOM affiche les journaux d'un conteneur, et l'option -f les suit en direct.

La commande docker exec -it NOM sh ouvre un terminal interactif dans un conteneur en cours d'exécution.

La commande docker stop NOM arrête un conteneur, et docker rm NOM le supprime.

Un volume Docker conserve les données en dehors du conteneur, pour qu'elles survivent à sa suppression.

Docker Compose décrit une application à plusieurs conteneurs dans un fichier YAML, et docker compose up -d la démarre en arrière-plan.

Le fichier .dockerignore exclut des fichiers du contexte de construction, ce qui accélère le build et évite de copier des secrets.

## FastAPI

FastAPI est un framework web Python pour créer des API, fondé sur les annotations de type, Starlette et Pydantic.

FastAPI s'installe avec la commande pip install "fastapi[standard]".

La commande fastapi dev main.py lance le serveur de développement avec rechargement automatique.

Uvicorn est un serveur ASGI qui peut exécuter une application FastAPI, par exemple avec uvicorn main:app.

Dans FastAPI, le décorateur @app.get("/chemin") déclare une route qui répond aux requêtes GET.

Un paramètre de chemin s'écrit entre accolades, comme /items/{item_id}, et la fonction le reçoit sous le même nom.

Un argument de fonction simple absent du chemin est interprété par FastAPI comme un paramètre de requête.

Le corps d'une requête se déclare avec une classe héritant de BaseModel de Pydantic, qui valide les données.

FastAPI répond avec le code 422 lorsque les données d'une requête ne passent pas la validation.

FastAPI génère automatiquement une documentation interactive Swagger UI sur /docs et ReDoc sur /redoc.

Dans FastAPI, raise HTTPException(status_code=404, detail="...") renvoie une erreur HTTP au client.

La fonction Depends de FastAPI injecte des dépendances, par exemple une session de base de données, dans les routes.
