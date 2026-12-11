---
# You don't need to edit this file, it's empty on purpose.
# Edit theme's home layout instead if you wanna make some changes
# See: https://jekyllrb.com/docs/themes/#overriding-theme-defaults
layout: single
author_profile: true
sidebar:
  - text: "[Computational Linguistics Group](https://www.rug.nl/research/clcg/research/cl/)"
  - text: "[Multimodality and AI Group](https://www.rug.nl/jantina-tammes-school/community/themes/foundations-of-ai/multimodality-and-ai/)"
---

Hi there! I am a second year PhD student at the [Center for Language and Cognition (CLCG)](https://www.rug.nl/research/clcg/?lang=en), University of Groningen, supervised by [Dr. Federico Pianzola](https://federicopianzola.me/portfolio/) and [Dr. Janina Wildfeuer](http://janinawildfeuer.de/index.html). My current research focuses on computational narrative analysis of [webtoons](https://en.wikipedia.org/wiki/Webtoon). I am also broadly interested in applying natural language processing and computer vision to multimodal communication research and to larger questions across the humanities. 

Previously, I received a BA in Translation Studies, an MA in Digital Humanities, and worked as a research assistant on the [GOLEM Project](https://golemlab.eu/) (Graphs and Ontologies for Literary Evolution Models, funded by the European Research Council (ERC StG)).

Collaborations, feedback, or chats are all welcome. Feel free to email me!


## News
### 2026
- *11 December, 2026.* Our abstract was accepted at ICOM 2027 at University of Helsinki, Finland. We will present "Annotating Webtoon Layout: A Framework Informed by Readers' Scrolling Practices" on 1-4 June, 2027.

- *23 Oct, 2026.* Abstract accepted at CHR 2027 at Manchester University, UK. I will present "Evaluating Computer Vision Models on Long-Form Webtoon Images" on 5-8 January 2027.

<style>
#eureka-photos {
  display: flex;
  gap: 12px;
  width: 100%;
  overflow-x: auto;
  scrollbar-width: none;
}

#eureka-photos::-webkit-scrollbar {
  display: none;
}

#eureka-photos img {
  flex: 0 0 85%;
  width: 85%;
  min-width: 0;
  height: 320px;
  object-fit: contain;
  border-radius: 6px;
}

#eureka-scrollbar {
  display: block;
  box-sizing: border-box;
  width: 100%;
  height: 24px;
  margin: 8px 0 16px;
  padding: 0;
  border: 0;
  background: transparent;
  appearance: none;
  -webkit-appearance: none;
  cursor: pointer;
}

#eureka-scrollbar::-webkit-slider-runnable-track {
  height: 8px;
  background: #e0e0e0;
  border-radius: 4px;
}

#eureka-scrollbar::-webkit-slider-thumb {
  width: 64px;
  height: 8px;
  background: #888;
  border-radius: 4px;
  appearance: none;
  -webkit-appearance: none;
}

#eureka-scrollbar::-moz-range-track {
  height: 8px;
  background: #e0e0e0;
  border-radius: 4px;
}

#eureka-scrollbar::-moz-range-thumb {
  width: 64px;
  height: 8px;
  border: 0;
  background: #888;
  border-radius: 4px;
}

#eureka-scrollbar:focus-visible {
  outline: 2px solid #527a96;
  outline-offset: 3px;
}
</style>

- *25 Sep, 2026.* Janina and I took part in *Eureka!*, the 2026 edition of *European Researchers’ Night*. We spent the evening reading webtoons with curious and enthusiastic visitors! Here are a few photos from the event. You can read more in this [research article](https://www.rug.nl/aletta/nieuws/throwback-article-eureka).

  <div id="eureka-photos" tabindex="0" role="region" aria-label="Photos from Eureka! 2026">
    <img src="/assets/images/eureka-1.jpg" alt="Eureka! 2026, photo 1" loading="lazy">
    <img src="/assets/images/eureka-2.jpg" alt="Eureka! 2026, photo 2" loading="lazy">
    <img src="/assets/images/eureka-3.jpg" alt="Eureka! 2026, photo 3" loading="lazy">
    <img src="/assets/images/eureka-4.jpg" alt="Eureka! 2026, photo 4" loading="lazy">
  </div>
  <input id="eureka-scrollbar" type="range" min="0" max="1000" value="0" step="1" aria-label="Scroll through event photos" aria-controls="eureka-photos">

<script>
(function () {
  const photos = document.getElementById("eureka-photos");
  const scrollbar = document.getElementById("eureka-scrollbar");

  function syncScrollbar() {
    const maxScroll = photos.scrollWidth - photos.clientWidth;
    scrollbar.value = maxScroll > 0
      ? Math.round(photos.scrollLeft / maxScroll * 1000)
      : 0;
  }

  scrollbar.addEventListener("input", function () {
    const maxScroll = photos.scrollWidth - photos.clientWidth;
    photos.scrollLeft = (Number(scrollbar.value) / 1000) * maxScroll;
  });

  photos.addEventListener("scroll", syncScrollbar, { passive: true });
  window.addEventListener("resize", syncScrollbar);

  photos.querySelectorAll("img").forEach(function (img) {
    img.addEventListener("load", syncScrollbar);
  });

  syncScrollbar();
})();
</script>
  
- *29 Apr, 2026.* Abstract accepted at ”The 4th International Comics Conference" at Malmö University, Sweden. I will present "Scrolling, Space, and Time: Rethinking Narrative Pacing in Webtoons" on 13-14 November 2026.

- *21 Apr, 2026.* Abstract accepted at the "Re-envisioning Time Across ImageTexts" conference in Siegen, Germany. I will present “From Page to Scroll: Rethinking Temporality through Layout and Interaction in Webtoons” on 3–4 September 2026.

- *28 Feb, 2026.* Long paper abstract accepted at DH 2026 in Daejeon, South Korea. I will present “Scrolling as Narrative: Rethinking Segmentation in Webtoons Beyond Visual Boundaries” on 27–31 July 2026.

- *19 Feb, 2026.* Poster abstract accepted at DH Benelux 2026 in Maastricht, the Netherlands. I will present “Narrative Flow on the Infinite Canvas” on 2–5 June 2026.

### 2025
- *5 Dec, 2025.* Invited to Malmö University’s workshop “What We Talk About When We Talk About Comics”, where I will contribute to a panel discussion about *audience* on 4–5 May, 2026.

- *20-21 Nov, 2025.* Spent two great days at [the first JVMG Lab event](https://jvmg.iuk.hdm-stuttgart.de/2025/12/22/first-jvmg-lab-in-stuttgart/) in Stuttgart, Germany! Built a mini-TUC (*Tiny Use Case*) for [*Lore Olympus*](https://en.wikipedia.org/wiki/Lore_Olympus) using data from the JVMG knowledge graph.

- *1 Oct, 2025.* Began my PhD journey at the University of Groningen, supervised by [Dr. Federico Pianzola](https://federicopianzola.me/portfolio/) and [Dr. Janina Wildfeuer](http://janinawildfeuer.de/index.html)!
