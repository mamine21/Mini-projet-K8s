Voici les réponses type oral (celles qu’un prof attend généralement). Tu peux t’en servir pour réviser ou t’entraîner à les dire à voix haute.

🎤 🔹 Niveau 1 — Bases
1. À quoi sert un Deployment ?

Un Deployment sert à gérer la création et la mise à jour des Pods.
Il permet de définir combien de réplicas on veut, et assure que le nombre de Pods souhaité est toujours respecté (auto-restart si un Pod tombe).

2. Différence entre Pod et Service

Un Pod est une instance d’un ou plusieurs conteneurs.
Un Service est un point d’accès stable qui permet de communiquer avec les Pods, même si leurs IP changent.

3. Pourquoi ClusterIP pour MySQL ?

Parce que MySQL ne doit pas être accessible depuis l’extérieur du cluster.
ClusterIP permet uniquement un accès interne entre les Pods.

🎤 🔹 Niveau 2 — Ton projet
4. Comment WordPress trouve MySQL ?

WordPress utilise le nom du Service Kubernetes (svc-mysql).
Kubernetes fournit un DNS interne qui résout automatiquement ce nom vers l’IP du Pod MySQL.

5. Pourquoi NodePort pour WordPress ?

Parce que WordPress doit être accessible depuis l’extérieur du cluster (navigateur).
NodePort expose le service sur un port du node (ex: 30080).

6. Si on supprime le Pod MySQL ?

Le Service reste, mais il n’a plus de backend.
WordPress perd la connexion à la base de données et le site ne fonctionne plus.

🎤 🔹 Niveau 3 — Stockage
7. Différence PV et PVC
PV (PersistentVolume) : stockage physique disponible dans le cluster
PVC (PersistentVolumeClaim) : demande de stockage faite par un Pod

Le PVC “réserve” un PV.

8. Pourquoi MySQL a besoin d’un volume ?

Pour stocker les données de la base de façon persistante.
Sans volume, toutes les données seraient perdues si le Pod redémarre.

9. emptyDir vs PV
emptyDir : données supprimées quand le Pod s’arrête
PV : données conservées même si le Pod est recréé
🎤 🔹 Niveau 4 — Pièges
10. Pod peut communiquer sans Service ?

Oui techniquement (via IP directe), mais ce n’est pas recommandé car :

IP change souvent
pas stable
pas scalable
11. Pourquoi les labels sont indispensables ?

Ils permettent aux Services de sélectionner les bons Pods.
Sans labels, Kubernetes ne sait pas à qui envoyer le trafic.

12. Si selector ne correspond à aucun label ?

Le Service n’a aucun Pod cible → il ne route aucun trafic → service inutilisable.

🎯 Bonus
13. Ton architecture en 30 secondes

J’ai un cluster Kubernetes avec deux applications : WordPress et MySQL.
WordPress est exposé via un Service NodePort pour être accessible depuis l’extérieur.
Il communique avec MySQL via un Service ClusterIP interne.
MySQL stocke ses données dans un volume persistant via un PVC lié à un PV.
Les Deployments gèrent les Pods et assurent leur redémarrage automatique en cas de problème.

🚀 Si tu veux aller plus loin

Je peux maintenant :

te faire un vrai oral simulé (je joue le prof)
ou te donner des questions pièges niveau examen avancé
ou corriger ton projet comme un prof (note + remarques)

Dis-moi 👍