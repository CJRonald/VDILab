---
# old single-page site URLs
redirect_from:
  - /index-en.html
---

<div class="hero" markdown="1">

# Visual-Driven Intelligence for Surgery

**VDI Lab** is a clinical AI group at the Chang Gung Memorial Hospital Burn Center, Linkou.
We develop quantitative measurement methods and AI models, using image analysis, natural language processing and multimodal learning, for bedside use across burn care, rhinoplasty, craniofacial and microsurgical reconstruction.

</div>

{% include section.html %}

<h2 class="home-heading">The Questions</h2>

<div class="questions">
  <div class="question">
    <h3>Can we measure what is judged by eye?</h3>
    <p>Burn area and depth, and nasal form before and after surgery, measured from clinical photographs.</p>
  </div>
  <div class="question">
    <h3>Can we predict complications early?</h3>
    <p>Inhalation injury, bad splits in orthognathic surgery, and free-flap circulation.</p>
  </div>
  <div class="question">
    <h3>Will it hold up at the bedside?</h3>
    <p>Patient-level validation, and public demos that anyone can test.</p>
  </div>
</div>

<a class="more" href="{{ "/research/" | relative_url }}">Research &rarr;</a>

{% include section.html %}

<div class="home-news">
  <div class="section-head">
    <h2>News</h2>
    <a class="more" href="{{ "/news/" | relative_url }}">View all news &rarr;</a>
  </div>
  <ul class="news-list">
    {% for post in site.posts limit: 4 %}
      <li class="news-row">
        <time class="news-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %Y" }}</time>
        <div class="news-body">
          <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
          <p>{{ post.excerpt | strip_html | strip | truncatewords: 32 }}</p>
        </div>
      </li>
    {% endfor %}
  </ul>
</div>

{% include section.html %}

<div class="join">
  <h2>Join Us</h2>
  <p><strong>Work on clinically grounded AI problems.</strong> We welcome medical students, residents and graduate students in computer science or biomedical informatics. Email us with a short CV and the kind of project you would like to work on.</p>
  <a class="more" href="{{ "/opportunities/" | relative_url }}">Explore opportunities &rarr;</a>
</div>

{% include section.html %}

<div class="partners">
  <a href="https://www.cgmh.org.tw/eng" target="_blank" rel="noopener" title="Chang Gung Memorial Hospital"><img src="{{ "/images/logos/cgmh.png" | relative_url }}" alt="Chang Gung Memorial Hospital" style="height: 26px"></a>
  <a href="https://www.nycu.edu.tw/" target="_blank" rel="noopener" title="National Yang Ming Chiao Tung University"><img src="{{ "/images/logos/nycu.png" | relative_url }}" alt="National Yang Ming Chiao Tung University" style="height: 54px"></a>
</div>
