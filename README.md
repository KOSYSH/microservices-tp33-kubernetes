# TP 33 · Déploiement de Spring Boot sur Kubernetes

[Consignes du professeur](https://mliaedu.toubkalit.com/student/courses/7/labs/280)

## Image de l’application

![Construction de l’application et de son image](captures/01-image-podman.png)

Maven construit le JAR Java 17 de `demo-k8s`. Podman construit l’image `demo-k8s:1.0.0` à partir du Dockerfile.

## Déploiement Kubernetes

![Déploiement et état des pods et du service](captures/02-deploiement.png)

L’image locale est chargée dans le cluster kind `tp33`, démarré avec Podman. Les manifests créent deux pods dans `lab-k8s` et publient le service NodePort sur `30080`. Les sondes utilisent `/api/hello`, comme le permettent les consignes.

## Test de l’API

![Réponse JSON de l’application déployée](captures/03-reponse-api.png)

L’appel depuis la machine hôte sur `localhost:30080/api/hello` retourne le message attendu avec `status=OK`. Les deux pods sont prêts et les journaux confirment que Spring Boot écoute sur le port 8080.

## Nettoyage

![Suppression des ressources du TP](captures/04-nettoyage.png)

Le Service, le Deployment, le namespace et le cluster dédié ont été supprimés après le test.
