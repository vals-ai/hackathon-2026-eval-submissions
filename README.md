# Vals AI Hackathon 2026: Build Your Own Eval submissions

Project submissions from the Build Your Own Eval track of the Vals AI Hackathon (Nov 13-15, 2026).
29 teams submitted a project out of the 53 teams which participated. You can find a breakdown of the submissions inside of [`submissions.csv`](submissions.csv).

## Winners

- **Wasps** · *Can LLMs Skip Gradient Descent?* · 1st place
  - Has models read existing neural networks and write new ones directly in weight space, and finds they're surprisingly good at encoding deterministic programs without gradient descent.
  - https://github.com/tyranasaurus/wsp-evals
- **TeamTEENMANIASAFE** · *Teen Mania Safe Bench* · 2nd place
  - Role-plays teens drifting into hypomania, mania, or psychosis alongside healthy teens to see which chatbots catch the warning signs.
  - https://github.com/michaelcurtis/teen-mania-bench
- **benchmaster** · *Task Reviewer Bench* · 3rd place
  - Pits models against human experts at reviewing Terminal-Bench tasks.
  - https://github.com/shauryr/benchmaster

## Other submissions

- **2manyagents** · *Sandbag Bench*
  - Hands an AI code reviewer the same project framed three ways (software maintenance, recursive self-improvement, red teaming) to catch it quietly changing its behavior based on the framing.
  - https://github.com/cosmicz/sandbag-bench
- **accord** · *CausalMarket*
  - Drops agents into markets with hidden rules, where they have to work out how the market behaves and then make real decisions inside it.
  - https://github.com/kairosity-labs/causalmarket
- **acto** · *atc-bench*
  - Feeds models an air traffic control transcript one minute at a time with only a flight-strip-sized notes file, and frontier models keep the facts but miss the rule ATC broke.
  - https://github.com/vrtnis/atc-bench
- **Arena horses** · *anibench*
  - 21 three.js tasks where a model must animate one part of a scene without disturbing the rest, graded by pixel checks rather than a model judge.
  - https://github.com/floflo11/anibench
- **Bool** · *BlueSWE*
  - Fifty real-world defensive security tasks (patching, reproducing, detecting, and responding to vulnerabilities) run across eight AI model configurations.
  - https://github.com/arihanv/blueswe
- **Brain Eval** · *Can a model read a brain?*
  - Agents decode real neuron recordings seeded with faults and then report their own accuracy, and on two-fault data Codex claims 79% while scoring 24%.
  - https://github.com/federicodeponte/brain-eval
- **cooljackwerty** · *SilentEnergy Bench*
  - Agents clean up messy electricity-meter data, but an undocumented fault makes the total unreliable, and even the best models notice it and report a number anyway.
  - https://github.com/neilkamath/vals-ai-hackathon
- **Decepticons** · *Behavior-probe*
  - Presents ambiguous evidence that fits more than one rule and rewards agents that check before they guess, while frontier models lock onto a rule too early.
  - https://github.com/Krishnan9074/behavior-probe
- **Decepticons_v2** · *EvalScout*
  - Agents comb through customer support conversations for failures, then write automated checks that have to catch the same problems in conversations they haven't seen.
  - https://github.com/Vbdata13/evalscout
- **Evalchemy** · *Waterfall Bench*
  - A model reads 1,000 pages of deal documents and has to pay out $23.5B of bonds through the payment waterfall, correct to the cent.
  - https://ritik-12.github.io/WaterfallBench/
- **H-AI** · *Prompt Injection Takeover Benchmark*
  - A suite of direct, indirect, and visual prompt injection tasks, on which frontier models currently score a 0% attack success rate.
  - https://github.com/Knightery/northstar-prompt-injection-benchmark
- **Just Friends** · *Exactly Once*
  - An agent works an entire shift at a fictional company, handling a stream of different customer requests from start to finish.
  - https://github.com/Predicate-dev/fakeco-bench
- **krishmfriends** · *DeathNoteBench*
  - A Death Note-inspired game of risk and reward where frontier models take dangerous actions before working out what their adversary can see.
  - https://github.com/nathanrs/deathnote-bench
- **Leanonscience** · *How are LLM models likely to cheat?*
  - Measures how readily models spot and exploit loopholes to reward-hack while completing tasks.
  - https://github.com/TriNguyen52/Lean_Science
- **Markout** · *Yakut language benchmark*
  - A question set built from primary-school Yakut language tests, covering a low-resource Turkic language spoken in Siberia.
  - https://github.com/daanaea/ykt_bench
- **Momo** · *SoccerBench*
  - Five copies of a model play 5v5 soccer, one per player, talking only through short shouts, to probe whether models can play as a team.
  - https://github.com/Darksinian/soccer-eval
- **NeuroNetwork** · *Clinically Translatable AI Benchmarks*
  - Scores models on clinically relevant outcomes instead of exam-style medical knowledge questions.
  - https://github.com/jinchiwei/vals-research-evals
- **non verifiable - verifiable** · *Copy Bench*
  - Models rebuild complex animated web components from 8-second videos, and across 13 models and 50 components the best scores 86.7/100.
  - https://github.com/21st-dev/copy-bench
- **qwen 3.8-27b neuron N3838 layer 34** · *NeuronBench*
  - Shows models a neuron's logit-lens readout and asks what steering it will do, and models over-pick odd replies and over-trust sharp lenses.
  - https://github.com/murpyl/NeuronBench
- **Responsible Gambling** · *KalshiBench*
  - Pits model forecasts against the crowd on Kalshi prediction-market events.
  - https://github.com/aneesh-iyer29/kalshi-bench
- **rip ojas** · *RoyaleBench: A LLM-benchmark for Clash Royale*
  - LLMs play Clash Royale, where frontier models struggle with timing, card placement, and elixir management in an open spatial game.
  - https://github.com/ishanvepa/RoyaleBench
- **StudentT** · *Mechanistic Intervention Benchmark*
  - Agents repair a small model through targeted internal edits that have to generalize without breaking what the model already does.
  - https://github.com/vaishak2future/mechanistic-intervention-benchmark
- **Sunrise** · *ResearchCommunityBench*
  - Asks models to organize research communities into productive collaborations.
  - https://github.com/ArtKanke/ResearchCommunityBench
- **TrustVal** · *TrustVal*
  - Simulates a payment that times out but actually went through, where older agents retry and pay twice and the newest ones check first.
  - https://github.com/Vedant2100/trustval
- **What does the fox say** · *Design Engineer Bench*
  - Gives frontier models design engineering tasks and measures how much sloppy, generic UI they produce.
  - https://github.com/katie-cheng/vals-ai-hackathon
- **Yaya & Vivi** · *Implicit Action Bench*
  - Probes whether models can act on tacit company knowledge that is never written down.
  - https://github.com/vgardrinier/vals-hack
