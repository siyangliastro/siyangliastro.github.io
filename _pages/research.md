---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
jump:
  - ["Observing programs", "observing-programs"]
  - ["JAGB", "jagb"]
  - ["TRGB", "trgb"]
  - ["Hubble constant", "h0"]
  - ["Instrumentation", "instrumentation"]
---

{% include base_path %}

## Observing programs


<ul class="cv-list">{% for e in site.data.cv.telescope %}<li><span>{{ e.note }}. <em>{{ e.title }}</em>.{% if e.chase %} Data for the CHASE spectral survey.{% endif %}</span></li>{% endfor %}</ul>

{% assign pubs = site.publications | sort: "date" | reverse %}
{% assign themes = "jagb|J-region asymptotic giant branch (JAGB)|jagb.jpg|Li et al. 2024|JAGB|Near-infrared color–magnitude diagram, with stellar populations labeled A–K|/publication/JAGB_Recon;trgb|Tip of the red giant branch (TRGB)|trgb.jpg|Li et al. 2023|TRGB|Fields (green) across NGC 4258|/publication/TRGB_CATs_N4258;h0|The Hubble constant and the distance ladder|h0.jpg|Li et al. 2025|Hubble constant|JWST fields (green) on six galaxies in the expanded sample|/publication/JAGB_2;instrumentation|Instrumentation| | |instrumentation| | " | split: ";" %}
{% for t in themes %}{% assign f = t | split: "|" %}
<section class="theme" id="{{ f[0] }}">
<h2>{{ f[1] }}</h2>
{% assign tkey = f[0] | strip %}{% assign summ = site.data.theme_summaries[tkey] %}{% if summ %}<p class="theme-summary">{{ summ }}</p>{% endif %}
{% assign fig = f[2] | strip %}{% if fig != "" %}<figure class="theme-fig"><img src="{{ base_path }}/images/highlights/{{ f[2] }}" alt="{{ f[5] }}. Figure from {{ f[3] }}" loading="lazy"><figcaption>{{ f[5] }}. From <a href="{{ base_path }}{{ f[6] }}">{{ f[3] }}</a>.</figcaption></figure>{% endif %}
{% assign tp = "" | split: "" %}{% assign tq = "" | split: "" %}{% for p in pubs %}{% if p.themes contains f[0] %}{% if p.authorship == "first" %}{% assign tp = tp | push: p %}{% else %}{% assign tq = tq | push: p %}{% endif %}{% endif %}{% endfor %}{% assign tp = tp | concat: tq %}
<ul class="pub-list">
{% for p in tp limit: 2 %}{% include pub-entry.html p=p %}{% endfor %}
</ul>
{% if tp.size > 2 %}<details class="more-pubs"><summary>{{ tp.size | minus: 2 }} more {{ f[4] }} papers</summary>
<ul class="pub-list">
{% for p in tp offset: 2 %}{% include pub-entry.html p=p %}{% endfor %}
</ul>
</details>{% endif %}
{% assign stu = tp | where_exp: "x", "x.students" %}{% if stu.size > 0 %}<p class="pub-note">† Student mentored by S. Li.</p>{% endif %}
</section>
{% endfor %}
