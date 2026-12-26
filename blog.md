---
layout: default
title: Audio programming blog
permalink: /blog/
description: Posts on building guitar pedals, synthesizers, embedded systems and game audio.
---

<header class="post-header">
  <h1 class="post-title">Tech posts</h1>
  <p class="post-description">Aside from writing music, I also build music gear for a living. Here are some posts I've made about it over the years: guitar pedals, synthesizers, embedded systems, game development. I hope this helps some folks!</p>
</header>

<ul class="post-list">
    {% for post in site.posts %}
      <li>
        <h2><a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a></h2>
        <p class="post-meta">{{ post.date | date: '%B %-d, %Y' }}</p>
        <p>{{ post.description }}</p>
      </li>
    {% endfor %}
</ul>
