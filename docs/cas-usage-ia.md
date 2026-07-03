---
layout: default
title: "Modèle de qualification d'un cas d'usage IA"
subTitle: "Besoin, données, gains, risques, maturité, décision"
permalink: /cas-usage-ia/
---

<p class="page-intro">
  Une grille commune pour qualifier tout projet ou idée d'usage de l'IA, avant de s'engager.
  L'objectif : décrire un cas d'usage de la même façon partout dans l'organisation, pour
  pouvoir le comparer, l'arbitrer et le suivre dans le temps.
</p>

<div class="prompts-toc">
  <a href="#besoin">🎯 Besoin</a>
  <a href="#donnees">📊 Données</a>
  <a href="#gains">📈 Gains</a>
  <a href="#risques">⚠️ Risques</a>
  <a href="#maturite">🧭 Maturité</a>
  <a href="#decision">✅ Décision</a>
</div>

<table class="qualif-table">
  <tr><td>Nom du cas d'usage</td><td>________________________________</td></tr>
  <tr><td>Porteur / sponsor</td><td>________________________________</td></tr>
  <tr><td>Direction / équipe</td><td>________________________________</td></tr>
  <tr><td>Date de qualification</td><td>________________________________</td></tr>
</table>

<section id="besoin">
<h2>🎯 Besoin</h2>
<p>Cadrer le problème avant de parler de solution.</p>
<ul>
  <li><strong>Quel problème métier cherche-t-on à résoudre ?</strong> Décrire la situation actuelle et sa limite.</li>
  <li><strong>Pour qui ?</strong> Utilisateurs finaux, bénéficiaires, équipes impactées.</li>
  <li><strong>Pourquoi l'IA ?</strong> Une solution non-IA (règle métier, automatisation classique) répondrait-elle déjà au besoin ?</li>
  <li><strong>Quelle est la fréquence / le volume du besoin ?</strong> Ponctuel, récurrent, à grande échelle.</li>
  <li><strong>Qui est le sponsor métier ?</strong> La personne qui porte le besoin et validera le résultat.</li>
</ul>
</section>

<section id="donnees">
<h2>📊 Données</h2>
<p>Vérifier que les données nécessaires existent, sont accessibles et utilisables.</p>
<ul>
  <li><strong>Quelles données sont nécessaires ?</strong> Nature, format, source, volume.</li>
  <li><strong>Ces données respectent-elles la doctrine IA ?</strong> Voir <a href="{{ '/doctrine/' | relative_url }}">Doctrine des usages des outils IA →</a></li>
  <li><strong>Contiennent-elles des données personnelles ou de santé ?</strong> Si oui, sont-elles anonymisées ou pseudonymisées ?</li>
  <li><strong>Où sont-elles stockées et traitées ?</strong> Hébergement, environnement, durée de conservation.</li>
  <li><strong>Quelle est leur qualité ?</strong> Fraîcheur, complétude, biais connus.</li>
  <li><strong>Qui est responsable de ces données ?</strong> Propriétaire métier, référent technique.</li>
</ul>

<div class="doctrine-callout doctrine-callout--rule">
  ➡️ En cas de doute sur une donnée, appliquer la règle de la <a href="{{ '/doctrine/' | relative_url }}">doctrine IA</a> :
  si vous ne pourriez pas la publier sur l'internet public, elle ne doit pas être envoyée à un outil IA sans validation préalable.
</div>
</section>

<section id="gains">
<h2>📈 Gains attendus</h2>
<p>Objectiver la valeur avant de lancer, pour pouvoir la mesurer après.</p>
<ul>
  <li><strong>Gains quantitatifs :</strong> temps gagné, coûts évités, volumes traités, délais réduits.</li>
  <li><strong>Gains qualitatifs :</strong> qualité de service, satisfaction usager/agent, réduction d'erreurs.</li>
  <li><strong>Indicateurs de succès :</strong> quels KPI mesureront l'atteinte des gains, et avec quelle cible ?</li>
  <li><strong>Horizon de retour :</strong> à quel terme les gains sont-ils attendus (court, moyen, long terme) ?</li>
</ul>
</section>

