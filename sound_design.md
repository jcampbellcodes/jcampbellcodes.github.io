---
layout: page
title: Sound design
description: Professional and academic sound design and composition projects by Jack Campbell.
permalink: /sound_design/
hidden: true
intro: Just some sound design stuff I did back in school. I don't do much of this type of work anymore, but keeping this here for fun. My favorite is the Evil Dead re-design. :)
---

<ul class="projects" markdown="0">
{% for project in site.sound_design %}
<li><a href="{{ site.baseurl }}{{ project.url }}"><img src="{{ project.thumb }}" alt="" loading="lazy">{{ project.title }}</a><span>{{ project.description }}</span></li>
{% endfor %}
</ul>
