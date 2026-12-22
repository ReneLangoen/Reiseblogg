---
layout: default
title: Vurderinger
description: Våre personlige vurderinger av landene vi besøker.
permalink: /vurderinger/
---

<section class="page-intro review-intro">
  <h1>Vurderinger</h1>
  <p class="page-subtitle">En oppsummering av stedene vi har opplevd på reisen. Vurderingene er basert på vår personlige subjektive opplevelse og våre inntrykk fra reisen. </p>
</section>

{% assign reviews = site.data.vurderinger %}
{% if reviews and reviews.size > 0 %}
  <section class="review-list" aria-label="Vurderinger av land">
    {% for review in reviews %}
      {% assign score_sum = 0 %}
      {% assign score_count = 0 %}
      {% for category in review.categories %}
        {% assign category_score = category.score | plus: 0 %}
        {% if category_score >= 1 and category_score <= 6 %}
          {% assign score_sum = score_sum | plus: category_score %}
          {% assign score_count = score_count | plus: 1 %}
        {% endif %}
      {% endfor %}
      <article class="review-card">
        <div class="review-card-body">
          <div class="review-card-content">
            <div class="review-card-title">
              {% assign country_key = review.country | strip | downcase %}
              {% assign country_flag = site.data.landflagg[country_key] %}
              <h2>
                {% if country_flag %}
                  <span class="review-flag" aria-hidden="true">{{ country_flag }}</span>
                {% else %}
                  <span class="review-flag" role="img" aria-label="Flagg ikke funnet" title="Flagg ikke funnet i landlisten">⚐</span>
                {% endif %}
                {{ review.country | escape }}
              </h2>
              <span class="review-score">
                <span>Total:&nbsp;</span>
                {% if score_count > 0 %}
                  {% assign average = score_sum | times: 1.0 | divided_by: score_count | round: 1 %}
                  {% assign formatted_average = average | replace: ".", "," %}
                  <span aria-label="Gjennomsnitt {{ formatted_average }} av 6">{{ formatted_average }}/6</span>
                {% else %}
                  <span aria-label="Ingen kategorier er vurdert">–</span>
                {% endif %}

              </span>
            </div>
            {% if review.summary and review.summary != "" %}
              <p class="review-summary">{{ review.summary }}</p>
            {% endif %}
            <div class="review-highlights">
              <div>
                <strong>Positivt</strong>
                {% assign positive_text = review.positive | join: "" | strip %}
                {% if positive_text != "" %}
                  <ul>
                    {% for item in review.positive limit: 3 %}{% if item != nil and item != "" %}<li>{{ item | escape }}</li>{% endif %}{% endfor %}
                  </ul>
                {% else %}
                  <p>Ikke fylt ut ennå.</p>
                {% endif %}
              </div>
              <div>
                <strong>Negativt</strong>
                {% assign negative_text = review.negative | join: "" | strip %}
                {% if negative_text != "" %}
                  <ul>
                    {% for item in review.negative limit: 3 %}{% if item != nil and item != "" %}<li>{{ item | escape }}</li>{% endif %}{% endfor %}
                  </ul>
                {% else %}
                  <p>Ikke fylt ut ennå.</p>
                {% endif %}
              </div>
            </div>
            {% if review.categories and review.categories.size > 0 %}
              <ul class="review-category-preview" aria-label="Kategoriscorer">
                {% for category in review.categories %}
                  <li><span>{{ category.name }}</span><strong>{% include review-die.html score=category.score %}</strong></li>
                {% endfor %}
              </ul>
            {% endif %}
            <div class="review-footer">
              <dl class="review-stats">
                <div><dt>Dager</dt><dd>{{ review.days | default: "–" }}</dd></div>
                <div><dt>Byer besøkt</dt><dd>{{ review.cities | default: "–" }}</dd></div>
              </dl>
              <details class="review-comment">
                <summary class="review-expand-hint">Trykk for kommentar <span aria-hidden="true">↓</span></summary>
                <div class="review-details">
                  {% if review.comment and review.comment != "" %}
                    <p>{{ review.comment | escape | newline_to_br }}</p>
                  {% else %}
                    <p class="review-empty-comment">Kommentar kommer snart.</p>
                  {% endif %}
                </div>
              </details>
            </div>
          </div>
        </div>
      </article>
    {% endfor %}
  </section>
{% else %}
  <section class="review-empty-state">
    <span class="review-empty-icon" aria-hidden="true">✦</span>
    <h2>Vurderingene kommer etter hvert</h2>
    <p>Her samler vi våre personlige inntrykk av landene vi besøker – med terningkast, stikkord og vurderinger av ulike kategorier.</p>
  </section>
{% endif %}
