---
layout: default
title: Authors
permalink: /authors/
---

<h1>Authors</h1>

<ul>
{% assign all_pubs = site.publications | concat: site.publications_ptbr %}
{% assign sorted_authors = site.authors | sort: "name" %}
{% for author in sorted_authors %}
  {% assign names = author.aliases | push: author.name %}
  {% assign mine = "" | split: "" %}
  {% for p in all_pubs %}{% for n in names %}{% if p.authors contains n %}{% assign mine = mine | push: p %}{% break %}{% endif %}{% endfor %}{% endfor %}
  <li><a href="{{ author.url | relative_url }}">{{ author.name }}</a> ({{ mine | size }})</li>
{% endfor %}
</ul>
