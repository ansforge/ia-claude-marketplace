---
layout: default
title: "Prompts prêts à l'emploi"
subTitle: "À copier-coller dans Claude Code"
permalink: /prompts/
---

<p class="page-intro">
  Une sélection de prompts prêts à coller dans Claude Code pour accélérer les tâches du quotidien :
  rédaction de documentation, user stories, revue de code, tests… Copiez, adaptez les éléments entre
  crochets <code>[ ]</code> et lancez.
</p>

<div class="prompts-toc">
  <a href="#documentation">📄 Documentation</a>
  <a href="#user-stories">📋 User stories &amp; agilité</a>
  <a href="#qualite">✅ Qualité &amp; tests</a>
  <a href="#autres">🛠️ Autres usages</a>
</div>

<section id="documentation">
<h2>📄 Documentation</h2>

<div class="prompts-grid">

  <div class="prompt-card">
    <h3 class="prompt-title">Générer un README</h3>
    <p class="prompt-desc">Produit un README structuré à partir du code existant du projet.</p>
    <pre class="prompt-text"><code>Analyse ce projet et rédige un README.md complet : présentation du projet en 2-3 phrases,
prérequis, instructions d'installation, exemples d'utilisation, structure des dossiers
principaux, et section contribution. Base-toi uniquement sur le code et la configuration
réels du repo, ne suppose rien qui n'y figure pas.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Documenter une fonction ou un module</h3>
    <p class="prompt-desc">Génère une documentation technique claire pour un périmètre précis du code.</p>
    <pre class="prompt-text"><code>Documente [nom du fichier/module/fonction] : son rôle, ses paramètres d'entrée et de sortie,
les cas d'erreur possibles, et un exemple d'appel. Le format doit être adapté aux
conventions déjà utilisées dans le projet (docstring, JSDoc, Markdown...).</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Générer un changelog</h3>
    <p class="prompt-desc">Résume les changements entre deux versions à partir de l'historique Git.</p>
    <pre class="prompt-text"><code>À partir des commits entre [tag/branche de référence] et [tag/branche actuelle], génère
