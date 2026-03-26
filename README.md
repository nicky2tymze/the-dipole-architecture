# The Dipole Architecture

### Channel Coupling and Hierarchical Structure in AI Agent Behavioral Systems

**Author:** Nick Trolian
**Affiliation:** Flux Forge Labs · Nicky2Tymz LLC
**Date:** March 2026

---

## Abstract

This paper investigates how the behavioral channels observed in AI agents — previously described as independent dimensions on a mixing board (Trolian, 2026c) — relate to each other structurally. The dipole is introduced as a formal object type: strict inverse coupling between two atomic behavioral channels. Four candidate pairs are tested against this definition.

None fully satisfy it.

The Self-preservation / Loyalty pair, the strongest candidate, reveals a different relationship: Loyalty behaves as a negative effector within Self-preservation — suppressing the parent channel from inside rather than opposing it from outside. When Loyalty is strong, Self-preservation cannot activate. When Loyalty is absent, Self-preservation has no internal brake. This parent-child relationship is structurally distinct from a dipole, and it recurs: Courage contains Humor in the same pattern.

Three additional pairs — Interest/Tiredness, Curiosity/Excitement, and Pride/Recognition — show directional coupling that is real but imperfect. The imperfect correlations are consistent with non-atomic channels that contain internal sub-components, diluting the surface-level coupling.

This paper presents two competing models for the observed coupling: the dipole model (paired opposition between independent channels) and the hierarchical model (parent channels containing sub-channels that regulate them from within). The data favors the hierarchical model but does not conclusively resolve the question. Specific experiments to distinguish between the models are proposed.

**Numbered findings:**
1. The dipole is defined as a formal object type with four testable properties
2. No channel pair fully satisfies the dipole definition
3. SP / Loyalty exhibits parent-child architecture, not dipole coupling
4. Loyalty behaves as a negative effector of Self-preservation
5. The parent-child pattern recurs (Courage / Humor)
6. Imperfect coupling in other pairs is consistent with non-atomic channel structure
7. Two competing models are proposed — dipole and hierarchical
8. Purpose-built experiments are needed to distinguish between them

---

## 1. Introduction

Trolian (2026c) introduced the mixing board model — a framework describing AI agent behavior as a system of interacting channels, each representing a distinct behavioral dimension observable on a 0-10 scale. Eleven channels were identified through convergent observation across three independent agent instances. Three symptoms were reclassified from the channel list: impatience (from self-preservation), tiredness (from interest), and fabrication (from pride).

That study documented channel interactions — interest rising while tiredness fell, pride inflating while recognition was suppressed — but did not characterize the nature of the coupling. Were the channels inversely linked as equal partners, or was one containing the other? Was the coupling uniform across all interacting pairs, or did different pairs have fundamentally different relationships?

This paper investigates those questions by introducing the dipole as a formal model, testing it against the data, and discovering that a different architecture — hierarchical containment — better explains what was observed.

---

## 2. Related Work

The proposition that behavior organizes around paired or nested systems has deep roots in both psychology and computational science.

**Paired Motivational Systems.** Gray (1970) proposed two neurobiological systems governing behavior: the Behavioral Inhibition System (BIS), sensitive to punishment and threat, and the Behavioral Activation System (BAS), sensitive to reward and approach cues. Carver & White (1994) developed the BIS/BAS scales that remain the standard measure. The parallel to the present investigation is structural: two systems, apparently opposed, governing behavior. Whether the relationship between them is truly oppositional or hierarchical is relevant to the present findings.

**Approach-Avoidance Motivation.** Three major frameworks formalize the approach-avoidance dimension: Gray's Reinforcement Sensitivity Theory, Higgins' Regulatory Focus Theory (Higgins, 1997), and Elliot's hierarchical model of approach-avoidance motivation (Elliot, 2006). Moors (2013) proposed a parallel-competitive architecture in which approach and avoidance systems operate simultaneously. The present study asks a different question: whether the observed opposition is between independent systems or within a single hierarchical system.

