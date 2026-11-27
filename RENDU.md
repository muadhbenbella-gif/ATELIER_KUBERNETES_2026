# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Ben Bella Muadh
**Groupe :** RS1 ING2

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il y a 3 nœuds, tous en Ready. `k3d-lab-server-0` a le rôle control-plane, c'est lui qui gère le cluster (API server, scheduler...). Les deux autres, `k3d-lab-agent-0` et `k3d-lab-agent-1`, sont les workers, ce sont eux qui font tourner les pods.
   > Même sur un cluster "vide" il y a déjà des pods dans le namespace kube-system : coredns, traefik, metrics-server, local-path-provisioner, svclb-traefik et deux jobs helm-install qui sont en Completed.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > On voit 4 conteneurs : les 3 nœuds (image rancher/k3s) et `k3d-lab-serverlb` qui est le load balancer. Donc avec k3d un nœud c'est juste un conteneur Docker qui fait tourner k3s, ça permet de simuler plusieurs machines sur une seule.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment `web`, qui crée un ReplicaSet (`web-68d995574f`), qui lui crée le pod (`web-68d995574f-frwgf`). Le service `web` vient du `kubectl expose`, pas du create.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > L'ancien pod est passé en Terminating et un nouveau pod est apparu direct avec un autre nom (`web-68d995574f-fjs7f`), il était en Running en quelques secondes. C'est le ReplicaSet qui doit garder 1 pod en vie, il voit qu'il en manque un donc il le recrée (boucle de réconciliation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, on est retombé sur "Welcome to nginx!". Le système de fichiers du conteneur est éphémère, le nouveau pod repart de l'image nginx de base donc la modif faite avec exec est perdue.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Parce que le port-forward s'accroche à un seul pod même si on vise le service. Quand ce pod est supprimé le tunnel n'a plus de cible et il plante (on le voit dans /tmp/web.log), il faut le relancer.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` c'est impératif, on donne un ordre et ça plante si la ressource existe déjà. `apply` c'est déclaratif, on décrit l'état qu'on veut dans un YAML et Kubernetes fait seulement les changements nécessaires. On peut le relancer plusieurs fois et les fichiers sont versionnés dans Git. Par exemple quand j'ai modifié la ConfigMap, apply a mis "configured" pour elle et "unchanged" pour le reste.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il sert à dire vers quels pods le service envoie le trafic, ici tous ceux qui ont le label `app: site`. Si ça ne correspond à aucun pod, le service n'a pas d'endpoints et les requêtes n'arrivent nulle part, même si les pods tournent.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE    IP          NODE               NOMINATED NODE   READINESS GATES
   site-8ff86d7cd-57dv2   1/1     Running   0          10s    10.42.2.5   k3d-lab-server-0   <none>           <none>
   site-8ff86d7cd-gtpxt   1/1     Running   0          3m1s   10.42.1.7   k3d-lab-agent-1    <none>           <none>
   site-8ff86d7cd-mffp6   1/1     Running   0          10s    10.42.0.8   k3d-lab-agent-0    <none>           <none>
   ```
   > Il y a un pod sur chaque nœud, le scheduler les a répartis.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod était en ErrImagePull puis ImagePullBackOff. J'ai trouvé la cause avec `kubectl describe pod site-57757bc78f-mkfcz` dans la partie Events : `docker.io/library/nginx:9.99: not found`, le tag n'existe pas. J'ai ensuite fait `kubectl rollout undo` et `kubectl diff -f k8s/site/` ne renvoyait plus rien.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui il marchait toujours. Avec le rolling update, Kubernetes attend que le nouveau pod soit prêt avant de supprimer un ancien. Comme le pod en 9.99 n'a jamais démarré, les 3 anciens pods en 1.28 sont restés et ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://expert-space-couscous-7v644x4xjj6vcx4jq-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, avec `kubectl get deploy mario -o yaml` on retrouve le deployment créé dans Portainer, c'est le même type d'objet que ceux faits en ligne de commande. Les deux passent par l'API Server du control plane. Portainer tourne dans le cluster avec un compte de service qui a les droits.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > - A : j'ai complété l'Ingress (service `site`, port 80), le site répond sur le port 8081 via Traefik. Contrairement au port-forward ça ne casse pas quand on supprime des pods.
    > - B : j'ai ajouté une readinessProbe HTTP sur `/` et des requests/limits (50m/100m CPU, 32Mi/64Mi). Avec la probe, le trafic va seulement vers les pods prêts. Si on met `/nope` les pods restent en 0/1 et ne reçoivent rien.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
