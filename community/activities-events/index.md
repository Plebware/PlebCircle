---
layout: default
title: "Activities & Events."
description: "Community activities, events, shared challenges and opportunities for members to participate together."
---

<div class="pw-home">
  <section class="pw-hero pw-hero-single"><div class="pw-hero-copy">
    <p class="pw-eyebrow">PlebCircle / Activities & Events</p><h1>Activities & Events.</h1>
    <p class="pw-hero-lead">Community activities, events, shared challenges and opportunities for members to participate together.</p>
    <div class="pw-actions">
      <a class="pw-button" href="{{ '/community/' | relative_url }}">Browse all PlebCircle sections →</a>
      <a class="pw-button pw-button-secondary" href="{{ '/' | relative_url }}">PlebCircle home</a>
    </div>
  </div></section>
  <section class="pw-section" aria-labelledby="section-reading">
    <div class="pw-section-head"><div><p class="pw-eyebrow">Community information and resources.</p><h2 id="section-reading">Latest in Activities & Events.</h2></div></div>
    {% assign project_section_path = page.path | remove: '/index.md' | append: '/' %}
    {% assign project_section_posts = '' | split: '' %}
    {% for post in site.posts %}{% if post.path contains project_section_path %}{% assign project_section_posts = project_section_posts | push: post %}{% endif %}{% endfor %}
    {% assign project_section_posts = project_section_posts | sort: 'date' | reverse %}
    {% if project_section_posts.size > 0 %}
      <div class="pw-article-grid">{% for post in project_section_posts %}
        <article class="pw-article-card"><span class="pw-article-mode">PlebCircle · Activities & Events</span><h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>{% if post.description %}<p>{{ post.description | escape }}</p>{% elsif post.excerpt %}<p>{{ post.excerpt | strip_html | truncate: 150 }}</p>{% endif %}<a class="pw-read-link" href="{{ post.url | relative_url }}">Read more →</a></article>
      {% endfor %}</div>
    {% else %}<p class="pw-section-intro">This section is ready for its first community articles and resources. New material filed here will appear automatically.</p>{% endif %}
  </section>
</div>