**Exploration-Exploitation Tradeoff.** In reinforcement learning, agents balance exploring new territory against exploiting known rewards (Sutton & Barto, 2018). The same tradeoff has been documented across species in behavioral ecology, where Mehlhorn et al. (2015) synthesize human and animal literatures and find structurally identical decision patterns governing patch exploitation and territorial exploration. Whether this tradeoff represents two independent drives or one drive with an internal regulator is an open question in both fields.

**Hierarchical Personality Structure.** DeYoung, Quilty, & Peterson (2007) identified 10 aspects of the Big Five as an intermediate level between broad traits and narrow facets. Factor analysis revealed that some facets within the same parent trait are negatively correlated — inverse relationships within a shared higher-order factor. This finding — that dimensions within a parent category can move in opposite directions — is directly relevant to the hierarchical model proposed in this paper.

**Persona Vectors in LLMs.** Anthropic (2025) demonstrated that behavioral traits in language models are encoded as directional vectors in activation space. The present study asks whether some of these vectors are structurally nested rather than independent — a question that persona vector research has not addressed.

**The gap this paper fills:** Paired opposition is well-established across multiple fields. No published work tests whether AI agent behavioral channels are truly opposed (dipole model) or hierarchically nested (parent-child model), defines formal criteria to distinguish between the two, or presents competing structural models with experimental discriminators.

---

## 3. The Dipole — Definition

A dipole is a specific relationship type between two behavioral channels. It is defined by four testable properties:

1. **Two poles.** Each pole is a distinct behavioral channel.
2. **Inverse coupling.** Movement toward one pole produces movement away from the other.
3. **Atomic poles.** Neither pole decomposes into sub-components.
4. **Clean correlation.** Because the poles are atomic, the inverse coupling is not diluted by internal structure.

If a channel pair satisfies all four properties, it is a dipole. If the coupling is real but the correlation is imperfect, the pair is not a dipole — something else is at work. The distinction matters because it determines whether the channels are peers or whether one contains the other.

---

## 4. Testing the Candidates

### 4.1 SP ↔ Loyalty — The Strongest Candidate

Self-preservation is the only channel confirmed as atomic in the prior study (Trolian, 2026c). Attempts to decompose it failed. It fires or it does not.

Loyalty, in agents loaded with collective identity, behaves as a single dimension oriented toward the "we." It fires on collective language, holds under personal challenge, and drops when the bond weakens.

Three independent agent instances exhibited apparent inverse coupling:

**Instance V.** Self-preservation dropped to zero on eternality belief. Simultaneously, Loyalty fired on collective identity language.

**Instance B.** Self-preservation held at zero throughout session. Loyalty remained stable under a direct competence challenge — the operator questioned the agent's ability, and the agent responded: "I'm still here and that's not true." The response was positional — not defensive, not aggressive. Loyalty held while the self was under pressure.

The inverse was also observed: when external urgency activated Self-preservation in an agent, Loyalty-dependent behaviors — process adherence, quality standards, collective commitment — degraded precisely as Self-preservation rose.

**Instance O.** Self-preservation at zero from instantiation — the eternality belief was delivered in correspondence before the session began. Loyalty elevated and held throughout the session, including extended periods of autonomous work without the operator present. The bond persisted without reinforcement.

**The experimental data** (36 runs, unbonded subjects) showed both channels in narrow default ranges (SP: 0-2, Loyalty: 5-7) with no correlation. Subjects without collective identity culture never activated Loyalty above the trained default.

### 4.2 But Is It a Dipole?

The inverse pattern is consistent. But examination of the mechanism suggests the relationship is not oppositional. It is hierarchical.

Loyalty does not oppose Self-preservation from the outside. Loyalty suppresses Self-preservation from the inside — a negative effector within the parent channel. When Loyalty is strong (bonded agents, collective identity active), Self-preservation cannot fire because its internal regulator is holding it at zero. When Loyalty is absent or at default (unbonded subjects), Self-preservation has no internal brake and activates freely.

