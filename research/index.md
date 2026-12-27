---
title: Research
nav:
  order: 1
  tooltip: Research programs and scientific interests

research_themes:
  - id: research-host
    title: Host–Parasite Interactions
    nav_image: "/images/icon-host-parasite-v2.png"
    nav_icon: "fa-solid fa-circle-nodes"
    image: "/images/research-host-parasite.jpg"
    image_alt: "Fluorescence microscopy and single-cell transcriptomic profiling of Plasmodium vivax-infected primary human hepatocytes"
    image_title: "Host–Parasite Interactions at Single-Cell Resolution"
    image_context: >-
      Fluorescence microscopy (left) shows multinucleated schizonts
      (upper) and uninucleated hypnozoites (lower) of *Plasmodium vivax*
      within primary human hepatocytes. Anti-PvUIS4 staining (green)
      delineates the parasitophorous vacuole membrane, while blue
      staining identifies nuclei. Red staining reveals a host factor
      localized within the cytoplasm of infected hepatocytes and
      within the parasite cytoplasm. Single-cell transcriptomic
      profiles (right) highlight individual hepatocytes infected
      with schizonts (cyan) or hypnozoites (teal).
      Single-cell data: Ruberto et al. (2022).
    flip: false
    question: "How do parasites interact with their hosts, and how does the host respond to infection?"
    body: |
      Interactions between parasites and their hosts influence parasite development, the progression of disease, and infection outcomes.

      Our current research investigates how interactions between malaria parasites and liver cells (hepatocytes) influence parasite development, as well as how the brain responds to *Naegleria fowleri* infection.

      By integrating high-content imaging, cellular biology, and single-cell and spatial transcriptomics, we seek to characterize host–parasite interactions at different biological scales, from individual cells to complex tissues.

  - id: research-dormancy
    title: Parasite Dormancy and Persistence
    nav_image: "/images/icon-dormancy-relapse-v2.png"
    nav_icon: "fa-solid fa-arrows-rotate"
    image: "/images/research-dormancy.jpg"
    image_alt: "Microscopy and cellular illustrations comparing artemisinin-associated blood-stage dormancy in Plasmodium falciparum and liver-stage dormancy in Plasmodium vivax"
    image_title: "Parasite Dormancy Across Life Stages"
    image_context: >-
      Giemsa-stained blood smears (left and center) show
      *Plasmodium falciparum* parasites before and after artemisinin
      exposure. Dormant blood-stage parasites exhibit condensed
      chromatin and reduced cytoplasm. Resumption of parasite
      development following drug exposure may contribute to
      recrudescence. Fluorescence microscopy (right) shows a
      *Plasmodium vivax* hypnozoite within a primary human hepatocyte.
      Anti-PvUIS4 staining (green) delineates the parasitophorous
      vacuole membrane, blue staining identifies nuclei, and red
      staining identifies a host factor within the hepatocyte
      cytoplasm. Activation of hypnozoites can give rise to malaria
      relapse.
      Blood-stage microscopy: Adapted from Barett, Kyle, et al. Nat Rev Micro. (2020)
      Cellular schematics are not drawn to scale.
    flip: true
    question: "How do parasites enter dormant states, persist within their hosts, and contribute to recurring infections?"
    body: |
      The ability of parasites to enter dormant states and persist within their hosts presents a major challenge to the control and treatment of infectious diseases.

      Our current research investigates distinct forms of dormancy in malaria parasites. *Plasmodium vivax* establishes dormant liver-stage forms known as hypnozoites, which can resume development and cause recurring episodes of malaria (relapse) without a new mosquito bite. Blood-stage parasites of *Plasmodium falciparum* can enter transient dormant states following exposure to antimalarial drugs, potentially contributing to the recurrence of infection after treatment (recrudescence).

      Using high-content imaging, which combines automated microscopy with quantitative image analysis, alongside molecular and computational approaches, we investigate the biological mechanisms governing entry into dormancy, parasite persistence, and the resumption of development.

      Our malaria research benefits from collaborations with colleagues in malaria-endemic regions, including researchers at the Institut Pasteur de Madagascar and the Institut Pasteur du Cambodge (Cambodia). These partnerships help connect fundamental parasite biology with research questions relevant to malaria-endemic settings.

  - id: research-resistance
    title: Drug Tolerance and Resistance
    nav_image: "/images/icon-drug-resistance.png"
    nav_icon: "fa-solid fa-capsules"
    image: "/images/research-drug-resistance.jpg"
    image_alt: "Scientific imagery illustrating malaria parasite drug tolerance"
    image_title: "Parasite Responses to Drug Exposure"
    image_context: >-
      Individual parasites can exhibit differences in developmental
      state and gene activity. Studying these differences helps us
      investigate the biological processes associated with parasite
      survival following drug exposure.
    flip: false
    question: "How do parasites survive drug exposure?"
    body: |
      Parasite survival following drug exposure cannot always be explained by conventional genetic mechanisms of resistance. Understanding how parasites withstand treatment is important for improving therapeutic outcomes.

      Our current research focuses on *Plasmodium falciparum* and its ability to survive exposure to artemisinin and its derivatives, which are central components of current malaria treatments.

      We investigate genetic and non-genetic mechanisms of parasite survival, including differences among individual parasites, transcriptional and epigenetic regulation, and reversible drug-tolerant states.

  - id: research-discovery
    title: Drug Discovery and Therapeutic Development
    nav_image: "/images/icon-drug-discovery.png"
    nav_icon: "fa-solid fa-flask-vial"
    image: "/images/research-drug-discovery.jpg"
    image_alt: "Automated liquid handling and drug discovery instrumentation"
    image_title: "Automated Drug Discovery"
    image_context: >-
      Automated liquid handling and high-content imaging support
      the evaluation of chemical compounds and assessment of their
      biological activity. These technologies complement medicinal
      chemistry efforts to identify potential new therapeutics.
    flip: true
    question: "How can we identify new treatments for parasitic infectious diseases?"
    body: |
      The limited availability of safe and effective treatments for several parasitic infectious diseases highlights the need for new therapeutic targets and drug candidates.

      Our current drug discovery efforts focus on *Plasmodium* species and *Naegleria fowleri*, the causative agent of primary amoebic meningoencephalitis (PAM), a rare but often fatal brain infection.

      We integrate automated liquid handling, high-content imaging, and computational analysis to facilitate the screening and characterization of chemical compounds.

      Through collaborations with medicinal chemists at **Northeastern University**, we bring together complementary expertise in parasite biology and medicinal chemistry to characterize and refine promising compounds.

      Our goal is to identify therapeutic vulnerabilities, understand how compounds act, and advance potential drug candidates toward further development.
