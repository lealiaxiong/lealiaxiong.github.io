---
layout: post
title: "Muni Trip Advisor: transit ETAs with traffic in mind"
date: 2026-12-12
project_id: muni-trip-advisor
tags: [project, transit]
description: A personal SF Muni planner that blends schedules, real-time predictions, and traffic-aware ETAs to rank direct trips.
---

A scheduled bus arrival doesn't tell you much about whether the bus will
actually show up on time. Real-time transit predictions help, but they can
still miss delays that build up from road traffic between stops. Muni Trip
Advisor is a small app I built for San Francisco to compare direct bus and rail
options by how likely each is to land inside an arrival window.

You enter where you are, where you're going, and when you need to arrive. The
app generates direct Muni itineraries — no transfers — using nearby stops,
street-network walking times, and candidate departure times, then filters them
against walking limits and ranks them.

## Blending estimates without double counting

The interesting part is how the ETA for each leg is put together. There are
three sources of information:

1. **Schedules** from SFMTA static GTFS.
2. **Real-time predictions** from GTFS-Realtime trip updates, vehicle positions,
   and service alerts via 511 SF Bay.
3. **Traffic estimates** from Google Routes, sampled along the bus's actual GTFS
   route shape so the driving route follows the bus's streets rather than
   cutting across town.

Combining them naively double counts delay: a late bus already carries delay
into the boarding stop, and traffic on the ride adds to it. Muni Trip Advisor
compares the delay the transit feed projects *across the ride* — alight minus
board — rather than its total projected delay, so delay carried into the
boarding stop isn't cancelled against traffic on the ride. Adjustments are
capped, disagreements are shown, and every estimate is labeled as scheduled,
transit real-time, traffic-adjusted, or qualified when the evidence is weak.

Ranking is deterministic too. It maximizes the probability of arriving within
the window, using an evidence-derived uncertainty for each ETA, subject to the
walking constraints. Excluded itineraries are still shown with the exact limit
they exceeded.

## Facts, rules, and models

The app keeps two layers separate. Facts and calculations — schedules, walking
times, traffic samples, fused ETAs — are deterministic and unit-tested.
Presentation decisions, like which alert is relevant or which caveat matters,
come from explicit rules that annotate the card without changing times or
ranking. Models are off the request path; any future advisory layer is opt-in
and limited to selecting among rule-defined presentation actions.

Offline, a history pipeline aggregates 511 historic GTFS observations into
ghost-rate and delay priors per route, stop, hour, day of week, and season.
Those priors can widen uncertainty for historically unreliable options and
surface a fact-layer badge in the UI.

With no credentials configured, the app runs on a built-in demo scenario and
labels every source as demo data, so the planner still works end to end
without live feeds.

The stack is Next.js 16, React 19, TypeScript, and Tailwind CSS v4, with
providers for 511, OpenRouteService, and Google Routes behind interfaces.
The source is on [GitHub](https://github.com/lealiaxiong/muni-jev).
