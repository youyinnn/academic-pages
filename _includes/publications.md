<h2 id="publications">Publications</h2>

<p>First or co-first author of 4 papers; co-author of 5. <sup>*</sup> Equal contribution.</p>

{% comment %}
Based on the Minimal Light theme (_includes/publications.md).
Changes:
1. The theme loops over one list (site.data.publications.main);
   this file loops over the two lists "journal" and "conference".
2. The h2 above has no "publications-heading" class. That class sets a negative
   bottom margin, which makes the h2 overlap the h3 group heading that follows it here.
3. A "doi" field: it adds a DOI button. The title links to the paper's detail page when
   _publications/<id>.md exists, otherwise to the "pdf", otherwise to the DOI.
4. A "summary" field: one sentence shown under the venue line.
5. Compact entry layout. The theme puts the venue badge (and an optional teaser image) in a
   column on the left and the buttons on a line of their own. Here the badge sits before the
   title, the buttons follow the venue text, and there is no teaser image and no empty line
   between entries.
{% endcomment %}

<style>
/* Compact entries: undo the theme's badge column and its minimum entry height. */
/* More room after a group than between two entries, so the next heading stands apart.
   Padding, not margin: a margin here would collapse into the last entry's margin. */
.publications { padding-bottom: 1em; }
.publications ol.bibliography li { min-height: 0; margin-bottom: 1.15em; }
.publications ol.bibliography li .abbr { display: inline; position: static; height: auto; padding: 0; margin: 0 0.55em 0 0; }
.publications ol.bibliography li .abbr abbr { position: static; padding-left: 0.6em; padding-right: 0.6em; vertical-align: 0.14em; }
.publications ol.bibliography li .links { display: inline; margin-left: 0.35em; }
.publications ol.bibliography li .links a.btn { vertical-align: 0.1em; }
/* One-sentence summary under the venue line: smaller, italic, 60% black,
   the same look as \pubsummary in the LaTeX CV. */
.publications ol.bibliography li .summary {
  font-size: 0.89em;
  font-style: italic;
  color: #666666;
  margin: 0.2rem 0 0.3rem;
}
</style>

{% assign groups = "journal,conference" | split: "," %}
{% for group in groups %}

<h3>{{ group | capitalize }}</h3>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.publications[group] %}

<li>
{% assign detail = nil %}{% if link.id %}{% assign detail = site.publications | where: "slug", link.id | first %}{% endif %}
{% if detail %}{% assign paper_url = detail.url | prepend: "." %}{% elsif link.pdf %}{% assign paper_url = link.pdf %}{% elsif link.doi %}{% assign paper_url = "https://doi.org/" | append: link.doi %}{% else %}{% assign paper_url = nil %}{% endif %}
<div class="title">{% if link.conference_short %}<span class="abbr"><abbr class="badge badge-static">{{ link.conference_short }}</abbr></span>{% endif %}{% if paper_url %}<a href="{{ paper_url }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
<div class="author">{{ link.authors }}</div>
<div class="periodical"><em>{{ link.conference }}</em><span class="links">
{% if link.doi %}
<a href="https://doi.org/{{ link.doi }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">DOI</a>
{% endif %}
{% if link.pdf %}
<a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>
{% endif %}
{% if link.code %}
<a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Code</a>
{% endif %}
{% if link.page %}
<a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">Project Page</a>
{% endif %}
{% if link.bibtex %}
<a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">BibTex</a>
{% endif %}
{% if link.notes %}
<strong><i class="notes">{{ link.notes }}</i></strong>
{% endif %}
{% if link.others %}
{{ link.others }}
{% endif %}
</span></div>
{% if link.summary %}
<div class="summary">{{ link.summary }}</div>
{% endif %}
</li>

{% endfor %}

</ol>
</div>

{% endfor %}
