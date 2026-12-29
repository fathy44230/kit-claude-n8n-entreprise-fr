# Grille de vérification avant de brancher n8n et Claude sur un CRM

12 points de contrôle à valider avant toute mise en production d'une automatisation B2B (HubSpot, Pipedrive, Teams, Slack).

## Séparation déterministe vs LLM
1. [ ] Le routage simple (conditions, affectations, synchro de champs) est géré en n8n pur, sans appel LLM inutile.
2. [ ] L'appel à Claude est réservé aux tâches de qualification nuancée, synthèse ou rédaction structurée.
3. [ ] La sortie du modèle suit un format structuré vérifié avant toute écriture dans le CRM.

## Fiabilité et gestion des erreurs
4. [ ] Le workflow gère l'idempotence (un même événement rejoué ne crée pas de doublon CRM).
5. [ ] Un canal d'alerte d'erreur est configuré (email ou Teams/Slack) en cas d'échec API ou de timeout.
6. [ ] Les champs source obligatoires sont contrôlés en amont (email professionnel, domaine, consentement).

## Sécurité et conformité
7. [ ] Les clés d'accès et jetons OAuth sont stockés dans le gestionnaire d'identifiants chiffré de n8n, jamais en clair dans un nœud.
8. [ ] L'hébergement respecte la politique RGPD de l'entreprise (ex. instance n8n hébergée en Europe).
9. [ ] Les droits API suivent le principe du moindre privilège (lecture seule partout où l'écriture n'est pas requise).

## Mesure du retour sur investissement
10. [ ] Une métrique de départ est mesurée avant déploiement (délai de traitement d'un lead, heures passées par semaine, taux de conversion).
11. [ ] Un responsable interne sait lire les logs et couper le scénario en un clic.
12. [ ] Une revue à J+14 compare le résultat réel à la métrique de départ.

---
Ressource maintenue par Fathi Sehla : [formation-ia-claude.fr/conseil/agence-automatisation-ia](https://formation-ia-claude.fr/conseil/agence-automatisation-ia)
