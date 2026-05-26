---
layout: post
title: "State of AI Assisted Sofware Development"
date: 2026-05-26
categories: [ai, softwaredevelopment]
---

# DORA 2025: The State of AI-Assisted Software Development

> *"Successful AI adoption is a systems problem, not a tools problem."*
> — DORA 2025 State of AI-Assisted Software Development

Eleven years of DORA research have produced one durable insight: the highest-performing engineering organizations don't just adopt new tools — they become experts at the system of delivering value. They get better at getting better.

The 2025 State of AI-Assisted Software Development report, based on nearly 5,000 survey responses and over 100 hours of qualitative interviews, applies that same systems lens to AI. The result is the most comprehensive study of AI in software development produced to date — and it contains findings that should reshape how technology leaders think about adoption, investment, and organizational design.

Here is what the research says.

---

## AI Adoption Is Now the Standard

In 2022, a developer using AI was notable. By 2025, **90% of technology professionals use AI at work** — a 14-point increase over 2024 alone. The median respondent spends two hours per day interacting with AI tools, roughly one quarter of a standard workday.

More than 80% believe AI has increased their individual productivity. 65% report relying on AI at work a "moderate amount," "a lot," or "a great deal." And the adoption curve shows no signs of flattening — the median start date for AI adoption among survey respondents was April 2024, meaning most of the software development industry has less than two years of experience with these tools.

That last point matters. We are early. And the 2024 "anomaly" — where greater AI adoption correlated with *worse* software delivery performance — is, in 2025, beginning to resolve. Not because the technology changed overnight, but because people, teams, and organizations are adapting.

---

## What Changed From 2024

The 2024 DORA report produced a finding that surprised many practitioners: more AI adoption was associated with lower software delivery throughput and higher instability. Gene Kim, who co-authored the foreword to this year's report, called it "the DORA 2024 anomaly — an exciting mystery to be solved."

The 2025 data offers a partial resolution. Three relationships have shifted:

| Outcome | 2024 | 2025 |
|---|---|---|
| Valuable work (time on high-value tasks) | Negative | **Positive** |
| Software delivery throughput | Negative | **Positive** |
| Product performance | Neutral | **Positive** |

The interpretation: people have learned how to use AI better. They are offloading boilerplate and scaffolding to AI and reclaiming time for design, problem-solving, and creative work. Organizations have spent another year adapting their systems. AI tooling has matured.

But three outcomes remain stubbornly unchanged:

- **Software delivery instability** still increases with AI adoption
- **Burnout** shows no relationship with AI adoption
- **Friction** shows no relationship with AI adoption

DORA's explanation is important. Burnout and friction are not keyboard-level problems. They are properties of the sociotechnical system — leadership, culture, process, workload expectations. AI turns up at the keyboard. These problems reside beyond the individual's reach until the surrounding organization changes around them.

---

## The Landscape of AI's Impact

For the technically minded, the report's core impact chart compares two people with the same role, team, environment, and processes. The person with higher AI adoption will, on average, show:

**Positive associations:**
- Higher individual effectiveness *(strongest and most consistent effect)*
- Higher code quality
- Higher team performance
- Higher organizational performance
- More time doing valuable work *(reversed from 2024)*
- Higher software delivery throughput *(reversed from 2024)*
- Higher product performance *(new in 2025)*

**Negative or neutral associations:**
- Higher software delivery instability *(persists)*
- No change in burnout
- No change in friction

The persistent instability finding traces directly to the engineering system. A team that has adopted AI but hasn't built strong testing pipelines, deployment automation, and fast feedback loops will generate more code faster — and more of it will break in production. AI amplifies velocity. Guardrails determine whether that velocity creates value or chaos.

---

## Seven Team Archetypes: A New Framework for Diagnosis

One of the most useful additions to this year's research is a cluster analysis that moves beyond aggregate metrics to identify **seven distinct team profiles**. These archetypes are defined by the combination of performance, stability, and well-being each team exhibits — and they provide a far more actionable diagnostic than a single performance score.

