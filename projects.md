---
title: Engineering Portfolio
---
{% assign projects = site.projects | sort: "order" %}
Here is a collection of my portfolio for engineering school at TU!

{% if projects.size > 0 %}<div class="cards">{% for p in projects %}{% include card.html project=p %}{% endfor %}</div>{% else %}My write-ups are on the way. The main one so far is [ATLAS](/atlas.html), which has its own page.{% endif %}
