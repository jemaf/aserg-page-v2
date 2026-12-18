---
layout: default
title: Members
---

<div class="members-page">

<h2>Faculty</h2>

<div class="member-grid">
{% assign all_authors = site.pages | where_exp: "x", "x.layout == 'author'" | sort: "author_name" %}
{% assign coordinators = all_authors | where_exp: "x", "x.role == 'faculty'" | where_exp: "x", "x.position == 'Coordinator'" %}
{% assign other_faculty = all_authors | where_exp: "x", "x.role == 'faculty'" | where_exp: "x", "x.position != 'Coordinator'" %}
{% assign faculty_list = coordinators | concat: other_faculty %}
{% for author in faculty_list %}
  {% include member_card.html member=author %}
{% endfor %}
</div>

{% assign group_postdoc = all_authors | where_exp: "x", "x.role == 'postdoc'" %}
{% if group_postdoc.size > 0 %}
<h2>Post-docs</h2>

<div class="member-grid">
{% for author in group_postdoc %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

{% assign group_phd = all_authors | where_exp: "x", "x.role == 'phd'" %}
{% if group_phd.size > 0 %}
<h2>PhD students</h2>

<div class="member-grid">
{% for author in group_phd %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

{% assign group_msc = all_authors | where_exp: "x", "x.role == 'msc'" %}
{% if group_msc.size > 0 %}
<h2>MSc students</h2>

<div class="member-grid">
{% for author in group_msc %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

{% assign group_undergrad = all_authors | where_exp: "x", "x.role == 'undergrad'" %}
{% if group_undergrad.size > 0 %}
<h2>Undergraduate students</h2>

<div class="member-grid">
{% for author in group_undergrad %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

<h2>Alumni</h2>

<div class="alumni-grid">
{% assign seen = "" | split: "" %}
{% assign theses_newest_first = site.theses | sort: "year" | reverse %}
{% for t in theses_newest_first %}
  {% assign author = site.pages | where_exp: "x", "x.layout == 'author'" | where_exp: "x", "x.author_name == t.author or x.aliases contains t.author" | first %}
  {% if author %}{% if author.role != "faculty" and author.role != "postdoc" and author.role != "phd" and author.role != "msc" and author.role != "undergrad" %}{% unless seen contains author.author_name %}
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
