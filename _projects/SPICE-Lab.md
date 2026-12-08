---
layout: project
title: SPICE Lab
date: 2026-12-08
description: turn spice code into schematics then watch it work using circuitJS
tags:
  - electronics
  - SPICE
  - programming
---
during CMOS I i was asked to simulate a lot of circuits using spice but infortunate for me, the flavor of spice that our professor prefered was HSPICE.😢

for those unfamiliar, HSPICE has no GUI so you have to write the netlist yourself.
this was supposed to help us learn spice code (which i guess it did but it became pointless after some point in my opinion)

the assignment that sent me over the edge was this one.
![](/SPICE-Lab-1796765699961.png)
I bet some old heads would shake their heads if they saw us complaining about such a simple amplifier, but anyways i cheated and did the schematics in LTSPICE and exported it to HSPICE.

but one thing i couldn't do was the opposite, turning already made spice code into a schematic.
i remembered this and vibe coded something that worked better than i thought would work.

this is a work in progress but i decided to put this up here for now.

### the codes and circuit examples i've used in this
- https://rincon-mora.gatech.edu/spice/ this list of spice code from [Prof. Gabriel A. Rincón-Mora](http://rincon-mora.gatech.edu/) from Georgia Tech
- https://github.com/pfalstad/circuitjs1 by Paul Falstad

<div class="spice-lab-fullwidth">
  <iframe
    src="{{ '/assets/spice-lab.html' | relative_url }}"
    title="SPICE Lab"
    style="width: 100%; height: 90vh; min-height: 700px; border: none; border-radius: 12px; display: block;"
    loading="lazy"
    allowfullscreen
  ></iframe>
</div>