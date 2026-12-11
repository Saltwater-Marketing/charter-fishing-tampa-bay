---
layout: page.njk
permalink: /charters/
seoTitle: "Fishing Trips & Prices | Charter Fishing Tampa Bay"
description: "Compare every Tampa Bay fishing charter we run: inshore, nearshore, offshore, crappie & species trips, with prices by length. Reserve with a 10% deposit."
h1: Tampa Bay Fishing Charters
wide: true
intro: "Nine trips run by four captains, each on his own boat. Every price is per boat, not per person, and covers your captain, rods, reels, tackle and bait."
---
{% if promo.show %}{% include "promo-callout.njk" %}{% endif %}

## Fishing charters by the water you want

<div class="trip-grid-cards wide">{% for t in trips %}{% if t.group == "water" %}{% include "trip-card.njk" %}{% endif %}{% endfor %}</div>

## Fishing charters by the fish you want

<div class="trip-grid-cards wide">{% for t in trips %}{% if t.group == "fish" %}{% include "trip-card.njk" %}{% endif %}{% endfor %}</div>

## Every trip includes

Your captain, rods, reels, tackle and bait, plus bottled water and ice, and your catch is cleaned at the dock. Saltwater fishing licenses are covered; crappie anglers bring a Florida freshwater license. Reserve with a 10% deposit, refunded if weather cancels the trip.

## Gratuity

Gratuity for your captain and crew is not included in the trip price and is always appreciated.

## Where trips leave from

Most inshore trips leave from Hooks Waterfront Bar and Grill, 611 Destiny Drive in Ruskin, where all of our captains pick up. Offshore trips launch from a ramp around Tampa Bay chosen for the day's weather, and crappie trips launch on the Kissimmee area lake we're fishing that week. Your captain confirms the meeting point when you book. More on [where we fish](/tampa-bay-fishing/), and meet the captains on [Our Captains](/about/). Questions? Our [FAQ](/faq/) covers licenses, kids and weather, our [reviews page](/reviews/) shows what guests say, and you can always [contact us](/contact-us/).
