---
title: Team
nav:
  order: 2
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

An interdisciplinary team of surgeons and computer scientists from Chang Gung Memorial Hospital, National Yang Ming Chiao Tung University and Chang Gung University.

{% include section.html %}

## Principal Investigator

<div class="team-row">
{% include portrait.html lookup="chih-jung-huang" %}
</div>

## Co-Principal Investigators

<div class="team-row">
{% include portrait.html lookup="ying-jia-lin" %}
{% include portrait.html lookup="i-fang-chung" %}
{% include portrait.html lookup="pang-yun-chou" %}
</div>

## Research Team

<div class="team-row">
{% include list.html data="members" component="portrait" filter="role == 'research-assistant' or role == 'resident'" %}
</div>

## Students

<div class="team-row">
{% include list.html data="members" component="portrait" filter="role != 'principal-investigator' and role != 'co-pi' and role != 'research-assistant' and role != 'resident'" %}
</div>
