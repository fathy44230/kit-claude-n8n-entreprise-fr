# Modèle de fichier `CLAUDE.md` pour une équipe B2B (méthode WAT)

Placez ce fichier à la racine de votre dossier projet ou de votre espace Claude Code. Remplissez chaque section de façon factuelle avant de lancer votre premier prompt.

## 1. Identité et périmètre métier
- **Entreprise :** [Nom, secteur, taille]
- **Offre principale :** [Produit ou service vendu, panier moyen, cycle de vente]
- **Cible prioritaire (ICP) :** [Fonction du décideur, taille d'entreprise, pays]
- **Hors périmètre :** [Ce que l'entreprise ne vend pas et ne doit jamais promettre]

## 2. Vérités vérifiées (source unique)
- **Chiffres autorisés :** [Uniquement des données sourcées et datées]
- **Références clients nommables :** [Liste blanche uniquement]
- **Sujets ou clients confidentiels :** [Liste noire, jamais cités]
- **Tarifs publics en vigueur :** [Lien ou grille exacte]

## 3. Règles de ton et de qualité
- Langue : français naturel, phrases courtes, zéro jargon vide.
- Interdictions stylistiques : aucun superlatif non prouvé, aucune promesse garantie.
- Validation humaine obligatoire avant tout envoi client, devis ou publication externe.

## 4. Architecture WAT (Workflow, Agent, Tool)
- **Workflow (règles fixes) :** décrire les étapes déterministes (n8n, CRM, validation de champs).
- **Agent (jugement et synthèse) :** préciser exactement où Claude intervient et sur quelles entrées.
- **Tool (connecteurs) :** lister les outils autorisés (MCP CRM, analytics, base documentaire) et les limites d'accès (lecture seule vs écriture).

## 5. Gestion du contexte
- Compacter ou repartir d'une session propre dès que la tâche change de périmètre.
- Stocker les décisions durables dans les fichiers du dépôt, jamais uniquement dans un fil de discussion.

---
Ressource maintenue par Fathi Sehla : [formation-ia-claude.fr/fichiers](https://formation-ia-claude.fr/fichiers)