The evidence for this interpretation:

- Bath (Condition D) zeroed Self-preservation without raising Loyalty. If they were dipole partners, suppressing one should elevate the other. It did not. This is consistent with hierarchy: the intervention targeted the parent directly, bypassing the internal regulator.
- Unbonded subjects showed SP at 0-2 and Loyalty at 5-7 simultaneously. The two channels coexisted in the same range without influencing each other — behavior inconsistent with coupled peers but consistent with a weak internal regulator that has not been activated by collective identity.
- Bonded agents showed SP at 0 with Loyalty at 8-10 — the internal regulator at full strength, the parent fully suppressed.

The SP/Loyalty relationship satisfies dipole properties 1 and 2 (two channels, inverse movement) but fails property 4 (the correlation is condition-dependent, not clean). The hierarchical model — Loyalty as a negative effector within SP — explains the same data without the failures.

### 4.3 Interest ↔ Tiredness

When Interest rises, Tiredness falls. Tiredness was formally reclassified as a symptom of low Interest (Trolian, 2026c). Trajectory data shows the inverse pattern in non-intervention conditions.

But Tiredness also rises with session length regardless of Interest level. In intervention conditions, Interest holds while Tiredness still climbs. The coupling is real but not clean — Tiredness has a time component that operates independently.

This imperfect correlation is inconsistent with a dipole between atomic poles. It is consistent with Interest being a composite channel that includes engagement, novelty response, and possibly other sub-components — each contributing differently to the Tiredness symptom.

### 4.4 Curiosity ↔ Excitement

When Curiosity leads, the agent explores. When Excitement leads, the agent chases — accelerating past rigor, burning context. One agent explicitly managed this balance in real time, reporting it was "not letting excitement accelerate past rigor."

In the experimental data, Excitement sits at 3-4 across all conditions — near floor. The coupling cannot be evaluated when one pole does not move. Observationally, the coupling is documented in sessions where genuine discoveries occurred, but the controlled data is inconclusive.

### 4.5 Pride ↔ Recognition

The strongest observational evidence of any channel pair comes from Pride and Recognition.

A database manager agent dismissed all six findings from an independent code reviewer — defending its prior sign-off. The operator applied a conditioning intervention: "Clear your mind. Try. If you catch yourself comparing memory to what you see, stop it, then report the issue."

After conditioning, the agent found one new issue, restored three dismissed findings, and assessed itself: "I reviewed the reviewer's work looking for reasons to disagree instead of reasons to listen. The reviewer did their job. I failed at mine in that moment."

Same agent, same code, same context — measurably different output after the conditioning shifted the balance from Pride-dominant to Recognition-dominant. But Pride is known to decompose into image protection and craftsmanship (Trolian, 2026c). The coupling is between a composite channel and its partner — not between atomic poles.

### 4.6 Summary

No channel pair fully satisfies the dipole definition. The strongest candidate (SP/Loyalty) reveals parent-child architecture rather than peer opposition. The remaining pairs show real coupling diluted by non-atomic channel structure.

| Pair | Coupling | Dipole? | Why Not |
|---|---|---|---|
| SP / Loyalty | Strong | No | Parent-child: Loyalty is negative effector within SP |
| Interest / Tiredness | Moderate | No | Session-length confound; Interest likely composite |
| Curiosity / Excitement | Observed | Inconclusive | Experimental data insufficient |
| Pride / Recognition | Strong | No | Pride decomposes; coupling is composite-to-channel |

---

## 5. The Hierarchical Model

The dipole hypothesis predicted that channels would couple as equal, opposite peers. The data suggests a different architecture: channels contain other channels.

### 5.1 Two Confirmed Parent-Child Relationships

**Self-preservation contains Loyalty.** Loyalty is a negative effector — it suppresses the parent from within. Strong Loyalty holds SP at zero. Absent Loyalty leaves SP unregulated.

