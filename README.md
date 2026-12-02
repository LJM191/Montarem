# FORGE 2I2D

Bureau d'études numérique autonome pour les projets collectifs de Terminale STI2D — 2I2D.

## Application

- Tableau de bord de suivi du projet et de son état technique.
- Configuration du projet : problématique, besoin, contexte, objectifs, contraintes et budget.
- Équipe locale de quatre membres avec spécialités SIN / ITEC, compétences et responsabilités.
- Cahier des charges avec matrice d'exigences, priorités, critères, responsables et statuts.
- Laboratoire d'idées et grille de comparaison multicritère à renseigner.
- Atelier SIN : inventaire électronique et documentation de l'architecture numérique.
- Atelier ITEC : bibliothèque de matériaux du projet et documentation de conception mécanique.
- Conception fonctionnelle et architecture du système.
- Calculs théoriques : loi d'Ohm, puissance, énergie et masse volumique.
- Suivi des versions du prototype.
- Registre de tests et validation.
- Gestion des tâches et journal des heures sur la base pédagogique indicative de 72 h.
- Centre documentaire, analyse locale de cohérence et génération d'un dossier texte.
- Export et import JSON du dossier projet.
- Ancien atelier technique conservé dans `atelier-historique.html`, avec son catalogue et son éditeur de systèmes.

## Données et confidentialité

Cette version est volontairement autonome et n'utilise **aucun backend** :
- Les données sont sauvegardées dans le `localStorage` du navigateur.
- L'export JSON permet de transférer manuellement un dossier entre appareils.
- Il n'y a pas d'authentification, d'invitations, de synchronisation multi-utilisateur ou de stockage distant.
- Aucun service Supabase n'est utilisé ou modifié.

## Limites fonctionnelles explicites

- L'analyse de l'assistant est un ensemble de règles locales, pas un modèle d'IA connecté.
- Les calculs fournis sont théoriques et ne constituent pas une simulation physique.
- La visualisation historique reste conceptuelle : pas de visualiseur GLB/GLTF ni de CAO paramétrique dans cette version.
- Les fichiers techniques ne sont pas téléversés ; le centre documentaire référence les ressources.
- Les résultats, mesures et preuves doivent être fournis par l'équipe. L'application ne valide pas automatiquement le prototype.

## Déploiement

Application statique : publier le dépôt sur Netlify ou via l'hébergement configuré pour le dépôt. Le point d'entrée est `index.html`.

## Développement

La version actuelle privilégie une base autonome, locale et vérifiable. Les fonctionnalités de collaboration et d'intégration lycée sont volontairement hors périmètre.
