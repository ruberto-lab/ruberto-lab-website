---
---

<style>
.home-intro {
  max-width: 950px;
  margin: 0 auto;
  text-align: center;
}

.home-headline {
  font-size: clamp(1.8rem, 3.5vw, 2.7rem);
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: -0.5px;
  margin: 25px 0;
  color: var(--text);
}

.home-description {
  max-width: 850px;
  margin: 25px auto;
  font-size: 1.05rem;
  line-height: 1.8;
}

.home-research-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
  max-width: 950px;
  margin: 35px auto;
}

.home-research-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid var(--light-gray);
  border-radius: 8px;
  background: var(--background);
  text-decoration: none !important;
  color: var(--text) !important;
  transition: transform 0.25s ease,
              box-shadow 0.25s ease;
}

.home-research-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.12);
}

.home-research-card img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: contain;
  background: #ffffff;
  margin: 0;
}

.home-research-card-content {
  padding: 18px 14px;
  flex-grow: 1;
  text-align: center;
}

.home-research-card-title {
  font-size: 1.05rem;
  font-weight: 600;
  line-height: 1.5;
  margin-bottom: 10px;
}

.home-research-card-description {
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--text);
  opacity: 0.8;
}

.home-research-button {
  display: inline-block;
  padding: 12px 26px;
  margin: 10px auto 25px;
  border: 1px solid var(--gray);
  border-radius: 5px;
  color: var(--text) !important;
  text-decoration: none !important;
  font-weight: 600;
  transition: background 0.2s ease;
}

.home-research-button:hover {
  background: var(--light-gray);
}

.funding-logos img {
  max-width: 160px;
  max-height: 120px;
  object-fit: contain;
}

@media (max-width: 768px) {
  .home-research-grid {
    grid-template-columns: 1fr;
    max-width: 500px;
    gap: 25px;
  }

  .home-headline {
    font-size: 1.9rem;
  }

  .home-description {
    font-size: 1rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .home-research-card {
    transition: none;
  }
}
</style>

<div class="home-intro">

  <h1 class="home-headline">
    Deciphering parasite biology<br>
    to advance therapeutic discovery.
  </h1>

  <p class="home-description">
    The Ruberto Lab brings together expertise in cellular and
    molecular biology, 'omics, and drug discovery to investigate
    pathogen biology and treatment response. We study the
    development, persistence, drug resistance, and therapeutic
    vulnerabilities of parasites and other human pathogens.
    Through collaborative and interdisciplinary research, we aim
    to identify new biological targets and support the development
    of more effective treatments for infectious diseases.
  </p>

</div>

<div class="home-research-grid">

  <!-- Host–Parasite Interactions -->

  <a class="home-research-card"
     href="{{ '/research/' | relative_url }}#research-host">

    <img
      src="{{ '/images/home-host-parasite-pair.png' | relative_url }}"
      alt="Fluorescence microscopy of Plasmodium vivax in a hepatocyte and Naegleria fowleri infection in brain tissue">

    <div class="home-research-card-content">

      <div class="home-research-card-title">
        Host–Parasite Interactions
      </div>

      <div class="home-research-card-description">
        Understanding how parasites interact with their hosts
        and contribute to disease.
      </div>

    </div>

  </a>

  <!-- Parasite Dormancy, Drug Tolerance and Resistance -->

  <a class="home-research-card"
     href="{{ '/research/' | relative_url }}#research-dormancy">

    <img
      src="{{ '/images/home-dormancy.svg' | relative_url }}"
      alt="Illustration of parasite dormancy, persistence, and drug tolerance">

    <div class="home-research-card-content">

      <div class="home-research-card-title">
        Parasite Dormancy, Drug Tolerance and Resistance
      </div>

      <div class="home-research-card-description">
        Investigating how parasites persist, survive treatment,
        and contribute to recurrent infections.
      </div>

    </div>

  </a>

  <!-- Drug Discovery and Therapeutic Development -->

  <a class="home-research-card"
     href="{{ '/research/' | relative_url }}#research-discovery">

    <img
      src="{{ '/images/research-drug-discovery.jpg' | relative_url }}"
      alt="Antiparasitic drug discovery incorporating automated screening, microscopy, and quantitative analysis">

    <div class="home-research-card-content">

      <div class="home-research-card-title">
        Drug Discovery and Therapeutic Development
      </div>

      <div class="home-research-card-description">
        Identifying therapeutic vulnerabilities and advancing
        promising antiparasitic compounds.
      </div>

    </div>

  </a>

</div>

<div class="home-intro">

  <a class="home-research-button"
     href="{{ '/research/' | relative_url }}">
    Explore our research &rarr;
  </a>

</div>

{% include section.html %}

## Funding

We gratefully acknowledge support from the National Institutes
of Health – National Institute of Allergy and Infectious Diseases
(NIAID) and Florida State University.

{% capture content %}

[![National Institutes of Health](https://upload.wikimedia.org/wikipedia/commons/a/a6/NIH_2013_logo_vertical.svg)](https://www.niaid.nih.gov/)

[![Florida State University](https://upload.wikimedia.org/wikipedia/en/6/6b/Florida_State_University_seal.svg)](https://www.research.fsu.edu/)

{% endcapture %}

<div class="funding-logos" markdown="1">
{% include grid.html content=content %}
</div>