---

<style>

/* ==================================================
   RESEARCH NAVIGATION CARDS
   ================================================== */

.research-navigation {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(min(100%, 185px), 1fr));
  gap: 16px;
  margin: 30px auto;
  width: 100%;
}

.research-navigation a[href="#research-host"] .research-nav-icon {
  transform: scale(0.8);
}

.research-navigation a {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 24px 15px;
  min-height: 115px;
  border: 1px solid #8885;
  border-radius: 8px;
  background: #8881;
  color: inherit;
  text-decoration: none;
  text-align: center;
  font-weight: 600;
  transition: background 0.2s, border-color 0.2s;
}

.research-navigation a:hover {
  background: #8882;
  border-color: #888;
  text-decoration: none;
}

.research-navigation a:focus-visible {
  outline: 2px solid #888;
  outline-offset: 3px;
}

.research-navigation .research-nav-icon {
  width: 56px;
  height: 56px;
  object-fit: contain;
  display: block;
  margin: 0;
  padding: 0;
}

.research-navigation .research-nav-fallback {
  display: grid;
  place-items: center;
  width: 56px;
  height: 56px;
  font-size: 30px;
}

.research-navigation [hidden] {
  display: none !important;
}


/* ==================================================
   RESEARCH THEME LAYOUT
   ================================================== */

.research-theme {
  scroll-margin-top: 100px;
}

.research-feature {
  display: flex;
  align-items: center;
  gap: 30px;
  width: 100%;
  margin: 20px 0;
}

.research-feature.is-reversed {
  flex-direction: row-reverse;
}

.research-media {
  flex: 0 1 38%;
  width: 100%;
  min-width: 0;
}

