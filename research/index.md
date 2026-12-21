---
title: Research
nav:
  order: 1
  tooltip: Research programs and scientific interests
---

<style>
.research-navigation {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
  margin: 30px auto;
  width: 100%;
}

.research-navigation .research-nav-icon {
  width: 48px;
  height: 48px;
  object-fit: contain;
  margin: 0;
}

.research-navigation a {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 25px 15px;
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

.research-navigation i {
  font-size: 28px;
}

.research-question {
  padding: 12px 16px;
  margin: 0 0 20px 0;
  border-left: 3px solid #888;
  background: #8881;
  border-radius: 3px;
  font-weight: 600;
  text-align: left;
}

.research-anchor {
  scroll-margin-top: 100px;
}
</style>

# {% include icon.html icon="fa-solid fa-microscope" %}Research

Our research is organized around four interconnected themes in the biology, pathogenesis, and treatment of parasitic infectious diseases. Our current work focuses primarily on malaria parasites (*Plasmodium* spp.) and the pathogenic free-living amoeba *Naegleria fowleri*.

<div class="research-navigation" role="navigation" aria-label="Research themes">

  <a href="#research-host">
  <img class="research-nav-icon"
       src="{{ '/images/Host–Parasite Interaction Schematic-2.png' | relative_url }}"
       alt="">
  <span>Host–Parasite Interactions</span>
</a>

<a href="#research-dormancy">
  <img class="research-nav-icon"
       src="{{ '/images/Dormant parasite to active development-1.png' | relative_url }}"
       alt="">
  <span>Parasite Dormancy and Relapse</span>
</a>

  <a href="#research-resistance">
    {% include icon.html icon="fa-solid fa-shield-virus" %}
    <span>Drug Tolerance and Resistance</span>
  </a>

  <a href="#research-discovery">
    {% include icon.html icon="fa-solid fa-flask" %}
    <span>Drug Discovery and Therapeutic Development</span>
  </a>

</div>

{% include section.html %}

<div id="research-host" class="research-anchor"></div>

## Host–Parasite Interactions

{% capture text %}

<p class="research-question">
How do parasites interact with their hosts, and how does the host respond to infection?
</p>

Interactions between parasites and their hosts influence parasite development, the progression of disease, and infection outcomes.

Our current research investigates how interactions between malaria parasites and liver cells (hepatocytes) influence parasite development, as well as how the brain responds to *Naegleria fowleri* infection.

By integrating high-content imaging, cellular biology, and single-cell and spatial transcriptomics, we seek to characterize host–parasite interactions at different biological scales, from individual cells to complex tissues.

{% endcapture %}

<!-- Replace with images/research-host-parasite.jpg -->

{% include feature.html
  image="images/fallback.svg"
  text=text
%}

{% include section.html %}

<div id="research-dormancy" class="research-anchor"></div>

## Parasite Dormancy and Relapse

{% capture text %}

<p class="research-question">
How do parasites remain dormant, persist within their hosts, and contribute to recurring infections?
</p>

The ability of parasites to persist in dormant states presents a major challenge to the control and treatment of infectious diseases.

Our current research focuses on *Plasmodium vivax*, a malaria parasite that can establish dormant liver-stage forms known as hypnozoites. These parasites can resume development and cause additional episodes of malaria without a new mosquito bite.

Using high-content imaging, which combines automated microscopy with quantitative image analysis, alongside molecular and computational approaches, we investigate the biological mechanisms governing parasite development, dormancy, and activation.

Our malaria research benefits from collaborations with colleagues in malaria-endemic regions, including researchers at the **Institut Pasteur de Madagascar** and the **Institut Pasteur du Cambodge (Cambodia)**. These partnerships help connect fundamental parasite biology with research questions relevant to malaria-endemic settings.

{% endcapture %}

<!-- Replace with images/research-dormancy.jpg -->

{% include feature.html
  image="images/fallback.svg"
  text=text
  flip=true
%}

{% include section.html %}

<div id="research-resistance" class="research-anchor"></div>

## Drug Tolerance and Resistance

{% capture text %}

<p class="research-question">
How do parasites survive drug exposure?
</p>

Parasite survival following drug exposure cannot always be explained by conventional genetic mechanisms of resistance. Understanding how parasites withstand treatment is important for improving therapeutic outcomes.

Our current research focuses on *Plasmodium falciparum* and its ability to survive exposure to artemisinin and its derivatives, which are central components of current malaria treatments.

We investigate genetic and non-genetic mechanisms of parasite survival, including differences among individual parasites, transcriptional and epigenetic regulation, and reversible drug-tolerant states.

{% endcapture %}

<!-- Replace with images/research-drug-resistance.jpg -->

{% include feature.html
  image="images/fallback.svg"
  text=text
%}

{% include section.html %}

<div id="research-discovery" class="research-anchor"></div>

## Drug Discovery and Therapeutic Development

{% capture text %}

<p class="research-question">
How can we identify new treatments for parasitic infectious diseases?
</p>

The limited availability of safe and effective treatments for several parasitic infectious diseases highlights the need for new therapeutic targets and drug candidates.

Our current drug discovery efforts focus on *Plasmodium* species and *Naegleria fowleri*, the causative agent of primary amoebic meningoencephalitis (PAM), a rare but often fatal brain infection.

We integrate automated liquid handling, high-content imaging, and computational analysis to facilitate the screening and characterization of chemical compounds.

Through collaborations with medicinal chemists at **Northeastern University**, we bring together complementary expertise in parasite biology and medicinal chemistry to characterize and refine promising compounds.

Our goal is to identify therapeutic vulnerabilities, understand how compounds act, and advance potential drug candidates toward further development.

{% endcapture %}

<!-- Replace with images/research-drug-discovery.jpg -->

{% include feature.html
  image="images/fallback.svg"
  text=text
  flip=true
%}
