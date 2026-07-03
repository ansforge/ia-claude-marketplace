---
layout: default
title: "Doctrine des usages des outils IA"
subTitle: "Sécurité, responsabilité et conformité"
permalink: /doctrine/
---

<p class="page-intro">
  Garantir une utilisation sécurisée, responsable et conforme des outils d'intelligence
  artificielle, qu'ils soient autonomes ou assistés, afin de protéger nos données, nos
  environnements professionnels et l'ensemble de notre système d'information.
</p>

<div class="prompts-toc">
  <a href="#donnees-interdites">🚫 Données interdites</a>
  <a href="#donnees-autorisees">✅ Données autorisées</a>
  <a href="#outils-assistes">🛡️ Outils assistés</a>
  <a href="#ligne-rouge">⛔ Ligne rouge</a>
  <a href="#comportement">🧭 Comportement attendu</a>
</div>

<section id="donnees-interdites">
<h2>1️⃣ Données et contenus interdits</h2>

<p>Il est strictement interdit de transmettre à un outil IA quel qu'il soit :</p>

<ul>
  <li>documents internes non publiés ou sensibles ;</li>
  <li>éléments contenant des secrets techniques :
    <ul>
      <li>adresses IP, configurations réseau, secrets d'architecture ;</li>
      <li>mots de passe, clés API, tokens, certificats ;</li>
    </ul>
  </li>
  <li>logs contenant des données critiques ;</li>
  <li>données personnelles non anonymisées (agents, partenaires, usagers) ;</li>
  <li>extraits de code source contenant des secrets, configurations ou dépendances critiques.</li>
</ul>

<div class="doctrine-callout doctrine-callout--rule">
  ➡️ <strong>Règle simple :</strong> si vous ne pourriez pas publier le contenu sur
  l'internet public, vous ne devez pas l'envoyer à un agent IA.
</div>

</section>

<section id="donnees-autorisees">
<h2>2️⃣ Données autorisées</h2>

<ul>
  <li>Le code applicatif de nos applications qui est certain de respecter les exigences liées au point 1 peut être soumis à l'IA.</li>
  <li>Tous les documents en accès libre peuvent être injectés dans une IA.</li>
</ul>

</section>

<section id="outils-assistes">
<h2>3️⃣ Outils « assistés » plus sûrs… mais pas sans risque</h2>

<p>
  Les outils IA autonomes, capables d'exécuter du code, d'agir sur le système, d'envoyer
  des mails ou d'accéder aux fichiers ne doivent jamais être utilisés dans un contexte
  professionnel. Cela inclut, par exemple :
</p>

<ul>
  <li>OpenClaw (ex-Clawdbot / Moltbot) ;</li>
  <li>tout agent IA disposant d'accès système étendus (shell, réseau, IO, API internes, mail…).</li>
</ul>

<div class="doctrine-callout doctrine-callout--danger">
  Interdiction = environnement professionnel + compte professionnel + données professionnelles.
</div>

<p>
  Les outils comme Claude Code, Cursor, ou les IDE augmentés IA sont moins risqués, mais :
</p>

<div class="doctrine-callout doctrine-callout--warning">
  ⚠️ Ils restent exposés aux risques de :
  <ul>
    <li>prompt injection par du code ou des pages web malveillantes,</li>
    <li>fuite accidentelle de contexte (copier-coller involontaire),</li>
    <li>indexation indésirable des contenus transmis.</li>
  </ul>
</div>

<div class="doctrine-callout doctrine-callout--rule">
  ➡️ <strong>Par défaut :</strong> tout copier-coller de contenu interne vers ces outils
  doit être considéré comme potentiellement public.
</div>

</section>

<section id="ligne-rouge">
<h2>4️⃣ Ligne rouge opérationnelle</h2>

<p>On ne connecte jamais un agent IA à :</p>

<ul>
  <li>un compte Microsoft 365 professionnel,</li>
  <li>Teams pro,</li>
  <li>Git interne,</li>
  <li>VPN, reverse proxy, SI métier ou exposition réseau interne,</li>
  <li>stockage interne (OneDrive pro, NAS, drive partagé).</li>
</ul>

<div class="doctrine-callout doctrine-callout--danger">
  Même pour un POC. Même « juste pour voir ».
</div>

<p>
  N'hésitez pas à nous contacter pour poser des questions, expérimenter des solutions et
  clarifier les besoins.
</p>

</section>

<section id="comportement">
<h2>5️⃣ Comportement attendu</h2>

<ul>
  <li>Toujours vérifier le paramétrage de confidentialité de l'outil utilisé.</li>
  <li>Ne jamais donner d'autorisation d'exécution sans comprendre la portée.</li>
  <li>Toujours privilégier les outils validés par l'organisation.</li>
  <li>En cas de doute → abstention immédiate + demande via le centre de services.</li>
</ul>

</section>

<div class="doctrine-callout doctrine-callout--summary">
  Pas de données internes, pas de comptes pro, pas d'outils autonomes non contrôlés :
  l'IA oui, mais jamais au détriment de la sécurité.
</div>

<p class="page-intro" style="margin-top: 2rem;">
  Vous travaillez avec un industriel ou un prestataire sur une solution intégrant de l'IA ?
  Partagez-lui la page <a href="{{ '/principes-industriels/' | relative_url }}">Principes d'usage de l'IA pour les industriels →</a>
</p>
