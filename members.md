---
layout: default
title: Members
---

<div class="members-page">

<h2>Faculty</h2>

<div class="faculty-grid">
{% assign sorted_authors = site.authors | sort: "name" %}
{% for author in sorted_authors %}{% if author.role == "faculty" %}
  <div class="faculty-card">
    <a class="faculty-name" href="{{ author.url | relative_url }}">{{ author.name }}</a>
    {% if author.position %}<span class="role-badge">{{ author.position }}</span>{% endif %}
    <div class="profile-links">
      {% if author.homepage %}<a href="{{ author.homepage }}">Homepage</a>{% endif %}
      {% if author.dblp %}<a href="{{ author.dblp }}">DBLP</a>{% endif %}
      {% if author.lattes %}<a href="{{ author.lattes }}">Lattes</a>{% endif %}
      {% if author.csindexbr %}<a href="{{ author.csindexbr }}">CSIndexbr</a>{% endif %}
    </div>
  </div>
{% endif %}{% endfor %}
</div>

<h2>Alumni</h2>

<div class="alumni-grid">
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
    <div class="alumni-card">
      <a class="alumni-name" href="{{ author.url | relative_url }}">{{ author.name }}</a>
      <div class="thesis-badges">
      {% for u in mine_by_year %}{% if u.type contains "PhD" %}{% assign degree = "PhD" %}{% assign css = "degree degree-phd" %}{% else %}{% assign degree = "MSc" %}{% assign css = "degree" %}{% endif %}{% if u.pdf_url %}<a class="{{ css }}" href="{{ u.pdf_url }}" target="_blank" title="{{ u.title | escape }}">{{ degree }} {{ u.year }}</a>{% else %}<span class="{{ css }}" title="{{ u.title | escape }}">{{ degree }} {{ u.year }}</span>{% endif %}{% endfor %}
      </div>
    </div>
  {% endunless %}{% endif %}{% endif %}
{% endfor %}
</div>

</div>
