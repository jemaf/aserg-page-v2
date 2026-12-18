---
layout: default
title: Members
---

<div class="members-page">

<h2>Faculty</h2>

<div class="member-grid">
{% assign all_authors = site.pages | where_exp: "x", "x.layout == 'author'" | sort: "author_name" %}
{% assign current_authors = all_authors | where_exp: "x", "x.alumni != true" %}
{% assign coordinators = current_authors | where_exp: "x", "x.role == 'faculty'" | where_exp: "x", "x.position == 'Coordinator'" %}
{% assign other_faculty = current_authors | where_exp: "x", "x.role == 'faculty'" | where_exp: "x", "x.position != 'Coordinator'" %}
{% assign faculty_list = coordinators | concat: other_faculty %}
{% for author in faculty_list %}
  {% include member_card.html member=author %}
{% endfor %}
</div>

{% assign group_postdoc = current_authors | where_exp: "x", "x.role == 'postdoc'" %}
{% if group_postdoc.size > 0 %}
<h2>Post-docs</h2>

<div class="member-grid">
{% for author in group_postdoc %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

{% assign group_phd = current_authors | where_exp: "x", "x.role == 'phd'" %}
{% if group_phd.size > 0 %}
<h2>PhD students</h2>

<div class="member-grid">
{% for author in group_phd %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

{% assign group_msc = current_authors | where_exp: "x", "x.role == 'msc'" %}
{% if group_msc.size > 0 %}
<h2>MSc students</h2>

<div class="member-grid">
{% for author in group_msc %}
  {% include member_card.html member=author %}
{% endfor %}
</div>
{% endif %}

{% assign group_undergrad = current_authors | where_exp: "x", "x.role == 'undergrad'" %}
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
  {% assign author = site.pages | where_exp: "x", "x.layout == 'author'" | where_exp: "x", "x.author_name == t.author" | first %}
  {% unless author %}{% assign author = site.pages | where_exp: "x", "x.layout == 'author'" | where_exp: "x", "x.aliases contains t.author" | first %}{% endunless %}
  {% if author %}{% unless seen contains author.author_name %}{% if author.alumni == true or author.role == nil %}
    {% assign seen = seen | push: author.author_name %}
    {% assign names = author.aliases | push: author.author_name %}
    {% assign mine = "" | split: "" %}
    {% for u in theses_newest_first %}{% for n in names %}{% if u.author == n %}{% assign mine = mine | push: u %}{% break %}{% endif %}{% endfor %}{% endfor %}
    {% assign mine_by_year = mine | sort: "year" %}
    {% include alumni_card.html member=author theses=mine_by_year %}
  {% endif %}{% endunless %}{% endif %}
{% endfor %}
{% assign empty_list = "" | split: "" %}
{% for author in all_authors %}{% if author.alumni == true %}{% unless seen contains author.author_name %}
  {% assign seen = seen | push: author.author_name %}
  {% include alumni_card.html member=author theses=empty_list %}
{% endunless %}{% endif %}{% endfor %}
</div>

</div>
