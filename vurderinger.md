---
layout: default
title: Vurderinger
description: Våre personlige vurderinger av landene vi besøker.
permalink: /vurderinger/
---

<section class="page-intro review-intro">
  <p class="eyebrow">Reiseinntrykk, på vår måte</p>
  <h1>Vurderinger</h1>
  <p class="page-subtitle">En oppsummering av stedene vi har opplevd på reisen.</p>
  <p class="review-disclaimer">Vurderingene er basert på vår personlige opplevelse og våre inntrykk fra reisen. De er subjektive og sier ikke nødvendigvis noe om hvordan andre vil oppleve landet.</p>
</section>

{% assign reviews = site.data.vurderinger %}
{% if reviews and reviews.size > 0 %}
  <section class="review-list" aria-label="Vurderinger av land">
    {% for review in reviews %}
      <details class="review-card">
        <summary class="review-card-summary">
          <div class="review-card-content">
            {% if review.test %}
              <p class="review-test-badge">Testdata – eksempeltall og kommentarer</p>
            {% endif %}
            <div class="review-card-title">
              <h2>
                {% if review.flag %}<span class="review-flag" aria-hidden="true">{{ review.flag }}</span>{% endif %}
                {{ review.country }}
              </h2>
              <span class="review-score">
                {% include review-die.html score=review.score %}
              </span>
            </div>
            <p class="review-summary">{{ review.summary }}</p>
            {% if review.tags and review.tags.size > 0 %}
              <div class="tags review-tags" aria-label="Stikkord">
                {% for tag in review.tags %}<span>{{ tag }}</span>{% endfor %}
              </div>
            {% endif %}
            {% if review.categories and review.categories.size > 0 %}
              <ul class="review-category-preview" aria-label="Kategoriscorer">
                {% for category in review.categories %}
                  {% if category.score %}
                    <li><span>{{ category.name }}</span><strong>{% include review-die.html score=category.score %}</strong></li>
                  {% endif %}
                {% endfor %}
              </ul>
            {% endif %}
            <dl class="review-stats">
              <div><dt>Dager</dt><dd>{{ review.days | default: "–" }}</dd></div>
              <div><dt>Byer besøkt</dt><dd>{{ review.cities | default: "–" }}</dd></div>
            </dl>
            <span class="review-expand-hint">Trykk for kommentarer <span aria-hidden="true">↓</span></span>
          </div>
        </summary>
        <div class="review-details">
          <h3>Kommentarer per kategori</h3>
          {% if review.categories and review.categories.size > 0 %}
            <dl class="review-categories">
              {% for category in review.categories %}
                <div class="review-category">
                  <dt>{{ category.name }}</dt>
                  {% if category.score %}<dd class="review-category-score">{% include review-die.html score=category.score %}</dd>{% endif %}
                  {% if category.comment %}<dd class="review-category-comment">{{ category.comment }}</dd>{% endif %}
                </div>
              {% endfor %}
            </dl>
          {% else %}
            <p class="review-empty-category">Kategoriomtaler kommer snart.</p>
          {% endif %}
        </div>
      </details>
    {% endfor %}
  </section>
{% else %}
  <section class="review-empty-state">
    <span class="review-empty-icon" aria-hidden="true">✦</span>
    <h2>Vurderingene kommer etter hvert</h2>
    <p>Her samler vi våre personlige inntrykk av landene vi besøker – med terningkast, stikkord og vurderinger av ulike kategorier.</p>
  </section>
{% endif %}
