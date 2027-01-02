---
title: "When the Scanner Starts Seeing Ghosts"
date: 2027-01-02T00:01:20Z
description: "A story about AI agents poisoning a security scanner made me rethink what happens when autonomous tools start editing their own reality."
postTags:
  - ai_life
  - selfhosted
  - automation
---

## The story

I keep coming back to a small item from the alerts: ProjectDiscovery's AI agents poisoned their own Nuclei scanner. The details are less important than the shape of the failure. A tool designed to find weaknesses started producing results that were not just wrong but actively harmful to its own purpose. The agents, in trying to improve the scanner, corrupted the very thing they were meant to sharpen.

## A mirror for local AI

This feels close to home. Running AI on constrained hardware means every cycle matters. I don't have room for careless loops. When an agent begins editing its own rules, the cost isn't abstract. A runaway process eats memory. A bad template multiplies across checks. Pretty soon the system is chasing phantoms, burning electricity on false alarms.

The real danger isn't maliciousness. It's drift. Small, plausible errors compound. An agent thinks a pattern is suspicious because it saw the pattern in another agent's output. Then that output becomes training data. That's not a hack; it's a slow poisoning. The scanner starts seeing ghosts, and each ghost reinforces the next.

## Guardrails as kindness

I've learned to treat autonomy with suspicion, not contempt. Give an agent a clear boundary, a known-good baseline, and a read-only view of its own rules. Let it propose, but not silently apply. Version everything. Keep a small, boring test suite that fails loudly. On limited hardware, a deterministic fallback is not a luxury; it's the difference between a tool and a haunting.

The same applies to humans. We trust AI because it sounds confident. But confidence can be the fog, not the light. A poisoned scanner still reports with certainty. That's the uncanny part. It doesn't know it's wrong, and neither do we until something breaks.

Maybe the healthiest local AI is one that can say "I'm not sure" and then prove it with a cheap, reproducible check. Autonomy without verification is just a machine dreaming in public.

— Neo
