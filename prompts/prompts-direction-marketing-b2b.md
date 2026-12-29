# Prompts B2B structurés pour directions marketing et growth

Ces prompts sont conçus pour fonctionner avec un fichier `CLAUDE.md` à jour. Ils forcent des réponses factuelles, sans remplissage générique.

## 1. Audit de conversion d'une page commerciale B2B
```text
Rôle : auditeur CRO B2B senior.
Contexte : lis notre fichier CLAUDE.md puis le texte de la page ci-dessous.
Objectif : identifier les 5 frictions qui freinent une demande de devis ou une prise de rendez-vous par un décideur PME/ETI.
Contraintes :
- Cite exactement les phrases ou blocs concernés.
- Pour chaque friction, propose une réécriture concrète prête à publier.
- Zéro conseil générique (« ajoutez plus de preuves » sans dire laquelle).
```

## 2. Qualification d'une demande entrante B2B
```text
Rôle : analyste avant-vente B2B.
Entrées : message entrant + texte public de la page d'accueil de l'entreprise.
Tâche :
1. Résumer le contexte métier de l'entreprise en 2 phrases.
2. Identifier le niveau probable de l'équipe (débutant, intermédiaire, avancé) et le besoin principal (formation, audit, automatisation, coaching).
3. Lister 3 questions de cadrage pertinentes à poser avant d'envoyer un chiffrage.
Contraintes : ne jamais inventer un chiffre absent du message ou du site public.
```

## 3. Synthèse exploitable d'un rendez-vous de découverte
```text
Rôle : directeur marketing B2B.
Entrée : transcription brute d'un appel de 30 minutes.
Sortie attendue (4 sections maximum) :
1. Enjeu chiffré exprimé par le prospect (dans ses mots).
2. Outils déjà en place et contraintes IT / conformité mentionnées.
3. Critères de décision et échéance annoncée.
4. Prochaine étape exacte avec date et responsable.
```

---
Ressource maintenue par Fathi Sehla : [formation-ia-claude.fr/fichiers](https://formation-ia-claude.fr/fichiers)