<section id="risques">
<h2>⚠️ Risques</h2>
<p>Identifier les risques par nature, pour pouvoir les traiter plutôt que les découvrir en production.</p>
<ul>
  <li><strong>Risques métier :</strong> erreur d'usage, décision biaisée, dépendance excessive à l'outil.</li>
  <li><strong>Risques techniques :</strong> fiabilité, disponibilité, dérive du modèle dans le temps.</li>
  <li><strong>Risques sécurité et conformité :</strong> hébergement des données, RGPD, secret professionnel — cf. <a href="{{ '/doctrine/' | relative_url }}">doctrine IA</a>.</li>
  <li><strong>Risques humains et organisationnels :</strong> acceptabilité, montée en compétence, perte de savoir-faire.</li>
  <li><strong>Mesures de mitigation :</strong> pour chaque risque majeur, quelle parade est prévue ?</li>
</ul>
</section>

<section id="maturite">
<h2>🧭 Maturité</h2>
<p>Situer le cas d'usage sur une échelle commune, pour savoir ce qu'il reste à valider avant la suite.</p>

<div class="maturity-scale">
  <div class="maturity-step">
    <div class="maturity-num">1</div>
    <div class="maturity-label">Idée</div>
    <div class="maturity-desc">Intuition non cadrée, besoin pressenti</div>
  </div>
  <div class="maturity-step">
    <div class="maturity-num">2</div>
    <div class="maturity-label">Exploration</div>
    <div class="maturity-desc">Besoin et données cadrés, faisabilité étudiée</div>
  </div>
  <div class="maturity-step">
    <div class="maturity-num">3</div>
    <div class="maturity-label">Expérimentation (POC)</div>
    <div class="maturity-desc">Preuve de concept sur un périmètre restreint</div>
  </div>
  <div class="maturity-step">
    <div class="maturity-num">4</div>
    <div class="maturity-label">Pilote</div>
    <div class="maturity-desc">Test en conditions réelles avec utilisateurs réels</div>
  </div>
  <div class="maturity-step">
    <div class="maturity-num">5</div>
    <div class="maturity-label">Généralisé</div>
    <div class="maturity-desc">Déployé en production, suivi dans la durée</div>
  </div>
</div>

<ul>
  <li><strong>Niveau actuel :</strong> à quel stade de l'échelle se situe le cas d'usage ?</li>
  <li><strong>Prérequis pour passer au niveau suivant :</strong> quels livrables ou validations manquent ?</li>
  <li><strong>Retours d'expérience :</strong> un cas similaire existe-t-il déjà ailleurs (autre équipe, autre organisation) ?</li>
</ul>
</section>

<section id="decision">
<h2>✅ Décision</h2>
<p>Formaliser l'arbitrage, avec ses conditions et sa prochaine échéance.</p>

<div class="decision-grid">
  <div class="decision-card decision-card--go">
    <h4>Go</h4>
    <p>Le cas d'usage passe au niveau de maturité suivant sans réserve.</p>
  </div>
  <div class="decision-card decision-card--conditional">
    <h4>Go conditionnel</h4>
    <p>Passage autorisé sous réserve de lever des conditions précises (données, sécurité, budget...).</p>
  </div>
  <div class="decision-card decision-card--standby">
    <h4>Stand-by</h4>
    <p>Le cas d'usage est mis en attente : priorité, ressources ou prérequis non réunis pour le moment.</p>
  </div>
  <div class="decision-card decision-card--nogo">
    <h4>No-go</h4>
    <p>Le cas d'usage est abandonné : risque trop élevé, gain insuffisant, ou alternative plus simple existante.</p>
  </div>
</div>

<ul>
  <li><strong>Instance de décision :</strong> qui valide (comité, sponsor, direction) ?</li>
  <li><strong>Décision retenue :</strong> Go / Go conditionnel / Stand-by / No-go.</li>
  <li><strong>Conditions associées :</strong> le cas échéant, ce qui doit être levé avant de poursuivre.</li>
  <li><strong>Prochaine étape et échéance :</strong> quoi, par qui, pour quand.</li>
  <li><strong>Date de revue :</strong> quand le cas d'usage sera-t-il réexaminé ?</li>
</ul>
</section>
