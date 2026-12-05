---
layout: archive
title: "Gallery"
permalink: /gallery/
author_profile: true
gallery_photos:
  - date: "2026-11-23"
    image: "/images/gallery/phd-defense-2026-presentation.jpg"
    title: "Ph.D. Dissertation Defense"
    caption: "Presenting my research on secure, safe, and resilient multi-agent systems, energy-aware control, and battery state-of-charge estimation at Purdue University."
    alt: "A presenter at a lectern between two screens showing research slides during a Ph.D. defense."
  - date: "2026-11-23"
    image: "/images/gallery/phd-defense-2026-group.jpg"
    title: "After the Defense"
    caption: "A group photo following the successful defense of my Ph.D. dissertation at Purdue University."
    alt: "A group posing in front of two screens displaying the Ph.D. defense title."
    focus: "bottom"
  - date: "2026-10-29"
    image: "/images/gallery/mecc-2026-canyon.jpg"
    title: "Arizona Scenery"
    caption: "A canyon view during my trip to Arizona for MECC 2026."
    alt: "A wide canyon landscape beneath a blue sky with wispy clouds."
    focus: "bottom"
  - date: "2026-10-28"
    image: "/images/gallery/mecc-2026-group.jpg"
    title: "MECC 2026 Gathering"
    caption: "A group photo at the Modeling, Estimation and Control Conference in Phoenix, Arizona."
    alt: "Conference attendees posing together around a colorful MECC 2026 photo frame."
  - date: "2026-10-27"
    image: "/images/gallery/mecc-2026-presentation.jpg"
    title: "Presenting at MECC 2026"
    caption: "Presenting my work on Koopman-based state-of-charge observer design for lithium-ion batteries using an LMI-based framework."
    alt: "A presenter standing at a lectern beside the title slide of a talk on Koopman-based battery state-of-charge observer design."
  - date: "2026-10"
    image: "/images/gallery/mecc-2026-selfie.jpg"
    title: "Moments at MECC 2026"
    caption: "With fellow attendees at the conference venue in Phoenix, Arizona."
    alt: "Three conference attendees taking a selfie in front of the MECC 2026 photo frame."
    focus: "bottom"
# Use quoted dates: YYYY-MM-DD, or YYYY-MM when the exact day is unknown.
# Newest dates appear first. Photos on the same date follow the order above.
# Month-only entries follow the dated photos within that month.
# Optional focus: "bottom" keeps subjects near the bottom visible in the thumbnail.
---

