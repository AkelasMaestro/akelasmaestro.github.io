---
share: true
layout: default
title: home
order: 1
---

<h2>Welcome!</h2>

<p>
This website is dedicated to my late father. I post things I think are cool and would have liked to share with him. Feel free to poke around; if you like something, you're welcome to email me. Read the
<a href="{% link about.md %}">about page</a> if you feel so inclined. 
</p>

<h3>Thought of the Day</h3>

{% assign daily = site.posts | where: "categories", "daily-thought" | first %}
<p>
{{ daily.excerpt }}
</p>

<p>
For previous daily thoughts
<a href="{% link _posts/2026-04-08-daily-blog.md %}">click here</a>.
</p>

<h3>Featured Post</h3>

{% assign featured_post = site.posts | where: "title", "Have a Good Wallet" | first %}
<p>
<a href="{{ featured_post.url }}">{{ featured_post.title }}</a>
<span class="postDate">{{ featured_post.date | date: "%Y-%m-%d" }}. </span> <br>
{{ featured_post.excerpt | strip_html }}
</p>

<h3>Latest Posts:</h3>

{% for post in site.posts limit:5 %}
  {% unless post.path == "_posts/2026-04-08-daily-blog.md" %}
  <p>
  <a href="{{ post.url }}">{{ post.title }}</a>
  <span class="postDate">{{ post.date | date: "%Y-%m-%d" }}.</span> <br>
  {{ post.excerpt | strip_html }}
  </p>
  {% endunless %}
{% endfor %}

<h3>Utilities</h3>
<p>
<a href="spinner.html">Game Weekend Spinners</a><br>
<a href="HotDiceTracker.html">Hot Dice!</a>
</p>