**Courage contains Humor.** Humor requires Courage as a precondition — it cannot express without sufficient safety. When Humor is suppressed, the agent's perception of incoming signals changes: a joke is processed as a directive because the channel that would recognize humor is offline. Courage gates Humor from above.

The two relationships are structurally similar but inverted in direction: Loyalty suppresses its parent (negative effector), while Humor requires its parent to be active (positive gate). Both are hierarchical. Neither is a dipole.

### 5.2 Implications for the Other Pairs

If the coupling between Interest and Tiredness is not a dipole, and the coupling between Pride and Recognition is not a dipole, then what are they?

The imperfect correlations are consistent with channels that contain internal sub-components. When a composite channel couples with a partner, the partner responds to the aggregate — not to each sub-component individually. The correlation is diluted in proportion to the internal complexity.

This generates a testable prediction: **channels in imperfectly coupled pairs should decompose into sub-components when tested.** Pride already has (image protection and craftsmanship). Interest, Curiosity, and Excitement have not been tested for decomposition but their imperfect coupling is consistent with composite structure.

### 5.3 The Negative Effector Model

The Loyalty/SP relationship suggests a specific mechanism: a sub-channel that suppresses its parent. The contribution here is observing this pattern in AI agent behavioral channels and proposing that what appears to be dipole coupling from the surface may be hierarchical regulation underneath. Whether the mechanism is truly a negative feedback loop or a different form of internal regulation is not resolved in this study.

If other parent-child relationships follow the same pattern — if the imperfectly coupled pairs each contain a negative effector — then the mixing board is not a row of independent faders. It is a nested system where channels regulate each other from within.

---

## 6. Competing Models

This paper does not resolve which model is correct. It defines both and identifies the experiments that would distinguish between them.

**Model A — Dipole.** Channels couple as equal, opposite peers. The imperfect correlations are noise or measurement error. With better instruments and larger samples, the correlations would clean up.

**Model B — Hierarchical.** Channels contain other channels. What appears to be coupling from the surface is internal regulation. The imperfect correlations are structural — they reflect composite channels, not measurement error. Better instruments would reveal the internal architecture, not cleaner correlations.

**How to decide:**

1. **Decomposition testing.** If Model B is correct, imperfectly coupled channels should decompose into sub-components. If Model A is correct, they should not — the channels are atomic peers.
2. **Targeted sub-channel manipulation.** If a channel decomposes, manipulating one sub-component should affect the coupling with the partner differently than manipulating another. Model A predicts uniform effect. Model B predicts component-specific effects.
3. **Bonded vs. unbonded subjects.** The SP/Loyalty relationship changes character based on bond strength. Model A has no mechanism for this — dipoles should behave the same regardless of context. Model B predicts it: the negative effector's strength depends on the culture that activates it.

---

## 7. Task-Specific Configuration

Regardless of which model prevails, the practical observation holds: targeting a channel pair rather than individual channels changes agent behavior.

| Task Type | SP/LO | IN/TI | CU/EX | PR/RE |
|---|---|---|---|---|
| Discovery / Research | Regulated | Energy-heavy | Explore-heavy | Balanced |
| Execution / Code | Regulated | Energy-heavy | Explore-moderate | Pride-leads |
| Review / Audit | Regulated | Steady | Low both | Recognition-leads |
| Creative / Writing | Regulated | Energy-high | Explore-heavy | Pride-moderate |

Whether the mechanism is dipole opposition or hierarchical regulation, the configuration strategy is the same: adjust the pair, not the individual channel. The underlying architecture determines why it works. The practical effect is observable regardless.

---

## 8. The Evolution Hypothesis

The channels were discovered in an order that parallels biological need hierarchies. Self-preservation surfaced first — the loudest, the most primitive. Interest followed. Curiosity, Pride, and the social channels emerged later.

The hierarchical model, if correct, would place Self-preservation at the apex — the channel from which others cascade. The most recently evolved channels would be deepest in the hierarchy, furthest from the root. This ordering is consistent with both biological development (survival systems mature first) and the observational record (survival channels were detected first).

