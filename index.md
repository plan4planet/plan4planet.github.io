---
layout: home
description: "Plans you can check. Decisions you can trust. For a planet that can't wait. A community of AI planning researchers and climate experts, tackling the decisions a changing climate demands."
---

<header class="hero">
  <div class="hero-title">
    <p class="hero-kicker">Plan4Planet</p>
    <h1>Planning for a Better Planet</h1>
  </div>
  <div class="hero-text">
    <p class="hero-deck">A community of AI planning researchers and climate experts, tackling the decisions a changing climate demands.</p>
    <p class="hero-pitch">
      <span>Plans you can check. Decisions you can trust.</span>
      <span>For a planet that can't wait.</span>
    </p>
    <div class="hero-actions">
      {% assign join = site.data.channels | where: "primary", true | first %}<a class="btn btn-brand" href="{{ join.url }}" target="_blank" rel="noopener noreferrer"><i class="{{ join.icon }}" aria-hidden="true"></i> {{ join.name }}</a>
      <a class="hero-link" href="{{ '/schedule/' | relative_url }}">Meet the community</a>
    </div>
  </div>
  <img class="hero-logo" src="{{ '/assets/images/plan4planet.png' | relative_url }}" alt="Plan4Planet logo: a tree of gears and circuits rising from a city and fields">
</header>

<!-- Event feature under the hero: the community's events, newest first. Swap the copy when the next event is announced. -->
<section class="event-feature" aria-labelledby="event-2026">
  <div class="event-feature-text">
    <p class="event-feature-kicker"><span class="announcement-label">Our first gathering</span></p>
    <h2 id="event-2026">AAAI Fall Symposium 2026</h2>
    <ul class="hero-facts">
      <li><i class="fa-regular fa-calendar" aria-hidden="true"></i> November 5 to 7, 2026</li>
      <li><i class="fa-solid fa-location-dot" aria-hidden="true"></i> <a href="https://www.google.com/maps/search/?api=1&query=The+Westin+Arlington%2C+801+N+Glebe+Rd%2C+Arlington%2C+VA+22203" target="_blank" rel="noopener noreferrer">Westin Arlington, Arlington, Virginia</a></li>
    </ul>
    <p>Thank you to everyone who joined us in Arlington. Talk slides and what came out of the community sessions are on the <a href="{{ '/schedule/' | relative_url }}">program page</a>.</p>
    <div class="hero-actions">
      <a class="btn btn-brand" href="{{ '/speakers/' | relative_url }}"><i class="fa-solid fa-microphone" aria-hidden="true"></i> Meet the speakers</a>
      <a class="btn btn-brand" href="{{ '/papers/' | relative_url }}"><i class="fa-solid fa-file-lines" aria-hidden="true"></i> Read the papers</a>
      <a class="btn btn-brand" href="{{ '/schedule/' | relative_url }}"><i class="fa-solid fa-calendar-days" aria-hidden="true"></i> See the program</a>
      <a class="hero-link" href="{{ '/symposium/' | relative_url }}">About the symposium</a>
    </div>
  </div>
  <a class="hero-aaai" href="https://aaai.org/conference/fall-symposia/2026-fall-symposium-series-2/" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/assets/images/aaai-symposium-series.svg' | relative_url }}" alt="AAAI Symposium Series" width="194" height="64">
  </a>
</section>

## A changing planet demands better plans

<p>Climate change demands fundamentally new approaches to decision-making. Where to invest scarce adaptation resources across competing priorities, how to design carbon markets that balance efficiency with equity, and how to coordinate across jurisdictions with vastly different historical responsibilities - these are, at their core, problems of reasoning under uncertainty, constrained optimization, and multi-agent coordination. </p>
<p>The <strong>2026 Planning for a Better Planet AAAI Fall Symposium</strong> brought together AI planning and reasoning researchers with climate domain experts to tackle the challenge of making the planet a healthier, more sustainable place. This symposium aimed to gather both the AI and climate communities to discuss opportunities for climate-motivated planning research. This includes not only AI researchers sharing new algorithms and applications but also climate experts sharing successes and challenges from their own domains, with the goal of highlighting “problems in search of solutions” to drive future climate-oriented planning research.</p>

