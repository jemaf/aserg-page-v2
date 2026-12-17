---
layout: default
title: Members
---

<h2>Faculty</h2>

<ul>
{% assign sorted_authors = site.authors | sort: "name" %}
{% for author in sorted_authors %}{% if author.role == "faculty" %}
  <li>{% if author.homepage %}<a href="{{ author.homepage }}">{{ author.name }}</a>{% else %}<a href="{{ author.url | relative_url }}">{{ author.name }}</a>{% endif %}{% if author.position %}, {{ author.position }}{% endif %}<br>
  <small>(<a href="{{ author.dblp }}">DBLP</a>, <a href="{{ author.lattes }}">Lattes</a>, <a href="{{ author.csindexbr }}">CSIndexbr</a>)</small></li>
{% endif %}{% endfor %}
</ul>

<h2>Alumni</h2>

<ul>
{% assign seen = "" | split: "" %}
{% assign theses_newest_first = site.theses | sort: "year" | reverse %}
{% for t in theses_newest_first %}
  {% assign author = site.authors | where_exp: "x", "x.name == t.author or x.aliases contains t.author" | first %}
  {% if author %}{% if author.role != "faculty" %}{% unless seen contains author.name %}
    {% assign seen = seen | push: author.name %}
    {% assign names = author.aliases | push: author.name %}
    {% assign mine = "" | split: "" %}
    {% for u in theses_newest_first %}{% for n in names %}{% if u.author == n %}{% assign mine = mine | push: u %}{% break %}{% endif %}{% endfor %}{% endfor %}
    {% assign mine_by_year = mine | sort: "year" %}
    <li><a href="{{ author.url | relative_url }}">{{ author.name }}</a>
      <ul>
      {% for u in mine_by_year %}
        <li>{{ u.year }}, {{ u.type }}: {% if u.pdf_url %}<a href="{{ u.pdf_url }}" target="_blank">{{ u.title }}</a>{% else %}{{ u.title }}{% endif %}</li>
      {% endfor %}
      </ul>
    </li>
  {% endunless %}{% endif %}{% endif %}
{% endfor %}
</ul>
