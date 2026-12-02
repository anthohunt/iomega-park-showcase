# Parc Iomega

**Des PC d'école réutilisés, gérés comme un petit cloud privé, où des agents de code IA produisent du contenu de réalité virtuelle.**

[English](README.md) · **Français**

![Illustration du parc : deux ordinateurs portables d'administrateurs, la tour de coordination et son agent, cinq postes avec chacun un agent et ses outils, des branches Git, les serveurs et huit casques VR, reliés par des lignes](docs/park.webp)

*Illustration du parc, pas une capture d'écran. Les vrais écrans suivent.*

![Enregistrement d'écran du vrai tableau du parc : les postes et leur charge en direct, un poste ouvert avec son processeur, sa mémoire et son historique sur 24 heures, puis la maquette interactive de l'architecture avec un parcours mis en évidence](docs/demo.fr.webp)

*Enregistrement d'écran du vrai tableau et de la maquette interactive du projet. Les écrans des postes et les noms de personnes sont floutés.*

<details>
<summary>Enregistrement avec la maquette en anglais</summary>

![Même enregistrement d'écran avec la maquette affichée en anglais](docs/demo.webp)

</details>

> **Dépôt vitrine.** Le code, les machines et leurs données sont privés. Ce dépôt contient la description, de vraies captures d'écran et le schéma d'architecture ; il n'y a rien à installer ni à lancer.

## Le problème

La salle de réalité virtuelle d'une école d'ingénieurs a des PC fixes inoccupés entre les cours, et une flotte de casques Meta Quest. Construire une appli VR (builds Unity, objets 3D, essais au casque) demande des machines puissantes pendant des heures. Le parc prête ces postes inoccupés à des agents de code IA : le travail tourne en fond, et les personnes gardent la priorité dans la salle.

## Ce que fait le parc

- **Prête les postes.** Un manager du parc, une session d'agent toujours allumée, prête un poste à chaque agent et note qui travaille où. Les postes sont joints en SSH par un réseau privé Tailscale.
- **Fait travailler les agents.** Des agents Claude Code construisent et testent l'appli de formation VR de l'école (HITeC) dans Unity, créent des objets 3D dans Blender et poussent sur Git depuis le poste. Chaque poste a les mêmes outils, synchronisés chaque nuit.
- **Montre chaque poste en direct.** Un tableau affiche l'état de chaque poste, son écran, son processeur, sa mémoire, son GPU et ses disques toutes les 2 secondes, avec un historique gardé 30 jours (un relevé par minute).
- **Donne la priorité aux personnes.** Quand la salle est réservée dans l'agenda, le poste dont les personnes se servent est fermé aux agents d'une heure avant à une heure après. Chaque agent efface ses copies de travail quand il a fini.
- **Livre aux casques.** Une demande de fusion vers `develop` lance les tests sur les postes, puis une build de test part vers les casques par la console de gestion des casques de Meta (HMS). Seules des personnes fusionnent `develop` dans `master`, après un essai commun au casque.
- **Ferme la boucle.** Un testeur filme dans le casque ; la vidéo et les journaux du casque reviennent par [QuestFleet](https://github.com/anthohunt/questfleet-showcase), un agent corrige sur un poste, et une nouvelle build de test repart.

![Le vrai tableau du parc : cinq postes marqués libres, chacun avec son écran flouté et ses jauges de processeur, mémoire, GPU et disque](docs/dashboard.webp)

*Le tableau du parc. Les écrans sont floutés.*

![Le détail d'un poste : processeur, mémoire, disques, réseau et GPU à gauche, et son historique sur 24 heures du processeur, de la mémoire, du GPU et de l'activité disque](docs/post-history.webp)

*Un poste ouvert : charge en direct et historique sur 24 heures.*

## Architecture

![Architecture du parc : l'administrateur demande un travail au manager du parc (1) ; le manager prête un poste et lance les agents (2) ; les agents commitent et ouvrent une demande de fusion vers develop (3) ; develop envoie une build de test aux huit casques (4) ; la vidéo et les journaux reviennent des casques vers les postes (5) ; develop passe dans master après un essai commun (6), et master est mis en production sur les casques (7). Un serveur de contrôle lit les mesures en direct des postes.](docs/architecture.fr.svg)

<details>
<summary>Schéma en anglais</summary>

![Park architecture in English, same steps numbered 1 to 7](docs/architecture.svg)

</details>

- **Postes** : des PC Windows ordinaires (par exemple un Core i7-10700K, une RTX 2080 Super et 32 Go de mémoire) avec Unity, Blender, Node.js, Git et Claude Code. La même liste d'outils est appliquée à chaque poste chaque nuit.
- **Coordination** : le manager du parc tourne sur un serveur de l'école et redémarre seul s'il s'arrête. Un serveur de contrôle héberge le tableau (Python, SQLite pour l'historique), les contrôles de santé de nuit et le ménage des postes.
- **Réseau** : Tailscale ; les postes ne sont joints qu'en SSH.
- **Git et CI** : GitLab, avec un exécuteur de CI sur les postes. Chaque développeur travaille sur sa branche ; `develop` est la branche d'essai commune, `master` la production.
- **Casques** : huit casques Meta Quest gérés dans HMS, avec un canal de test et un canal de production.

![La maquette interactive du projet en français : le parcours « boucle de retour » met en évidence les personnes, les postes, le code VR et les branches Git qu'il traverse, avec des flux numérotés ; noms et identifiants de machines floutés](docs/mockup.fr.webp)

*La maquette interactive qui documente le parc : chaque parcours allume les blocs et les flux numérotés qu'il emprunte. Elle compte 87 user stories, dont 29 sur la sécurité, 26 sur l'accessibilité et 16 sur la rapidité.*

## État et limites

- **En usage quotidien** depuis l'automne 2026 pour l'appli VR de l'école : cinq postes, huit casques.
- **Des builds lentes sur des PC ordinaires** : une build Unity de l'appli prend environ 20 minutes sur un poste, environ 80 minutes la première fois.
- **Des règles, pas des verrous.** Les agents suivent des règles écrites du parc (fichiers et processus qu'ils peuvent toucher, moment où ils laissent un poste) ; la plupart ne sont pas bloquées techniquement.

## Auteur

Conçu et réalisé par **Anthony Hunt** · [Site](https://ingevision.cloud/) · [LinkedIn](https://www.linkedin.com/in/anthony-hunt-3948a9196/) · [GitHub](https://github.com/anthohunt)

© 2026 Anthony Hunt. Tous droits réservés : textes, images et schéma ne peuvent être réutilisés sans autorisation.