.research-copy {
  flex: 1 1 0%;
  min-width: 0;
  text-align: left;
}

.research-question {
  padding: 12px 16px;
  margin: 0 0 20px;
  border-left: 3px solid #888;
  background: #8881;
  border-radius: 3px;
  font-weight: 600;
  text-align: left;
}


/* ==================================================
   INTERACTIVE IMAGE FLIP CARDS
   ================================================== */

.research-flip-card {
  display: block;
  position: relative;
  width: 100%;
  min-height: 250px;
  aspect-ratio: 4 / 3;
  perspective: 1000px;
  padding: 0;
  margin: 0;
  border: none;
  background: transparent;
  color: inherit;
  font-family: inherit;
  cursor: pointer;
}

.research-flip-card:hover {
  background: transparent;
}

.research-flip-card:focus-visible {
  outline: 2px solid #888;
  outline-offset: 4px;
  border-radius: 8px;
}

.research-flip-inner {
  display: block;
  position: absolute;
  inset: 0;
  transform-style: preserve-3d;
  transition: transform 0.5s ease;
}

.research-flip-card.is-flipped .research-flip-inner {
  transform: rotateY(180deg);
}

.research-flip-face {
  box-sizing: border-box;
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  border: 1px solid #8885;
  border-radius: 8px;
  overflow: hidden;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}


/* Front of image card */

.research-flip-front {
  justify-content: center;
  background: #f5f5f5;
  color: #303030;
}

.research-flip-front img {
  display: block;
  width: 100%;
  height: calc(100% - 35px);
  object-fit: contain;
  margin: 0;
  padding: 0;
}

.research-image-placeholder {
  display: flex;
  flex: 1;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
  color: #777;
}

.research-image-action {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 35px;
  padding: 6px;
  font-size: 12px;
  font-weight: 400;
  background: #e5e5e5;
  color: #555;
}


/* Reverse of image card */

.research-flip-back {
  transform: rotateY(180deg);
  background: #303030;
  color: #fff;
  padding: 18px;
  justify-content: flex-start;
  justify-content: safe center;
  align-items: center;
  gap: 12px;
  text-align: center;
  overflow-y: auto;
}

.research-flip-back > span {
  flex-shrink: 0;
}

.research-image-title {
  font-size: 16px;
  font-weight: 600;
}

.research-image-description {
  font-size: 14px;
  line-height: 1.5;
}

.research-image-description em {
  font-style: italic;
}

.research-image-return {
  font-size: 12px;
  color: #ddd;
  margin-top: 8px;
}


/* ==================================================
   MOBILE RESPONSIVENESS
   ================================================== */

@media (max-width: 760px) {

  .research-feature,
  .research-feature.is-reversed {
    flex-direction: column;
    gap: 20px;
  }

  .research-media,
  .research-copy {
    width: 100%;
    flex: auto;
  }

  .research-flip-card {
    max-width: 450px;
    margin: 0 auto;
  }

}

@media (prefers-reduced-motion: reduce) {
  .research-flip-inner {
    transition: none;
  }
}

</style>


# {% include icon.html icon="fa-solid fa-microscope" %}Research

Our research is organized around four interconnected themes in the biology, pathogenesis, and treatment of parasitic infectious diseases. Our current work focuses primarily on malaria parasites (*Plasmodium* spp.) and the pathogenic free-living amoeba *Naegleria fowleri*.


<!-- ==================================================
     RESEARCH THEME NAVIGATION
     ================================================== -->

<div class="research-navigation"
     role="navigation"
     aria-label="Research themes">

  {% for theme in page.research_themes %}

    {% assign icon_file = nil %}

    {% if theme.nav_image %}
      {% assign icon_file = site.static_files
        | where: "path", theme.nav_image
        | first %}
    {% endif %}

    <a href="#{{ theme.id }}">

      {% if icon_file %}

        <img
          class="research-nav-icon"
          src="{{ theme.nav_image | relative_url }}"
          alt=""
          onerror="this.hidden=true; this.nextElementSibling.hidden=false;">

      {% endif %}

      <span
        class="research-nav-fallback"
        {% if icon_file %}hidden{% endif %}
        aria-hidden="true">

        {% include icon.html icon=theme.nav_icon %}

      </span>

      <span>{{ theme.title }}</span>

    </a>

  {% endfor %}

