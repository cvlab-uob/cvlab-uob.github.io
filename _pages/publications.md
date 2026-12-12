---
layout: page
permalink: /publications/
title: Publications
description: 
years: []
nav: true
navigation_weight: 30
---

Only recent publications are listed here. The full list can be found in my [Google Scholar Link](https://scholar.google.com/citations?user=3TggrEkAAAAJ&hl=en).

<div class="publications">

<!-- <h2 class="year">Journel</h2>
{% bibliography -f papers -q @*[Journel=true]* %} -->

{% assign current_year = 'now' | date: "%Y" | plus: 0 %}
{% assign years = (1900..current_year) | reverse %}
{% for y in years %}
  {% if y >= 2024 %}
  {% capture year_entries %}{% bibliography -f papers -q @*[year={{y}} && supplementary!=true]* %}{% endcapture %}
  {% else %}
  {% capture year_entries %}{% bibliography -f papers -q @*[year={{y}} && preprint!=true && supplementary!=true]* %}{% endcapture %}
  {% endif %}
  {% if year_entries contains '<li' %}
  <h2 class="year">{{y}}</h2>
  {{ year_entries }}
  {% endif %}
{% endfor %}

</div>