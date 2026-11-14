---
layout: page
permalink: /publications/
title: publications
description: Peer-reviewed articles and working papers on machine learning in finance, volatility forecasting, reinforcement learning for trading and hedging, and decentralized finance.
nav: true
nav_order: 1
wide: true
hide_description: true
---
<!-- _pages/publications.md -->
<div class="publications pubs-compact">

  <div class="row pub-split">
    <div class="col-lg-6">
      <h2 class="pub-heading">Journal Articles</h2>
      {% bibliography -f papers -q @article[keywords=published]* --group_by year --group_order descending %}
    </div>
    <div class="col-lg-6">
      <h2 class="pub-heading">Conference Proceedings</h2>
      {% bibliography -f papers -q @inproceedings[keywords=published]* --group_by year --group_order descending %}
    </div>
  </div>

  <h2 class="pub-heading">Working Papers</h2>
  <div class="pub-grid">
    {% bibliography -f papers -q @*[keywords=working-paper]* --group_by year --group_order descending %}
  </div>

</div>
