---
layout: page
hide_title: true
title: about
masthead: ["I build", "infra-", "structure"]
permalink: /
# subtitle: <a href="https://cloud.google.com/">Google</a>

profile:
  align: right
  image: website-photo.png
  image_circular: false # crops the image to make it circular

news: false # hides recent updates
latest_posts: true  # includes a list of the newest posts
selected_papers: false # hides research on the homepage
social: false # hides social icons at the bottom of the page
---

Hey, I'm Satpreet. I'm a programmer who builds infrastructure and backend systems. I learned my engineering chops at [Google Cloud](https://cloud.google.com/distributed-cloud-air-gapped) building portable data centers (around 40kg each, light enough for two people to carry). Then I took a detour into research and studied causality from a programming language perspective using formal methods at the [Vachani School of Advanced Computing](https://www.ashoka.edu.in/vachani-school-of-advanced-computing/).

I believe in computational kindness: explaining ideas in their simplest form. I love writing explainers. You might enjoy my essay, [What does a language for a Turing machine represent?]({{ '/blog/2026/what-does-a-language-for-a-turing-machine-represent/' | relative_url }}).

<div class="hiring-sign" data-hiring-sign>
  <span class="hiring-sign__string" aria-hidden="true"></span>
  <button type="button" class="hiring-sign__board" aria-expanded="false" aria-controls="hiring-sign-panel">Hire me</button>
  <span class="hiring-sign__tooltip" id="hiring-sign-panel" role="region" aria-label="Looking for roles">I'm looking for new opportunities in infrastructure and systems. Say <a href="{{ '/contact/' | relative_url }}" class="hiring-sign__link">hi</a> if you're hiring.</span>
</div>

<script>
(() => {
  const sign = document.querySelector('[data-hiring-sign]');
  if (!sign) return;
  const button = sign.querySelector('.hiring-sign__board');

  const setOpen = (open) => {
    sign.classList.toggle('is-open', open);
    button.setAttribute('aria-expanded', String(open));
  };

  button.addEventListener('click', (e) => {
    e.stopPropagation();
    setOpen(!sign.classList.contains('is-open'));
  });

  document.addEventListener('click', (e) => {
    if (!sign.contains(e.target)) setOpen(false);
  });

  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') setOpen(false);
  });
})();
</script>



<!-- 
Link to your social media connections, too. This theme is set up to use [Font Awesome icons](http://fortawesome.github.io/Font-Awesome/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them. -->
