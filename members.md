---
layout: default
title: Members
---

<div class="members-page">

<h2>Faculty</h2>

<div class="faculty-grid">
{% assign sorted_authors = site.pages | where_exp: "x", "x.layout == 'author'" | sort: "author_name" %}
{% for author in sorted_authors %}{% if author.role == "faculty" %}
  <div class="faculty-card">
    <img class="member-photo" src="{{ author.url | relative_url }}profile.jpg" alt="{{ author.author_name }}" onerror="this.onerror=null;this.src='{{ '/assets/images/member-placeholder.svg' | relative_url }}'" />
    <a class="faculty-name" href="{{ author.url | relative_url }}">{{ author.author_name }}</a>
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
  {% assign author = site.pages | where_exp: "x", "x.layout == 'author'" | where_exp: "x", "x.author_name == t.author or x.aliases contains t.author" | first %}
  {% if author %}{% if author.role != "faculty" %}{% unless seen contains author.author_name %}
    {% assign seen = seen | push: author.author_name %}
    {% assign names = author.aliases | push: author.author_name %}
    {% assign mine = "" | split: "" %}
    {% for u in theses_newest_first %}{% for n in names %}{% if u.author == n %}{% assign mine = mine | push: u %}{% break %}{% endif %}{% endfor %}{% endfor %}
    {% assign mine_by_year = mine | sort: "year" %}
    <div class="alumni-card">
      <div class="alumni-head">
        <img class="member-avatar" src="{{ author.url | relative_url }}profile.jpg" alt="" onerror="this.onerror=null;this.src='{{ '/assets/images/member-placeholder.svg' | relative_url }}'" />
        <a class="alumni-name" href="{{ author.url | relative_url }}">{{ author.author_name }}</a>
      </div>
      <div class="thesis-badges">
      {% for u in mine_by_year %}{% if u.type contains "PhD" %}{% assign degree = "PhD" %}{% assign css = "degree degree-phd" %}{% else %}{% assign degree = "MSc" %}{% assign css = "degree" %}{% endif %}{% if u.pdf_url %}<a class="{{ css }}" href="{{ u.pdf_url }}" target="_blank" title="{{ u.title | escape }}">{{ degree }} {{ u.year }}</a>{% else %}<span class="{{ css }}" title="{{ u.title | escape }}">{{ degree }} {{ u.year }}</span>{% endif %}{% endfor %}
      </div>
    </div>
  {% endunless %}{% endif %}{% endif %}
{% endfor %}
</div>

</div>