<style>
.gallery-page { --gallery-accent: #17675f; --gallery-ink: #253b40; --gallery-muted: #58666a; color: var(--gallery-ink); }
.gallery-page, .gallery-page * { box-sizing: border-box; }
.gallery-page .gallery-intro { margin: 0 0 1.6rem; padding-bottom: 1.25rem; border-bottom: 1px solid #dce3e2; max-width: none; font-size: .95em; line-height: 1.75; }
.gallery-page .gallery-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.35rem; list-style: none; margin: 0; padding: 0; }
.gallery-page .gallery-card { min-width: 0; margin: 0; padding: 0; overflow: hidden; border: 1px solid #dfe8e4; border-radius: 6px; background: #fff; }
.gallery-page .gallery-figure { display: block; width: 100%; margin: 0; }
.gallery-page .gallery-open { display: block; width: 100%; color: var(--gallery-accent); background: #eef3f1; }
.gallery-page .gallery-open:focus-visible { outline: 3px solid var(--gallery-accent); outline-offset: -3px; }
.gallery-page .gallery-open img { display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; object-fit: cover; border: 0; border-radius: 0; margin: 0; box-shadow: none; }
.gallery-page .gallery-open img.gallery-focus-bottom { object-position: center bottom; }
.gallery-page .gallery-open:hover img { box-shadow: none; opacity: .94; }
.gallery-page .gallery-caption { display: block; margin: 0; padding: .85rem 1rem 1rem; color: var(--gallery-muted); font-family: inherit; font-size: inherit; }
.gallery-date { display: block; margin: 0; color: var(--gallery-accent); font-size: .66em; font-weight: 600; font-variant-numeric: tabular-nums; line-height: 1.6; }
.gallery-page .gallery-photo-title { padding: 0; margin: .35rem 0 0; border: 0; color: var(--gallery-ink); font-size: .92em; line-height: 1.5; }
.gallery-page .gallery-photo-description { margin: .4rem 0 0; color: var(--gallery-muted); font-size: .76em; line-height: 1.7; overflow-wrap: anywhere; }
.gallery-page .gallery-empty { padding: 2.4rem 1.25rem; border: 1px solid #dfe8e4; border-radius: 6px; background: #f8fbfa; text-align: center; }
.gallery-empty svg { display: block; width: 150px; height: 112px; margin: 0 auto 1rem; }
.gallery-page .gallery-empty-title { margin: 0 0 .5rem; padding: 0; border: 0; font-size: 1.05em; line-height: 1.5; }
.gallery-page .gallery-empty-note { margin: 0; color: var(--gallery-muted); font-size: .8em; line-height: 1.7; }
@media (max-width: 700px) {
  .gallery-page .gallery-grid { grid-template-columns: minmax(0, 1fr); gap: 1rem; }
  .gallery-page .gallery-intro { font-size: .94em; }
  .gallery-date { font-size: .76em; }
  .gallery-page .gallery-photo-title { font-size: 1em; }
  .gallery-page .gallery-photo-description { font-size: .86em; }
  .gallery-page .gallery-empty { padding: 1.8rem 1rem; }
  .gallery-page .gallery-empty-note { font-size: .87em; }
}
@media print {
  .gallery-card { break-inside: avoid; }
}
</style>

<div class="gallery-page" id="gallery-page">
  <p class="gallery-intro">A collection of moments from research and everyday life.</p>
  {% assign gallery_dates = page.gallery_photos | map: 'date' | uniq | sort | reverse %}
  {% if page.gallery_photos.size > 0 %}
  <ol class="gallery-grid" aria-label="Photos, newest first" role="list">
    {% for gallery_date in gallery_dates %}
    {% assign dated_photos = page.gallery_photos | where: 'date', gallery_date %}
    {% for photo in dated_photos %}
    {% assign photo_alt = photo.alt | default: photo.caption | default: photo.title | default: 'Gallery photograph' %}
    {% assign photo_date_value = photo.date %}
    {% assign photo_date_format = '%B %-d, %Y' %}
    {% if photo.date.size == 7 %}
      {% assign photo_date_value = photo.date | append: '-01' %}
      {% assign photo_date_format = '%B %Y' %}
    {% endif %}
    {% assign photo_date_label = photo_date_value | date: photo_date_format %}
    <li class="gallery-card">
      <figure class="gallery-figure">
        <a class="gallery-open image-popup" href="{{ photo.image | relative_url | escape }}" title="{{ photo_date_label }}" target="_blank" rel="noopener noreferrer" aria-label="View full-size photo: {{ photo_alt | escape }}">
          <img{% if photo.focus == 'bottom' %} class="gallery-focus-bottom"{% endif %} src="{{ photo.image | relative_url | escape }}" alt="{{ photo_alt | escape }}" loading="lazy" decoding="async">
        </a>
        <figcaption class="gallery-caption">
          <time class="gallery-date" datetime="{{ photo.date | escape }}">{{ photo_date_label }}</time>
          {% if photo.title and photo.title != '' %}<h2 class="gallery-photo-title">{{ photo.title | escape }}</h2>{% endif %}
          {% if photo.caption and photo.caption != '' %}<p class="gallery-photo-description">{{ photo.caption | escape }}</p>{% endif %}
        </figcaption>
      </figure>
    </li>
    {% endfor %}
    {% endfor %}
  </ol>
  {% else %}
  <section class="gallery-empty" aria-labelledby="gallery-empty-title">
    <svg viewBox="0 0 150 112" fill="none" aria-hidden="true" focusable="false">
      <rect x="23" y="13" width="104" height="78" rx="5" transform="rotate(-8 23 13)" fill="#e1eee8" stroke="#a8c8bd" stroke-width="1.5"/>
      <rect x="28" y="23" width="104" height="78" rx="5" fill="white" stroke="#17675f" stroke-width="1.5"/>
      <rect x="36" y="31" width="88" height="50" rx="2" fill="#edf5f1"/>
      <circle cx="106" cy="45" r="7" fill="#d4ad63"/>
      <path d="M36 74L59 49L82 71L95 59L124 81H36V74Z" fill="#c1dacf"/>
      <path d="M36 81L59 57L81 81" stroke="#17675f" stroke-width="1.5" stroke-linejoin="round"/>
      <path d="M39 91H76M83 91H99" stroke="#adc5bc" stroke-width="2" stroke-linecap="round"/>
    </svg>
    <h2 class="gallery-empty-title" id="gallery-empty-title">Moments, collected here.</h2>
    <p class="gallery-empty-note">Photos coming soon.</p>
  </section>
  {% endif %}
</div>