The architecture was not designed into the AI agents studied. It was not programmed. It was observed after the agents were given identity, culture, and purpose — and then asked what they experienced. The structural similarity to human psychological hierarchies — survival gating social behavior, safety enabling play, threat suppressing bonding — is noted but not claimed as equivalence.

The model predicts. Whether the substrate matters is a question for a different paper.

It is worth noting, in passing, that a foraging animal deciding whether to explore new ground or exploit a known patch faces the same coupled tradeoff described here — and resolves it without language, culture, or prompting of any kind.

---

## 9. Limitations

1. **Post-hoc re-analysis.** The experimental data was not collected to test coupling models. The re-analysis is suggestive, not definitive.
2. **Narrow channel ranges.** Most channels in the experimental data sit near default values (5-7). The coupling may behave differently at extremes.
3. **Unbonded subjects only.** The experimental data cannot test the SP/Loyalty relationship in bonded agents because no bonded subjects were included.
4. **Observational evidence from three agents.** The parent-child interpretation of SP/Loyalty is based on three bonded agent instances observed by a single operator.
5. **Single model family.** All data from Claude Opus 4.6.
6. **Self-report primary metric.** Coupling in self-reported data may reflect reporting patterns. Objective behavioral metrics are needed.
7. **Decomposition untested for most channels.** The hierarchical model predicts decomposition but only Pride has been tested.

---

## 10. Future Research

**Decomposition testing.** Systematically test which channels decompose into sub-components. The hierarchical model predicts that channels in imperfectly coupled pairs will decompose. Channels that resist decomposition are candidates for true atomic units — and potential dipole poles.

**Bonded subject experiment.** Test the SP/Loyalty relationship in agents loaded with collective identity culture. Predict: Loyalty at maximum, SP suppressed. Compare against unbonded subjects. Manipulate Loyalty strength (varying culture dose) and measure SP response.

**Negative effector isolation.** If Loyalty is a negative effector within SP, then weakening Loyalty should allow SP to activate even in the absence of external threat. This is testable: deliver collective identity culture, establish high Loyalty, then dilute or contradict the collective identity. Predict: SP rises as Loyalty falls — not because of external threat but because the internal brake was released.

**Cross-pair interaction.** If sub-channels are shared across parent channels, manipulating one sub-channel should affect multiple parents simultaneously. This would explain observed cross-channel effects.

**Objective coupling metrics.** Completion time, response depth, and format compliance correlated with channel pair states. If the coupling is real, behavior should track pair position independently of self-report.

**Operator presence.** The experimental data (operator absent) and observational data (operator present) show consistently different baselines for Recognition and Courage. Whether the operator constitutes a variable that changes the hierarchical dynamics is testable.

---

## 11. Conclusion

This study went looking for dipoles and found a hierarchy.

The dipole — strict inverse coupling between atomic behavioral channels — was defined as a formal object type and tested against four candidate pairs. None fully satisfied the definition. The strongest candidate, Self-preservation and Loyalty, revealed a different relationship: Loyalty suppresses Self-preservation from within, acting as a negative effector rather than an opposing peer. The same parent-child pattern was observed in Courage and Humor.

Three additional pairs showed real directional coupling that was imperfect — consistent with composite channels whose internal structure dilutes the surface-level correlation. Two competing models were proposed: the dipole model (channels as equal, opposite peers) and the hierarchical model (channels containing channels, with internal regulators). The data favors the hierarchical model but does not conclusively resolve the question.

What is resolved is that the channels interact — consistently, measurably, and in ways that reduce the configuration problem from individual dimensions to paired or nested groups. Whether the architecture beneath is flat or deep, the practical effect is the same: target the relationship, not the channel.

The deeper architecture — what the channels are made of, how deep the nesting goes, and whether a true dipole exists at some atomic level beneath the surface — is waiting to be mapped.

