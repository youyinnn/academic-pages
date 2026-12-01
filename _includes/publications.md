<h2 id="publications">Publications</h2>

{% comment %}
Copied from the Minimal Light theme (_includes/publications.md).
Four changes:
1. The theme loops over one list (site.data.publications.main);
   this file loops over the two lists "journal" and "conference".
2. The h2 above has no "publications-heading" class. That class sets a negative
   bottom margin, which makes the h2 overlap the h3 group heading that follows it here.
3. The style rule below.
4. A "doi" field: it adds a DOI button, and the title links to the DOI when no "pdf" is set.
5. A "summary" field: one sentence shown under the venue line.
{% endcomment %}

<style>
/* Entries without a teaser image: give the badge column one fixed width,
   so that the titles of all entries start at the same position.
   Only above 480px, where the theme lays out badge and text side by side. */
@media screen and (min-width: 481px) {
  .publications ol.bibliography li .abbr.no-teaser { flex: 0 0 100px; }
}
/* One-sentence summary under the venue line: small, italic, 60% black,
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
<div class="pub-row">
<div class="col-sm-3 abbr{% unless link.image %} no-teaser{% endunless %}">
{% if link.image %}
<img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="{{ link.title | strip_html | escape }}" loading="lazy">
{% endif %}
{% if link.conference_short %}
<abbr class="badge{% unless link.image %} badge-static{% endunless %}">{{ link.conference_short }}</abbr>
{% endif %}
</div>
<div class="col-sm-9">
{% if link.pdf %}{% assign paper_url = link.pdf %}{% elsif link.doi %}{% assign paper_url = "https://doi.org/" | append: link.doi %}{% else %}{% assign paper_url = nil %}{% endif %}
<div class="title">{% if paper_url %}<a href="{{ paper_url }}">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
<div class="author">{{ link.authors }}</div>
<div class="periodical"><em>{{ link.conference }}</em></div>
{% if link.summary %}
<div class="summary">{{ link.summary }}</div>
{% endif %}
<div class="links">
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
</div>
</div>
</div>
</li>
<br>

{% endfor %}

</ol>
</div>

{% endfor %}