| Archetype | % of Sample | Signature |
|---|---|---|
| Foundational challenges | 10% | High burnout, high friction, low output across all dimensions |
| Legacy bottleneck | 11% | Reactive teams; unstable systems dictate the work |
| Constrained by process | 17% | Stable systems, but heavy process creates burnout and low impact |
| High impact, low cadence | 7% | Strong product performance undermined by high instability |
| Stable and methodical | 15% | Consistent quality at a deliberate pace; low burnout |
| Pragmatic performers | 20% | High throughput, low instability; functional but not peak engagement |
| Harmonious high-achievers | 20% | The virtuous cycle: stability, low friction, low burnout, strong outcomes |

A few things stand out.

First, the **speed vs. stability trade-off is a myth**. Clusters 6 and 7 — the top performers — excel at both throughput *and* stability simultaneously. The data has been making this argument for a decade; the cluster analysis makes it impossible to ignore.

Second, **nearly 40% of respondents are in the top two clusters**. Excellence isn't rare. It's observable, replicable, and within reach for most organizations.

Third, this framework allows leaders to diagnose teams with nuance. A "Constrained by process" team and a "Legacy bottleneck" team have very different root causes and require very different interventions. Applying the same fix to both will help neither.

The goal DORA identifies for every team, regardless of starting point, is movement toward the Harmonious High-Achiever state — not as a one-time destination but as an ongoing direction.

---

## The DORA AI Capabilities Model

The most significant new contribution of this year's report is the inaugural **DORA AI Capabilities Model** — an empirically derived set of seven organizational and technical capabilities proven to amplify the benefits of AI adoption.

These aren't best practices borrowed from intuition. They were identified through 78 in-depth interviews, input from subject-matter experts, and statistical analysis showing that when these capabilities are paired with AI adoption, outcomes improve measurably more than with AI adoption alone.

### 1. Clear and communicated AI stance

An organization's official position on how developers are expected and permitted to use AI tools. Without clarity, some developers act too conservatively (using AI less than they should for fear of overstepping) while others act too permissively (using it in ways that create risk). Both are costly.

The data shows that a clear AI stance amplifies AI's positive impact on individual effectiveness, organizational performance, software delivery throughput, and — notably — *reduces* friction. The content of the policy matters less than its clarity and communication.

### 2. Healthy data ecosystems

The overall quality, accessibility, and unification of an organization's internal data. When AI tools can learn from high-quality internal data rather than relying solely on generic foundational models, their impact on organizational performance is significantly amplified.

The practical implication: data engineering is not a separate workstream from your AI program. It is part of your AI program.

### 3. AI-accessible internal data

How deeply AI tools are connected to internal systems — codebases, documentation, databases. When AI has access to internal context, individual effectiveness and code quality both improve substantially. Generic AI has a ceiling. Context-aware AI does not.

### 4. Strong version control practices

Frequent commits and robust rollback capability are a psychological safety net for AI-assisted development. AI generates code at volumes and velocities that make version control discipline more important, not less. The ability to quickly undo a bad batch of changes is what allows teams to experiment without fear — and experimentation is where AI's compounding value lives.

### 5. Working in small batches

A long-established DORA capability that becomes even more powerful in the AI era. Smaller batches amplify AI's positive impact on product performance and reduce friction. Individual effectiveness gains are slightly moderated — but this is the correct trade-off. The goal is not maximizing lines of code generated. It is maximizing product value delivered.

### 6. User-centric focus

The most consequential capability in the model, and the one with the starkest consequence for ignoring it. In the presence of a user-centric focus, AI amplifies team performance significantly. In its *absence*, AI adoption **harms** team performance.

Speed without direction is expensive. AI can help teams move very fast in the wrong direction. A user-centric focus is the compass.

### 7. Quality internal platforms

The 90% of organizations that have adopted platform engineering are not all benefiting equally. Platform quality is the primary moderator of whether AI investment produces organizational returns. When platform quality is low, AI has a negligible effect on organizational performance. When quality is high, the effect is strong and positive.

The practical implication is unambiguous: **AI investment without platform investment will not yield organizational returns**.

---

## Platform Engineering: The Strategic Prerequisite

90% of organizations have adopted at least one internal developer platform. 76% have a dedicated platform team. 29% operate multi-platform environments, reflecting the shift from a one-size-fits-all model to federated, specialized platforms serving distinct domains.

The research on platform quality is worth reading carefully:

**Developers perceive the platform as a single entity.** They do not evaluate individual features in isolation. Their overall impression — whether the platform feels like a helpful partner or a source of friction — colors every specific rating. You cannot fix a bad platform by improving one feature. The holistic experience is the product.

