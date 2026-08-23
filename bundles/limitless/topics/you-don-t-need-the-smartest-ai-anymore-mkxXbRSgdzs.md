---
type: Topic
title: You Don't Need the Smartest AI Anymore
description: Grok 4.5 and Meta's first paid model MuSpark 1.1 mark the frontier's split into
  two markets — intelligence versus price — as the hosts argue cheap agentic workhorse models
  will absorb 80-90% of AI work while Fable-class models orchestrate the rest.
tags:
- grok
- meta-ai
- ai-pricing
- ai-agents
- model-routing
- token-economics
status: stable
published_at: '2026-07-16T15:34:02+00:00'
generated:
  by: llm-wiki/0.1.0
  at: '2026-08-15T17:25:57Z'
verified:
  by: llm-wiki-skill/claude
  at: '2026-08-15T18:48:00Z'
sources:
- id: you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs
  resource: https://www.youtube.com/watch?v=mkxXbRSgdzs
  title: You Don't Need the Smartest AI Anymore
---

# Overview

Prompted by 48 hours in which Elon shipped Grok 4.5, OpenAI took GPT 5.6 global, and Meta charged for a frontier model for the first time ever, the hosts declare the end of a five-year deal in AI: models no longer get smarter and cheaper simultaneously. Since Fable 5 arrived at premium prices, the frontier has split into two commodities — intelligence and price — and Grok 4.5 and Meta's MuSpark 1.1 are deliberately not trying to beat Fable 5; they bet that 90-95% of frontier intelligence at a tenth the price is the model that fills "the middle ground" of every enterprise and agent workflow, where agents making tens of thousands of tool calls a month make token cost the binding constraint.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]

They dig into how the cheap models get cheap — parallel agent architectures, a "master agent" planner in MuSpark, bare-metal GPU optimization at SpaceX AI, and Cursor's usage data informing Grok's request routing — and situate the shift in enterprise behavior: a Fortune 500 token-spend index down 20%, Microsoft adopting Chinese open-source models into Copilot, and usage caps at Coinbase and Walmart. The counterweights are Jevons paradox (Goldman projects 24x token consumption growth to 120 quadrillion tokens/month by 2030), the suspicion that Zuckerberg is heavily subsidizing MuSpark's price, and Anthropic — rumored to be the first AI lab to turn profitable in Q2 — proving expensive intelligence still prints money.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]

# Key points

- Grok 4.5 is built on SpaceX AI's ~1.5T-parameter v9 foundation model (3x the ~500B v8-small used all year), priced at $2 in / $6 out per million tokens; Elon calls it "Opus class" and a daily-driver workhorse rather than the smartest model.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- Efficiency claim: Grok 4.5 uses ~4x fewer tokens than Claude Opus 4.8 to complete the same task, working out to ~17x lower cost, achieved partly by spinning up parallel agents.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- SpaceX AI's $60B Cursor acquisition supplied usage data on how people use coding models, training Grok 4.5 to route requests and pre-calculate task costs; Grok 5/5.5 (5-10T parameters) are expected within months, with a 2T-parameter model targeted for August.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- Meta went closed source: MuSpark 1.1, announced by Zuckerberg's first X post in three or four years, costs $1.25 in / $4.25 out — cheaper than China's GLM 5.2, the previous cheapest serious model — after Meta spent ~$35B chasing a frontier model.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- MuSpark 1.1's edge: a master agent plans then delegates to sub-agents instead of running full model weights per query; it is an omni model (video/image/text in), strong at computer use (fine-tuned to Instagram, WhatsApp, Facebook), and it topped the health benchmark.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- Meta's API presumably runs on in-house MTIA 400 silicon (400% faster than the prior generation, 51% more HBM) within a reported $250B one-year buildout toward ~14 GW of data-center capacity — the hosts read the closed-source turn as "the model is now the product."[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- The price ladder cited: Fable 5 at $10/$50, GPT 5.6 at $5/$30, Opus at $5/$25, Grok 4.5 at $2/$6, MuSpark at $1.25/$4.25, and GPT 5.6 Luna cheapest at $1/$6 — an intelligence war up top, a price war in the cluster below.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- A Fortune 500 "Silicon Token Expenditure Index" is down 20%, signaling enterprises hunting cheaper alternatives; Microsoft is adopting Chinese open-source models into Copilot, Amazon killed its internal token leaderboard, and Coinbase and Walmart set usage caps.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- Goldman projects token consumption multiplying 24x between 2026 and 2030 to ~120 quadrillion tokens per month — Jevons paradox meaning cheaper tokens drive higher total spend, though cheap models often burn more tokens per task.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- One host suspects Zuckerberg is massively subsidizing MuSpark's pricing to justify AI capex to shareholders ahead of Q2 earnings, and won't believe the cheap-model thesis until these labs post profits.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- Anthropic is rumored to have turned profitable in Q2 — which would make it the first AI lab to do so — precisely by charging premium prices for enterprise-grade intelligence; it may IPO later this year.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]
- The hosts predict a multi-lab future (5-10 labs, each best at different tasks) with model routing — what Cursor built and Open Router might pivot to — as the killer layer that sits on top and picks the right model per sub-task.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]

# Takeaways

The hosts conclude the AI commodity has permanently diverged into two markets: cost-per-intelligence is the right lens for the ~80% of routine work, while for the ~20% where capability, reliability, and verification matter — frontier math, high-stakes business building — there is effectively no limit to what companies will pay for Fable-class models. Compute-rich players like SpaceX AI (heading toward 20T-parameter models) and Meta (15 GW on vertically integrated silicon) are serious threats in the price war; cheap models are "here to stay in a very big way," and their real payoff is creative unlock — builders trying wild ideas because a run costs $10 — with routing layers and long-horizon agents defining the next meta.[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]

[^you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs]: "You Don't Need the Smartest AI Anymore", Limitless Podcast, YouTube, 2026-07-16 [Mirrored transcript](/references/you-don-t-need-the-smartest-ai-anymore-mkxXbRSgdzs.md)

# Related topics

- [It's Time to Stop Ignoring Meta](/topics/it-s-time-to-stop-ignoring-meta-5V_pL715IWM.md) — same-series continuation — Meta's subscription push advances with first paid model MuSpark 1.1
- [Who Needs Claude When You Can Build It With Kimi K2.5?](/topics/who-needs-claude-when-you-can-build-it-with-kimi-fCOcHFnEqLU.md) — same-series continuation — cheap-model-over-frontier thesis started with Kimi K2.5
- [Elon's Plan to Overthrow Claude & ChatGPT](/topics/elon-s-plan-to-overthrow-claude-chatgpt-qNZiihlPL38.md) — shared-mechanism — Grok 4.5's half-price Opus-class play defines the price market
- [Not Using Opus 5 Will Cost You (A Lot)](/topics/not-using-opus-5-will-cost-you-a-lot-H7AQaSNu-Fk.md) — outcome — workhorse-under-frontier split arrives as Opus 5 under Fable
- [Stripe Just Bought Access to Every AI Model](/topics/stripe-just-bought-access-to-every-ai-model-3BqLn1A1kSE.md) — shared mechanism — the intelligence-versus-price split described there is exactly what makes a router monetisable: OpenRouter picks the cheapest capable model per prompt across 400+ models at ~100 trillion tokens a month