une entrée de CHANGELOG au format "Keep a Changelog" (catégories Ajouté / Modifié /
Corrigé / Supprimé). Ignore les commits purement techniques (formatage, typos) sans
impact utilisateur.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Rédiger une ADR (Architecture Decision Record)</h3>
    <p class="prompt-desc">Formalise une décision d'architecture pour en garder la trace.</p>
    <pre class="prompt-text"><code>Rédige une ADR pour la décision suivante : [décrire la décision, ex : "choix de
PostgreSQL plutôt que MongoDB pour le stockage des dossiers patients"]. Structure-la
avec : Contexte, Décision, Alternatives envisagées, Conséquences (positives et
négatives).</code></pre>
  </div>

</div>
</section>

<section id="user-stories">
<h2>📋 User stories &amp; agilité</h2>

<div class="prompts-grid">

  <div class="prompt-card">
    <h3 class="prompt-title">Rédiger une user story</h3>
    <p class="prompt-desc">Formalise un besoin fonctionnel au format user story avec critères d'acceptation.</p>
    <pre class="prompt-text"><code>Rédige une user story au format "En tant que [rôle], je veux [besoin], afin de [bénéfice]"
pour la fonctionnalité suivante : [décrire la fonctionnalité]. Ajoute 3 à 5 critères
d'acceptation au format Gherkin (Étant donné / Quand / Alors), en couvrant le cas
nominal et au moins un cas d'erreur.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Découper une fonctionnalité en user stories</h3>
    <p class="prompt-desc">Décompose une fonctionnalité large en plusieurs stories priorisables et livrables indépendamment.</p>
    <pre class="prompt-text"><code>Découpe la fonctionnalité suivante en plusieurs user stories indépendantes et livrables
séparément : [décrire la fonctionnalité]. Pour chaque story, indique un titre court,
une estimation relative (S/M/L) et les dépendances éventuelles avec les autres stories.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Rédiger une épopée (epic)</h3>
    <p class="prompt-desc">Cadre un besoin métier de haut niveau avant de le découper en stories.</p>
    <pre class="prompt-text"><code>À partir du besoin métier suivant : [décrire le besoin], rédige une épopée avec :
objectif métier, périmètre inclus/exclu, indicateurs de succès mesurables, et une
liste indicative des user stories qui pourraient la composer.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Synthétiser une réunion / un atelier</h3>
    <p class="prompt-desc">Transforme des notes brutes en compte-rendu exploitable avec actions.</p>
    <pre class="prompt-text"><code>Voici mes notes brutes de [réunion/atelier] : [coller les notes]. Rédige un
compte-rendu structuré : contexte, décisions prises, points en suspens, et une liste
d'actions avec responsable et échéance quand elles sont identifiables.</code></pre>
  </div>

</div>
</section>

<section id="qualite">
<h2>✅ Qualité &amp; tests</h2>

<div class="prompts-grid">

  <div class="prompt-card">
    <h3 class="prompt-title">Générer des tests unitaires</h3>
    <p class="prompt-desc">Couvre une fonction ou un module par des tests, y compris les cas limites.</p>
    <pre class="prompt-text"><code>Écris des tests unitaires pour [fichier/fonction] en utilisant [framework de test du
projet]. Couvre le cas nominal, les cas limites (valeurs vides, nulles, extrêmes) et
au moins un cas d'erreur attendu. Respecte les conventions de nommage et la structure
des tests déjà présents dans le projet.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Revue de code ciblée</h3>
    <p class="prompt-desc">Demande une relecture critique orientée sur un aspect précis (sécurité, perf, lisibilité).</p>
    <pre class="prompt-text"><code>Fais une revue de [fichier/diff] en te concentrant sur [sécurité / performance /
lisibilité / gestion d'erreurs]. Pour chaque problème identifié, indique la ligne
concernée, la raison, et une correction proposée. Ne signale que des problèmes réels,
pas de style personnel.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Rédiger un plan de test manuel</h3>
    <p class="prompt-desc">Prépare une checklist de recette pour valider une fonctionnalité avant mise en production.</p>
    <pre class="prompt-text"><code>Rédige un plan de test manuel pour valider la fonctionnalité suivante avant mise en
production : [décrire la fonctionnalité]. Liste les scénarios à tester (nominal,
limites, erreurs), le résultat attendu pour chacun, et les prérequis d'environnement
nécessaires.</code></pre>
  </div>

</div>
</section>

<section id="autres">
<h2>🛠️ Autres usages</h2>

<div class="prompts-grid">

  <div class="prompt-card">
    <h3 class="prompt-title">Expliquer du code legacy</h3>
    <p class="prompt-desc">Obtient une explication pédagogique d'un code existant peu documenté.</p>
    <pre class="prompt-text"><code>Explique ce que fait [fichier/fonction] étape par étape, comme si tu l'expliquais à un
développeur qui découvre le projet. Signale les parties peu claires, les risques
potentiels, et les dépendances implicites avec d'autres modules.</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Rédiger un message de commit</h3>
    <p class="prompt-desc">Génère un message de commit clair à partir des changements en cours.</p>
    <pre class="prompt-text"><code>Analyse les changements actuellement en attente (diff) et rédige un message de commit
concis qui explique le "pourquoi" du changement plutôt que le "quoi". Respecte le
format déjà utilisé dans l'historique du projet (Conventional Commits ou autre).</code></pre>
  </div>

  <div class="prompt-card">
    <h3 class="prompt-title">Rédiger la description d'une pull request</h3>
    <p class="prompt-desc">Prépare une description de PR prête à publier, avec plan de test.</p>
    <pre class="prompt-text"><code>À partir des commits de cette branche par rapport à [branche de base], rédige une
description de pull request avec : résumé des changements, motivation, et une
checklist de plan de test pour le relecteur.</code></pre>
  </div>

</div>
</section>

<script>
document.addEventListener('DOMContentLoaded', function () {
  document.querySelectorAll('.prompt-text').forEach(function (pre) {
    var wrap = document.createElement('div');
    wrap.className = 'prompt-code-wrap';
    pre.parentNode.insertBefore(wrap, pre);
    wrap.appendChild(pre);

    var btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'copy-btn';
    btn.textContent = 'Copier';
    btn.addEventListener('click', function () {
      var text = pre.innerText;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(function () {
          btn.textContent = 'Copié ✓';
          setTimeout(function () { btn.textContent = 'Copier'; }, 1500);
        });
      }
    });
    wrap.appendChild(btn);
  });
});
</script>