**The biggest gap is feedback and automation.** Core technical capabilities (security, reliability) are perceived as well-provided. The capabilities that consistently lag are providing clear feedback on task success or failure, and automating repetitive tasks. These are the exact capabilities that translate developer effort into flow rather than friction.

**Platform quality gates AI ROI.** This is the finding that should drive budget conversations. Organizations with low-quality platforms that invest heavily in AI tooling are essentially pouring investment into a system that cannot transmit the value to the organizational level. The platform is the distribution layer for AI returns.

---

## Value Stream Management: The Force Multiplier

DORA's research confirms that value stream management (VSM) — the practice of visualizing, analyzing, and improving the flow of work from idea to customer — is the capability that turns AI investment into competitive advantage.

The mechanism is straightforward: without a systems-level view of where work actually flows and where it gets stuck, AI gets applied to the wrong problems. A team might use AI to generate code faster while the real bottleneck is a downstream code review process that can't keep pace. Speeding up code generation in that scenario doesn't improve delivery — it creates a larger queue at the bottleneck.

VSM ensures that AI is applied to the constraints that actually matter. It is what separates disorganized activity from focused improvement.

---

## The Sociocognitive Dimension

The report includes a section that stands apart from most engineering research: a study of how AI adoption affects how developers experience their work.

The findings are reassuring on some fronts. Higher AI adoption is associated with **greater authentic pride** in work — specifically because AI frees developers to spend more time on valuable, self-directed tasks. Developers do not feel that AI-assisted code is "less theirs." The tools are experienced as sophisticated assistants, not autonomous collaborators who dilute ownership.

Meaningfulness of work, need for cognition, and existential connection to colleagues showed no significant change with AI adoption. Whether that reflects adaptation, early-stage effects not yet detectable, or genuine resilience in developers' professional identity remains an open question worth monitoring.

One signal from qualitative interviews is worth flagging: in some organizations, AI-enabled productivity gains have invited higher expectations from stakeholders — shorter deadlines, more ambitious roadmaps. If AI capacity gains are captured entirely by the business rather than reinvested in the team, burnout and friction will not improve regardless of how good the tools get.

---

## What Leaders Should Do Now

The report's practical recommendations can be distilled into five actions:

**1. Publish and socialize your AI policy.**
Ambiguity is not neutral — it is actively costly. A clear, communicated stance on permitted tools, expected usage, and data privacy boundaries is proven to amplify AI's positive effects. Give developers the psychological safety to experiment.

**2. Assess your platform quality before scaling AI tooling.**
Run an honest evaluation of your IDP against the capabilities DORA measures: does it behave as expected, provide clear feedback, automate repetitive tasks, and abstract infrastructure complexity? If the answer is no to several of these, address the platform before expanding AI investment.

**3. Invest in data engineering as part of your AI program.**
Connecting AI tools to internal codebases, documentation, and data sources is not optional. It is the difference between generic assistance and context-aware amplification. Treat it as an infrastructure investment, not an afterthought.

**4. Diagnose which team archetype you're in — and aim for the right target.**
Use the seven team profiles as a diagnostic. Understand whether your team's challenges are rooted in technical instability, process overhead, or well-being deficits — and apply interventions matched to the root cause, not generic best practices.

**5. Map your value stream before applying AI to it.**
Identify where work actually slows down before deploying AI to speed it up. VSM is not a heavyweight process — it is a focused conversation about flow that turns AI investment from localized wins into organizational advantage.

---

## The Bottom Line

The 2025 DORA research offers a more optimistic picture than 2024 — not because the fundamental challenges have disappeared, but because adaptation is real and measurable. Teams are learning. Organizations are maturing. The tools are improving.

But the finding that matters most has not changed: **AI is an amplifier**. It returns the most to organizations that have done the foundational work — platform quality, data accessibility, version control discipline, user focus, clear policies. It offers the least to organizations that haven't.

The gap between the Harmonious High-Achievers and the teams stuck in Foundational Challenges is not primarily a function of which AI tools each team uses. It is a function of the organizational system those tools operate within.

That system is the work. The tools are the accelerant.

---

*Based on: DORA 2025 State of AI-Assisted Software Development, Google LLC. Licensed under CC BY-NC-SA 4.0. Full report, capabilities model, and community resources available at [dora.dev](https://dora.dev).*