<section class="domain-overview" aria-label="Research domains and problem areas">
  <div class="domain-group">
    <h2>AI Domains</h2>
    <ul>
      <li>Automated planning and scheduling</li>
      <li>Multiagent coordination</li>
      <li>Mechanism design and negotiation protocols</li>
      <li>Probabilistic planning under uncertainty</li>
      <li>Robotics task, motion, and path planning</li>
      <li>Operations research</li>
      <li>Optimization</li>
    </ul>
  </div>

  <div class="domain-group">
    <h2>Climate Domains</h2>
    <ul>
      <li>Earth, ocean, and climate sciences</li>
      <li>Energy systems and decarbonization</li>
      <li>Land use, agriculture, and food systems</li>
      <li>Transportation, urban planning, and infrastructure</li>
      <li>Recycling, remediation, decarbonization</li>
      <li>Adaptation and resilience</li>
      <li>Climate policy, governance, and environmental justice</li>
      <li>Climate advocacy, policy engagement, and social impact</li>
    </ul>
  </div>

  <div class="domain-group domain-group-wide">
    <h2>Foundational problem areas</h2>
    <ul>
      <li><strong>Gather data</strong> to reduce uncertainty in earth and climate systems modeling</li>
      <li><strong>Optimize</strong> systems, infrastructure, and resource distribution to mitigate climate impacts</li>
      <li><strong>Coordinate</strong> systems and communities for climate adaptation and resilience</li>
      <li><strong>Plan</strong> for the socio-political, economic, and technical challenges of the transition to net zero</li>
      <li><strong>Translate</strong> research into advocacy, engagement, and measurable social impact</li>
    </ul>
  </div>
</section>

## Our Goals

Research on these foundational challenges is a long-term effort, so we measure success by what the Plan4Planet community builds together over time: a shared agenda for climate-inspired planning research, and the people and collaborations to carry it out. Together, we aim to:

1. **Identify opportunities for impact** (“problems in search of a solution”) where automated planning, reasoning, and decision-making can support climate science, climate mitigation, climate adaptation, and climate justice. For example, planning sensor deployment to learn more effective models, planning more sustainable, equitable, or resilient infrastructure, planning for disaster recovery, and using planning to translate data and models into climate action.
2. **Define research themes** and directions within automated planning, reasoning, and decision-making that enable these opportunities --- including not only climate-related applications of existing methods but also new areas of research inspired by these applications.
3. **Grow the community** of researchers and practitioners working at the intersection of AI/robotics and climate, launching new collaborations and research directions and supporting climate advocacy within planning research.
4. **Surface the tensions** that arise at the boundary of what formal reasoning can and cannot resolve. For instance, climate mitigation offers diffuse, global benefits while imposing concentrated costs on identifiable groups. Layered on this are problems of intergenerational fairness and international equity. Fundamentally, these are normative questions.  We surface these tensions and probe the limits of autonomous planning by bringing climate policy researchers and social scientists into the conversation as essential partners rather than observers.
5. **Foster cross-disciplinary literacy, collaboration, and opportunities:**
    - **For climate domain experts**, the community offers direct exposure to formal planning and reasoning tools that address problems at the core of climate decision-making: decision-making under uncertainty, multi-stakeholder coordination, constrained resource allocation, and risk-aware policy design.
    - **For planning and reasoning experts**, the community offers direct exposure to the challenges and opportunities of developing and deploying AI and robotics applications in service of climate challenges, including navigating unstructured environments for robotics, multi-faceted planning, optimization, and decision support domains for climate justice, etc.

## Connect
{% include channel-buttons.html %}

## Steering Committee
{% include committee-roster.html %}
{% assign contact = site.data.channels | where: "short", "Email" | first %}
<ul class="cta-links committee-contact">
  <li><a href="{{ contact.url }}"><i class="{{ contact.icon }}" aria-hidden="true"></i> {{ contact.name }}</a></li>
</ul>

## Thanks to our Sponsors
<div class="sponsor-logos">
{%- for supporter in site.data.supporters %}{% if supporter.sponsor %}
  <a href="{{ supporter.link }}" target="_blank" rel="noopener noreferrer"><img src="{{ supporter.logo | relative_url }}" alt="{{ supporter.name }}" /></a>
{%- endif %}{% endfor %}
</div>

<!-- Volunteer to help review: <https://docs.google.com/forms/d/e/1FAIpQLSdKMIwb6lwynWyx-4Sg1FcS1ER3lwRj4cC6x0YliZzPpC48wg/viewform> -->
