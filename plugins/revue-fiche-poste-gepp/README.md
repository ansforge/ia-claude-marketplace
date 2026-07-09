# Revue de fiche de poste GEPP

Skill à destination des équipes RH pour revoir une fiche de poste dans une démarche **GEPP** (Gestion des Emplois et des Parcours Professionnels, qui comprend la GPEC) au sein d'un **SSTI** (service de prévention et de santé au travail interentreprises).

## Vue d'ensemble

La GEPP vise à anticiper les besoins en compétences et en effectifs en fonction des évolutions des métiers et de la stratégie du SSTI. Ce skill fournit à Claude une méthode structurée pour analyser une fiche de poste sous cet angle : il ne s'agit pas seulement de vérifier que la fiche est bien rédigée, mais de vérifier qu'elle **anticipe l'avenir du poste** — compétences futures, risques d'effectifs, criticité — et pas seulement son état actuel.

## Contenu

```
skills/revue-fiche-poste-gepp/
├── SKILL.md                        # point d'entrée : contexte, méthode, principes
└── references/
    ├── grille-analyse.md           # grille de revue en 7 axes + barème d'alerte GEPP
    └── modele-rapport.md           # structure du rapport de restitution
```

## Installation

```bash
/plugin add-marketplace https://github.com/ansforge/ia-claude-marketplace
/plugin install revue-fiche-poste-gepp@claude-plugins-ans-official
```

## Utilisation

Une fois le plugin installé, demandez simplement à Claude de revoir une fiche de poste (en collant son contenu ou en indiquant son emplacement). Le skill se charge automatiquement sur la base de sa description ; il peut aussi être invoqué explicitement :

```
/revue-fiche-poste-gepp
```

**Ce que produit le skill :**
1. Une analyse de la fiche selon 7 axes (identification, missions, compétences, anticipation des évolutions, effectifs/criticité, parcours/mobilité, qualité formelle).
2. Une distinction explicite entre compétences requises aujourd'hui et compétences nécessaires à horizon 2-5 ans.
3. Un niveau d'alerte GEPP (🟢 à jour / 🟡 à actualiser / 🔴 obsolète — risque élevé).
4. Un rapport avec écarts identifiés, informations manquantes à obtenir, et recommandations priorisées (court terme / moyen terme).

## Bonnes pratiques

- Fournir, si possible, la stratégie du SSTI et les données d'effectifs (tensions de recrutement, pyramide des âges) : cela évite au skill de devoir les signaler comme manquantes.
- Utiliser les questions de clarification de `references/grille-analyse.md` pour préparer un entretien avec le manager ou le titulaire du poste avant la revue.
- Traiter les recommandations « risque GEPP élevé » en priorité — elles signalent des postes critiques dont le départ du titulaire n'est pas anticipé.

## Auteur

Équipe RH — ANS (ans-forge@esante.gouv.fr)

## Version

0.1.0
