---
layout: default
title: "Principes d'usage de l'IA pour les industriels"
subTitle: "Points de vigilance à partager avec vos partenaires"
permalink: /principes-industriels/
---

<p class="page-intro">
  Ce document complète la <a href="{{ '/doctrine/' | relative_url }}">doctrine interne des usages de l'IA</a>.
  Il est destiné à être partagé avec les éditeurs, intégrateurs et prestataires industriels qui
  conçoivent, hébergent ou opèrent des solutions intégrant de l'intelligence artificielle pour
  l'écosystème de santé numérique. Il fixe les principes attendus et les points de vigilance à
  anticiper dès la conception, avant toute contractualisation ou déploiement.
</p>

<div class="prompts-toc">
  <a href="#principes">🤝 Principes attendus</a>
  <a href="#vigilance">⚠️ Points de vigilance</a>
  <a href="#exigences">📋 Exigences documentaires</a>
  <a href="#contact">📞 Contact</a>
</div>

<section id="principes">
<h2>🤝 Principes d'usage attendus</h2>
<p>Tout système IA proposé à l'ANS ou à son écosystème doit respecter les principes suivants.</p>

<div class="why-grid">
  <div class="why-card">
    <div class="why-icon">🔍</div>
    <h3>Transparence</h3>
    <p>Toute fonctionnalité reposant sur l'IA doit être identifiée comme telle auprès des utilisateurs, avec une explicitation claire du rôle du modèle et de ses limites.</p>
  </div>
  <div class="why-card">
    <div class="why-icon">🧑‍⚕️</div>
    <h3>Supervision humaine</h3>
    <p>L'IA outille la décision, elle ne la remplace jamais dans un parcours de soins ou une décision impactant un usager, un agent ou un partenaire.</p>
  </div>
  <div class="why-card">
    <div class="why-icon">🔐</div>
    <h3>Maîtrise et localisation des données</h3>
    <p>Les données de santé traitées restent dans un cadre d'hébergement agréé (HDS) et ne servent jamais à l'entraînement d'un modèle tiers sans cadre contractuel explicite.</p>
  </div>
  <div class="why-card">
    <div class="why-icon">🛡️</div>
    <h3>Sécurité et robustesse</h3>
    <p>Les systèmes IA sont conçus pour résister aux attaques spécifiques (injection de prompt, empoisonnement de données, exfiltration) et s'inscrivent dans une politique de sécurité alignée sur la PGSSI-S.</p>
  </div>
  <div class="why-card">
    <div class="why-icon">📐</div>
    <h3>Conformité réglementaire</h3>
    <p>RGPD, AI Act (systèmes à haut risque en santé), marquage CE des dispositifs médicaux le cas échéant, référentiels ANS (CI-SIS, HDS, PGSSI-S).</p>
  </div>
  <div class="why-card">
    <div class="why-icon">🔎</div>
    <h3>Auditabilité et réversibilité</h3>
    <p>Chaque décision ou recommandation produite par un système IA doit être traçable et explicable ; les données doivent rester portables en cas de changement de solution.</p>
  </div>
</div>
</section>

<section id="vigilance">
<h2>⚠️ Points de vigilance</h2>
<p>Des risques connus, à anticiper dès la conception plutôt qu'à découvrir en production.</p>

<div class="vigilance-grid">
  <div class="vigilance-card">
    <div class="vigilance-icon">🤖</div>
    <h3>Hallucinations et fiabilité</h3>
    <p>Une IA générative peut produire une réponse plausible mais fausse. Ce risque est critique en santé et doit être mitigé : garde-fous, relecture humaine, sources citées et vérifiables.</p>
  </div>
  <div class="vigilance-card">
    <div class="vigilance-icon">⚖️</div>
    <h3>Biais algorithmiques</h3>
    <p>Un modèle entraîné sur des données non représentatives peut désavantager certains publics ou territoires. Des tests de biais doivent être menés et documentés.</p>
  </div>
  <div class="vigilance-card">
    <div class="vigilance-icon">🏴</div>
    <h3>Souveraineté et dépendance</h3>
    <p>Le recours à des modèles propriétaires étrangers, hébergés hors de France ou de l'UE, crée une dépendance et un risque de perte de maîtrise. Des clauses de réversibilité doivent être prévues.</p>
  </div>
  <div class="vigilance-card">
    <div class="vigilance-icon">🕵️</div>
    <h3>Confidentialité et secret médical</h3>
    <p>Toute donnée de santé transmise à un service IA, y compris via des sous-traitants du fournisseur, engage la responsabilité de l'ensemble de la chaîne.</p>
  </div>
  <div class="vigilance-card">
    <div class="vigilance-icon">🧬</div>
    <h3>Dérive du modèle (drift)</h3>
    <p>Les performances d'un modèle peuvent se dégrader avec le temps ou l'évolution des usages. Un monitoring continu et des seuils d'alerte doivent être prévus.</p>
  </div>
  <div class="vigilance-card">
    <div class="vigilance-icon">🧾</div>
    <h3>Traçabilité insuffisante</h3>
    <p>Une décision IA non journalisée ne peut être ni contestée, ni auditée, ni corrigée. Les logs doivent être conservés et rester accessibles.</p>
  </div>
</div>
</section>

<section id="exigences">
<h2>📋 Exigences documentaires attendues dans vos dossiers</h2>
<p>Ces éléments doivent pouvoir être fournis à toute demande, dès la réponse à consultation.</p>

<ul class="checklist">
  <li>Nature, version et éditeur de chaque modèle IA utilisé.</li>
  <li>Lieu d'hébergement et de traitement des données (localisation, certification HDS).</li>
  <li>Dispositif de supervision humaine prévu sur les décisions ou recommandations produites.</li>
  <li>Résultats des tests de robustesse et de détection de biais.</li>
  <li>Modalités de traçabilité et de durée de conservation des logs.</li>
  <li>Conditions de réversibilité et de portabilité des données en fin de contrat.</li>
  <li>Procédure d'alerte en cas d'incident lié à l'IA (dérive, erreur critique, faille de sécurité).</li>
</ul>

<div class="doctrine-callout doctrine-callout--rule">
  ➡️ Ces exigences s'ajoutent, sans s'y substituer, aux clauses contractuelles et réglementaires
  déjà applicables (RGPD, HDS, PGSSI-S, AI Act).
</div>
</section>

<section id="contact">
<h2>📞 Contact</h2>
<p>
  Ces principes ne remplacent pas un accompagnement au cas par cas. Pour toute question sur
  leur mise en œuvre, ou avant le déploiement d'une solution intégrant de l'IA, contactez l'ANS
  via le centre de services.
</p>
</section>

<div class="doctrine-callout doctrine-callout--summary">
  Une IA transparente, supervisée, sécurisée et réversible : ces principes s'intègrent dès la
  conception, pas après coup.
</div>