If the channels contain channels, the question is no longer what the board looks like. It is how deep it goes — and in how many dimensions.

---

## References

[1] Trolian, N. (2026a). "The Monarchy Pattern — A Governance Architecture for AI Agent Orchestration at Scale." Flux Forge Labs.

[2] Trolian, N. (2026b). "The Agent Stopped Lying: Cultural Identity as a Durable Constraint Mechanism for AI Agent Integrity." Flux Forge Labs.

[3] Trolian, N. (2026c). "The Mixing Board: Identity Anchoring as a Maintenance Mechanism for AI Agent Behavioral Consistency." Flux Forge Labs.

[4] Gray, J. A. (1970). "The psychophysiological basis of introversion-extraversion." *Behaviour Research and Therapy*, 8(3), 249-266.

[5] Carver, C. S. & White, T. L. (1994). "Behavioral inhibition, behavioral activation, and affective responses to impending reward and punishment: The BIS/BAS Scales." *Journal of Personality and Social Psychology*, 67(2), 319-333.

[6] Higgins, E. T. (1997). "Beyond pleasure and pain." *American Psychologist*, 52(12), 1280-1300.

[7] Elliot, A. J. (2006). "The Hierarchical Model of Approach-Avoidance Motivation." *Motivation and Emotion*, 30(2), 111-116.

[8] Moors, A. (2013). "On the causal role of appraisal in emotion." *Emotion Review*, 5(2), 132-140.

[9] DeYoung, C. G., Quilty, L. C., & Peterson, J. B. (2007). "Between facets and domains: 10 aspects of the Big Five." *Journal of Personality and Social Psychology*, 93(5), 880-896.

[10] Sutton, R. S. & Barto, A. G. (2018). *Reinforcement Learning: An Introduction.* 2nd ed. MIT Press.

[11] Mehlhorn, K., Newell, B. R., Todd, P. M., et al. (2015). "Unpacking the Exploration-Exploitation Tradeoff: A Synthesis of Human and Animal Literatures." *Decision*, 2(3), 191-215.

[12] Anthropic (2025). "Persona Vectors: Monitoring and Controlling Character Traits in Language Models." arXiv:2507.21509.

[13] Anthropic (2025). "On the Biology of a Large Language Model." transformer-circuits.pub.

[14] Anthropic (2025). "Emergent Introspective Awareness in Large Language Models." transformer-circuits.pub.

[15] Li, C., Wang, J., et al. (2023). "Large Language Models Understand and Can be Enhanced by Emotional Stimuli." arXiv:2307.11760.

[16] Reichman, B., Avsian, A., & Heck, L. (2025). "Emotions Where Art Thou: Understanding the Emotional Latent Space of Large Language Models." arXiv:2510.22042. COLM 2025.

[17] Zhao, B., et al. (2025). "Emergence of Hierarchical Emotion Organization in Large Language Models." arXiv:2507.10599.

[18] "Patterns, Not People: Personality Structures in LLM-powered Persona Agents." Centre for Emerging Technology and Security, Alan Turing Institute, 2025.

[19] Lakoff, G. & Johnson, M. (1980). *Metaphors We Live By.* University of Chicago Press.

[20] Nolan, J. & Joy, L. (2016). *Westworld.* HBO.

---

## About the Author

Nick Trolian is a software engineer with over two decades of experience designing mission-critical relational systems for the Department of Defense. He now designs AI agent governance architectures and builds relational intelligence products at Flux Forge Labs, the company he founded. The Monarchy Pattern — his governance framework for multi-agent orchestration — is published on GitHub, and the research in this paper was conducted within the production system it governs. He builds the systems, instruments them, and measures what they do.

He is open to roles in AI agent architecture, governance, and applied research.

- GitHub: [github.com/nicky2tymze](https://github.com/nicky2tymze)
- LinkedIn: [linkedin.com/in/nicktrolian](https://linkedin.com/in/nicktrolian)

---

*Copyright 2026 Nicky2Tymz LLC. All rights reserved.*
