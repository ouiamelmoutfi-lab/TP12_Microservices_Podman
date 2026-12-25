# Lab 12 — Microservices Spring Boot avec Podman

Copie de consultation du [projet publié](https://github.com/KOSYSH/microservices-lab). Les captures proviennent de la démonstration de ce projet.

## Projet et services

**Figure 01 — Outils et dossier du projet dans VS Code.** Java 17, Maven et Podman sont disponibles. Le projet regroupe trois services indépendants.

![Outils et dossier du projet dans VS Code](captures/01-outils.png)

**Figure 02 — Classe principale du service utilisateurs.** Cette classe démarre le service utilisateurs.

![Classe principale du service utilisateurs](captures/02-user-main.png)

**Figure 03 — Modèle User.** Chaque utilisateur possède un identifiant, un nom et une adresse e-mail.

![Modèle User](captures/03-user-modele.png)

**Figure 04 — Contrôleur des utilisateurs.** Le service expose les opérations de lecture et de création sur /api/users.

![Contrôleur des utilisateurs](captures/04-user-controleur.png)

**Figure 05 — Configuration du service utilisateurs.** Le service écoute sur le port 8081.

![Configuration du service utilisateurs](captures/05-user-config.png)

**Figure 06 — Dockerfile du service utilisateurs.** L’image Java 17 embarque le JAR et déclare le port 8081.

![Dockerfile du service utilisateurs](captures/06-user-dockerfile.png)

**Figure 07 — Classe principale du service produits.** Cette classe démarre le service produits.

![Classe principale du service produits](captures/07-product-main.png)

**Figure 08 — Modèle Product.** Chaque produit possède un identifiant, un nom et un prix.

![Modèle Product](captures/08-product-modele.png)

**Figure 09 — Contrôleur des produits.** Le service expose les opérations de lecture et de création sur /api/products.

![Contrôleur des produits](captures/09-product-controleur.png)

**Figure 10 — Configuration du service produits.** Le service écoute sur le port 8082.

![Configuration du service produits](captures/10-product-config.png)

**Figure 11 — Dockerfile du service produits.** L’image contient le JAR et déclare le port 8082.

![Dockerfile du service produits](captures/11-product-dockerfile.png)

**Figure 12 — Classe principale du service commandes.** Le service configure RestTemplate pour appeler les autres services.

![Classe principale du service commandes](captures/12-order-main.png)

**Figure 13 — Modèle Order.** Une commande associe un utilisateur, un produit et une date de création.

![Modèle Order](captures/13-order-modele.png)

**Figure 14 — Contrôleur des commandes.** Le contrôleur vérifie l’utilisateur et le produit avant de créer la commande.

![Contrôleur des commandes](captures/14-order-controleur.png)

**Figure 15 — Configuration du service commandes.** Le service écoute sur le port 8083. Les adresses des autres services sont configurables.

![Configuration du service commandes](captures/15-order-config.png)

**Figure 16 — Dockerfile du service commandes.** L’image contient le JAR et déclare le port 8083.

![Dockerfile du service commandes](captures/16-order-dockerfile.png)

## Construction des images

**Figure 17 — Compilation du service utilisateurs.** La compilation Maven génère le JAR exécutable du service utilisateurs.

![Compilation du service utilisateurs](captures/17-maven-user.png)

**Figure 18 — Construction de l’image utilisateurs.** Podman ajoute le JAR à l’image user-service:1.0.

![Construction de l’image utilisateurs](captures/18-image-user.png)

**Figure 19 — Compilation du service produits.** La compilation Maven génère le JAR exécutable du service produits.

![Compilation du service produits](captures/19-maven-product.png)

**Figure 20 — Construction de l’image produits.** Podman crée l’image product-service:1.0.

![Construction de l’image produits](captures/20-image-product.png)

**Figure 21 — Compilation du service commandes.** La compilation Maven génère le JAR exécutable du service commandes.

![Compilation du service commandes](captures/21-maven-order.png)

**Figure 22 — Construction de l’image commandes.** Podman crée l’image order-service:1.0.

![Construction de l’image commandes](captures/22-image-order.png)

**Figure 23 — Les trois images locales.** Les trois images portent le tag 1.0.

![Les trois images locales](captures/23-images.png)

## Premier lancement

**Figure 24 — Lancement du service utilisateurs.** Le port 8081 est publié en local.

![Lancement du service utilisateurs](captures/24-run-user.png)

**Figure 25 — Lancement du service produits.** Le port 8082 est publié en local.

![Lancement du service produits](captures/25-run-product.png)

**Figure 26 — Lancement du service commandes.** Le port 8083 est publié en local.

![Lancement du service commandes](captures/26-run-order.png)

**Figure 27 — État des trois conteneurs.** L’état affiché par Podman confirme que les trois services sont actifs.

![État des trois conteneurs](captures/27-conteneurs.png)

**Figure 28 — Requêtes HTTP initiales.** Les trois routes renvoient des listes vides avant la création des données.

![Requêtes HTTP initiales](captures/28-premiers-tests.png)

## Réseau dédié

**Figure 29 — Création du réseau des microservices.** Le réseau microservices-net permet aux conteneurs de communiquer par nom.

![Création du réseau des microservices](captures/29-reseau.png)

**Figure 30 — Arrêt des premiers conteneurs.** Les services sont arrêtés avant leur changement de réseau.

![Arrêt des premiers conteneurs](captures/30-stop.png)

**Figure 31 — Suppression des premiers conteneurs.** Les conteneurs sont supprimés avant d’être recréés sur le réseau dédié.

![Suppression des premiers conteneurs](captures/31-rm.png)

**Figure 32 — Service utilisateurs sur le réseau dédié.** Le service utilisateurs rejoint microservices-net.

![Service utilisateurs sur le réseau dédié](captures/32-net-user.png)

**Figure 33 — Service produits sur le réseau dédié.** Le service produits rejoint le même réseau.

![Service produits sur le réseau dédié](captures/33-net-product.png)

**Figure 34 — Service commandes sur le réseau dédié.** Le service commandes reçoit les noms des deux conteneurs dans ses variables d’environnement.

![Service commandes sur le réseau dédié](captures/34-net-order.png)

**Figure 35 — Inspection du réseau dédié.** L’état affiché par Podman confirme que les trois conteneurs partagent le réseau.

![Inspection du réseau dédié](captures/35-network-inspect.png)

**Figure 36 — Adresses des services.** Les variables pointent vers les conteneurs utilisateurs et produits.

![Adresses des services](captures/36-env.png)

## Vérification des échanges

**Figure 37 — Création d’un utilisateur.** L’API enregistre Jean Dupont et renvoie son identifiant.

![Création d’un utilisateur](captures/37-post-user.png)

**Figure 38 — Création d’un produit.** L’API enregistre l’ordinateur portable et son prix.

![Création d’un produit](captures/38-post-product.png)

**Figure 39 — Création d’une commande.** Le service commandes confirme l’utilisateur et le produit avant d’enregistrer la commande.

![Création d’une commande](captures/39-post-order.png)

**Figure 40 — Liste des utilisateurs dans Chrome.** L’utilisateur créé est visible dans le navigateur.

![Liste des utilisateurs dans Chrome](captures/40-users.png)

**Figure 41 — Liste des produits dans Chrome.** Le produit créé est visible dans le navigateur.

![Liste des produits dans Chrome](captures/41-products.png)

**Figure 42 — Liste des commandes dans Chrome.** La commande contient les deux identifiants et sa date de création.

![Liste des commandes dans Chrome](captures/42-orders.png)

**Figure 43 — Logs du service commandes.** On retrouve dans les journaux le démarrage de Spring Boot et le traitement des requêtes.

![Logs du service commandes](captures/43-logs.png)