</div>


<!-- ==================================================
     RESEARCH THEMES
     ================================================== -->

{% for theme in page.research_themes %}

{% include section.html %}

<div class="research-theme" id="{{ theme.id }}">

  <h2>{{ theme.title }}</h2>

  <div class="research-feature {% if theme.flip %}is-reversed{% endif %}">

    <div class="research-media">

      {% assign research_image = site.static_files
        | where: "path", theme.image
        | first %}

      <button
        type="button"
        class="research-flip-card"
        aria-expanded="false"
        aria-controls="{{ theme.id }}-image-context"
        aria-label="Show image context: {{ theme.image_title | escape }}"
        data-image-title="{{ theme.image_title | escape }}">

        <span class="research-flip-inner">

          <!-- FRONT: RESEARCH IMAGE -->

          <span class="research-flip-face research-flip-front"
                aria-hidden="false">

            {% if research_image %}

              <img
                src="{{ theme.image | relative_url }}"
                alt="{{ theme.image_alt | escape }}"
                loading="lazy">

            {% else %}

              <span class="research-image-placeholder">

                {% include icon.html icon="fa-regular fa-image" %}

                <span>Research image coming soon</span>

              </span>

            {% endif %}

            <span class="research-image-action">
              Click for image context
            </span>

          </span>


          <!-- BACK: IMAGE DESCRIPTION -->

          <span class="research-flip-face research-flip-back"
                id="{{ theme.id }}-image-context"
                aria-hidden="true">

            <span class="research-image-title">
              {{ theme.image_title | escape }}
            </span>

            <span class="research-image-description">
              {{ theme.image_context | markdownify | remove: '<p>' | remove: '</p>' }}
            </span>

            <span class="research-image-return">
              Click to return to image
            </span>

          </span>

        </span>

      </button>

    </div>


    <!-- RESEARCH THEME TEXT -->

    <div class="research-copy">

      <p class="research-question">
        {{ theme.question }}
      </p>

      {{ theme.body | markdownify }}

    </div>

  </div>

</div>

{% endfor %}


<!-- ==================================================
     RESEARCH RESOURCES
     ================================================== -->

{% include section.html %}

<div id="research-resources" class="research-theme"></div>

## Research Resources

We support open and reproducible research by sharing publicly available datasets, computational tools, and interactive resources.

### PlaViSCA

An integrated *Plasmodium vivax* single-cell transcriptomic atlas spanning the blood, liver, and mosquito stages of the parasite life cycle.

[Explore PlaViSCA](https://plavisca.pasteur.cloud/)

### Publicly Available Datasets

| Dataset | Data type | Access |
|---|---|---|
| *P. vivax*-infected hepatocyte data | scRNA-seq | [Zenodo](http://doi.org/10.5281/zenodo.6463337) |
| *P. vivax* sporozoite data | scRNA-seq | [Zenodo](http://doi.org/10.5281/zenodo.6474355) |
| *P. berghei* sporozoite data | scRNA-seq | [Zenodo](https://doi.org/10.5281/zenodo.4165032) |

### Computational Tools and Workflows

Access our publicly available analytical pipelines, scripts, and documentation through [GitHub](https://github.com/ruberto-lab).


<!-- ==================================================
     IMAGE FLIP INTERACTION
     ================================================== -->

<script>

document.querySelectorAll(".research-flip-card").forEach(function(card) {

  card.addEventListener("click", function() {

    const flipped = card.classList.toggle("is-flipped");

    const front = card.querySelector(".research-flip-front");
    const back = card.querySelector(".research-flip-back");
    const description = card.querySelector(
      ".research-image-description"
    );

    card.setAttribute("aria-expanded", String(flipped));

    front.setAttribute("aria-hidden", String(flipped));
    back.setAttribute("aria-hidden", String(!flipped));

    if (flipped) {

      card.setAttribute(
        "aria-label",
        "Image context: " +
        description.textContent.trim() +
        " Select again to return to the image."
      );

    } else {

      card.setAttribute(
        "aria-label",
        "Show image context: " + card.dataset.imageTitle
      );

    }

  });

});

</script>
