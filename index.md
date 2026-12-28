---
---

<style>

/* ==================================================
   HOMEPAGE INTRODUCTION
   ================================================== */

.home-intro {
  max-width: 850px;
  margin: 30px auto 40px;
  text-align: center;
}

.home-headline {
  font-size: clamp(28px, 3vw, 44px);
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.5px;
  margin: 0 0 24px;
}

.home-intro p {
  font-size: 17px;
  line-height: 1.8;
  max-width: 800px;
  margin: 15px auto;
}


/* ==================================================
   HOMEPAGE RESEARCH CARDS
   ================================================== */

.home-research-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
  margin: 40px auto 30px;
  width: 100%;
}

.home-research-card {
  display: flex;
  flex-direction: column;
  border: 1px solid #8885;
  border-radius: 8px;
  overflow: hidden;
  background: #8881;
  color: inherit;
  text-decoration: none;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    border-color 0.2s ease;
}

.home-research-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px #0002;
  border-color: #888;
  text-decoration: none;
}

.home-research-card:focus-visible {
  outline: 2px solid #888;
  outline-offset: 4px;
}

.home-research-card img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: contain;
  background: #fff;
  margin: 0;
}

.home-research-content {
  padding: 20px 15px;
  text-align: center;
  flex: 1;
}

.home-research-content h3 {
  font-size: 17px;
  line-height: 1.4;
  margin: 0 0 12px;
  font-weight: 600;
}

.home-research-content p {
  font-size: 14px;
  line-height: 1.6;
  margin: 0;
}


/* ==================================================
   EXPLORE RESEARCH LINK
   ================================================== */

.home-research-link {
  text-align: center;
  margin: 30px auto 40px;
}

.home-research-link a {
  display: inline-block;
  padding: 12px 24px;
  border: 1px solid #888;
  border-radius: 5px;
  color: inherit;
  font-weight: 600;
  text-decoration: none;
  transition: background 0.2s;
}

.home-research-link a:hover {
  background: #8882;
}


/* ==================================================
   FUNDING LOGOS
   ================================================== */

.funding-logos img {
  max-height: 100px;
  max-width: 160px;
  width: auto;
  object-fit: contain;
}


/* ==================================================
   DESKTOP LAYOUT
   ================================================== */

@media (min-width: 1025px) {

  .home-research-grid {
    width: min(1200px, calc(100vw - 80px));
    max-width: none;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
    gap: 26px;
  }

  .home-research-content {
    padding: 24px 20px;
  }

  .home-research-content h3 {
    font-size: 19px;
  }

  .home-research-content p {
    font-size: 15px;
  }

}


/* ==================================================
   MOBILE RESPONSIVENESS
   ================================================== */

@media (max-width: 760px) {

  .home-intro {
    margin: 20px auto 30px;
  }

  .home-intro p {
    font-size: 16px;
  }

  .home-research-grid {
    grid-template-columns: 1fr;
    max-width: 450px;
    gap: 20px;
  }

}


/* ==================================================
   REDUCED MOTION
   ================================================== */

@media (prefers-reduced-motion: reduce) {

  .home-research-card {
    transition: none;
  }

  .home-research-card:hover {
    transform: none;
  }

}

</style>


<!-- ==================================================
     INTRODUCTION
     ================================================== -->

<div class="home-intro">

  <h1 class="home-headline">
    Deciphering parasite biology<br>
    to advance therapeutic discovery.
  </h1>

  <p>
    We investigate how parasites interact with their hosts,
    persist during infection, and survive drug treatment.
    By integrating cellular and molecular biology, advanced
    imaging, 'omics, and drug discovery, we seek to identify
    new therapeutic opportunities for parasitic infectious
    diseases.
  </p>

  <p>
    Our current research focuses primarily on malaria parasites
    (<em>Plasmodium</em> spp.) and the pathogenic free-living amoeba
    <em>Naegleria fowleri</em>.
  </p>

</div>


<!-- ==================================================
     RESEARCH PAGE URL
     ================================================== -->

{% assign research_url = "/research/" | relative_url %}


<!-- ==================================================
     RESEARCH THEMES
     ================================================== -->

<div class="home-research-grid">

  <!-- HOST–PARASITE INTERACTIONS -->

  <a class="home-research-card"
     href="{{ research_url }}#research-host">

    <img
      src="{{ '/images/research-host-parasite.jpg' | relative_url }}"
      alt="Fluorescence microscopy and single-cell transcriptomics of malaria-infected hepatocytes">

    <div class="home-research-content">

      <h3>Host–Parasite Interactions</h3>

      <p>
        Understanding how parasites interact with their hosts
        and how these interactions shape infection and disease.
      </p>

    </div>

  </a>


  <!-- PARASITE DORMANCY, DRUG TOLERANCE AND RESISTANCE -->

  <a class="home-research-card"
     href="{{ research_url }}#research-dormancy">

    <img
      src="{{ '/images/research-dormancy.jpg' | relative_url }}"
      alt="Blood-stage malaria parasite dormancy and liver-stage hypnozoites">

    <div class="home-research-content">

      <h3>Parasite Dormancy, Drug Tolerance and Resistance</h3>

      <p>
        Investigating how parasites persist, survive drug
        exposure, and contribute to recurrent infections.
      </p>

    </div>

  </a>


  <!-- DRUG DISCOVERY AND THERAPEUTIC DEVELOPMENT -->

  <a class="home-research-card"
     href="{{ research_url }}#research-discovery">

    <img
      src="{{ '/images/research-drug-discovery.jpg' | relative_url }}"
      alt="Integrated antiparasitic drug discovery and automated screening workflow">

    <div class="home-research-content">

      <h3>Drug Discovery and Therapeutic Development</h3>

      <p>
        Identifying therapeutic vulnerabilities and advancing
        promising compounds through collaborative research.
      </p>

    </div>

  </a>

</div>


<!-- ==================================================
     EXPLORE OUR RESEARCH
     ================================================== -->

<div class="home-research-link">

  <a href="{{ research_url }}">
    Explore our research
    {% include icon.html icon="fa-solid fa-arrow-right" %}
  </a>

</div>


<!-- ==================================================
     FUNDING
     ================================================== -->

{% include section.html %}

## Funding

We gratefully acknowledge support from the National Institutes of Health – National Institute of Allergy and Infectious Diseases (NIAID) and Florida State University.

{% capture content %}

[![National Institutes of Health](https://upload.wikimedia.org/wikipedia/commons/a/a6/NIH_2013_logo_vertical.svg)](https://www.niaid.nih.gov/)

[![Florida State University](https://upload.wikimedia.org/wikipedia/en/6/6b/Florida_State_University_seal.svg)](https://www.research.fsu.edu/)

{% endcapture %}

<div class="funding-logos" markdown="1">
{% include grid.html content=content %}
</div>
