---
layout: default
---

<section class="hero">
  <img class="photo" src="{{ site.author.photo | relative_url }}" alt="Photo of {{ site.author.name }}">
  <div>
    <h1>{{ site.author.name }}</h1>
    <p class="affil">PhD Candidate, {{ site.author.affiliation }}</p>
    <p class="links">
      <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a> ·
      <a href="{{ site.author.linkedin }}">LinkedIn</a> ·
      <a href="{{ site.author.scholar }}">Google Scholar</a>
    </p>
  </div>
</section>

<!-- Edit this bio freely; it is plain Markdown. -->
I am a PhD candidate in Computer Science at the University of Massachusetts Amherst. My research spans several topics including large language models, safe and aligned generative models, secure code generation and remote sensing. My PhD dissertation explores building machine learning tools to quantify anthropogenic activity using Synthetic Aperture Radar (SAR) time series at scale. Before graduate school, I spent five years as a software engineer at IBM Research, and I have completed three research internships at Amazon. I am entering the 2027 job market seeking for Research and Applied Scientist roles.

## News {#news}

<ul class="news">
{% for item in site.data.news %}
  <li><span class="date">{{ item.date }}</span><span>{{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</span></li>
{% endfor %}
</ul>

## Publications {#publications}

<p class="muted">Full list on <a href="{{ site.author.scholar }}">Google Scholar</a>.</p>
<ol class="pubs">
{% for p in site.data.publications %}
  <li>
    <span class="ptitle">{% if p.link %}<a href="{{ p.link }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</span><br>
    <span class="authors">{{ p.authors | replace: 'S Osebe', '<strong>S Osebe</strong>' }}</span><br>
    <em>{{ p.venue }}</em>{% if p.note %} <span class="badge">{{ p.note }}</span>{% endif %}
    {% if p.pdf %} <a class="btn" href="{{ p.pdf }}">PDF</a>{% endif %}
  </li>
{% endfor %}
</ol>

## Awards {#awards}

<ul class="dated">
{% for a in site.data.awards %}
  <li><span class="date">{{ a.year }}</span><span>{{ a.title }}</span></li>
{% endfor %}
</ul>

## Talks {#talks}

<ul class="dated">
{% for t in site.data.talks %}
  <li><span class="date">{{ t.date }}</span><span>{{ t.type }}: <strong>{{ t.title }}</strong>, {{ t.venue }}</span></li>
{% endfor %}
</ul>

## Patents {#patents}

<ul class="dated">
{% for p in site.data.patents %}
  {% assign num = p.number | split: ' ' | first %}
  <li><span class="date">{{ p.date }}</span><span><a href="https://patents.google.com/patent/{{ num }}/en"><strong>{{ p.title }}</strong></a><br><span class="muted">{{ p.number }} · {{ p.assignee }}</span>{% if p.status == 'Granted' %} <span class="badge">Granted</span>{% endif %}</span></li>
{% endfor %}
</ul>
