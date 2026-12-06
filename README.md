I study frozen language models: reading rules and cross-model structures out of their geometry, and adding fixed-size working memory without changing base weights.

Findings, write-ups, and every repo: **[casella.dev](https://casella.dev)**

## Current focus

### [Neural MRI](https://github.com/scasella/neural-mri): distilling rules and cross-model structure out of frozen language models

Most interpretability work stops at showing that a concept lives somewhere inside a neural network. I wanted to push further: once you uncover clean geometry in a frozen model’s middle layers, how far can you compress it? Can you compile what the model knows into a handful of weights you can read by eye—or discard the neural network entirely?

Running the whole project on a single 24 GiB MacBook Pro across frozen Qwen3-4B, Granite-3.1-2B, and DeepMind’s CellGemma-E4B, I found that the answer splits cleanly by domain. On structured code and coding-agent traces, the geometry distills all the way down to pure-Python standard-library scanners running thousands of times faster than the model itself. On open-ended prose and cross-domain failure analysis, stopping one layer higher in a shared coordinate space yields 8-to-10-weight rules that transfer zero-shot between model families—and the exact same geometric toolkit maps human gene pathways straight out of CellGemma.

- **1,593× faster than the model.** From layer 20 of Qwen3-4B, I distilled a 9-weight pure-Python bug scanner (standard library only, no PyTorch or NumPy) that scores a function in 157.8 µs. Across 7 unseen open-source repos it reaches 0.658 AUROC, ahead of both a complexity baseline (0.554) and single-pass Qwen3-4B (0.578). On multi-turn coding-agent traces, the same pipeline produced a 5-weight failure guard running 2,567× faster than the model (0.662 AUROC).
- **10 weights, zero-shot across models.** On open-ended prose—predicting which r/ChangeMyView reply actually changed someone’s mind—syntax rules hit a ceiling, so I moved one layer up into a shared coordinate space aligned across Qwen3-4B and Granite-3.1-2B. A 10-weight linear rule matches its 4,608-dimension teacher at 60.05% on 418 held-out pairs (a 461× compression) and transfers zero-shot from Qwen to Granite at 59.57% (and Granite to Qwen at 57.89%).
- **76.56% cross-domain failure matching.** Without any labels, an atlas aligned across both models matches 128 unseen software and power-grid failures to the same underlying mechanism across six unrelated fields at 76.56% top-1 (89.84% top-3), versus 14.84% for TF-IDF. An 8-weight bilinear remedy rule reaches 80.47% on unseen cases (transferring zero-shot from Qwen to Granite at 80.47%), while the same context-bilinear framework stabilizes 93.3% of episodes across 240 closed-loop nonlinear simulations.
- **5.03× dark-gene enrichment in CellGemma.** Applying the same geometry toolkit to DeepMind’s 42-layer CellGemma-E4B (19,881 human genes) cut biological pathway fragmentation 4.73× over 1D sparse autoencoders and enriched uncharacterized `C*orf*` genes 5.03× across 16 pathways. Checked prospectively against DepMap, Human Protein Atlas, and STRING, 9 of 20 frozen dark-proteome leads were individually corroborated—and I packaged a ready-to-order GRCh38 CRISPRi kit for wet-lab testing.

<img src="assets/neural-mri-depth-substrates.svg" alt="Two panels. Left: across layers 0 to 35 of Qwen3-4B, an epistemic-validity signal rises sharply to a peak of 0.6894 at layer 20, while surface anatomy and world-location signals stay near zero. Right: held-out scores across five studies comparing conventional baselines, distilled pure-Python rules or shared-coordinate structures, and the black-box teacher." width="100%">

<sub>From the paper: abstract validity peaks mid-network at layer 20 of 36 in Qwen3-4B (left), and held-out scores across five studies show where distilled stdlib rules and shared-coordinate structures match or beat their black-box teachers (right).</sub>

For full methodology, conditional-null controls, and boundary tests, read the [ML & geometry preprint](https://github.com/scasella/neural-mri/blob/main/paper/venue_ml_geometry/ml_geometry_main.pdf) ([Zenodo](https://doi.org/10.5281/zenodo.24849287)), the [CellGemma preprint](https://github.com/scasella/neural-mri/blob/main/paper/venue_compbio_cellgemma/cellgemma_mri_main.pdf) ([Zenodo](https://doi.org/10.5281/zenodo.24849374)), or the full [monograph](https://github.com/scasella/neural-mri/blob/main/paper/main.pdf).

[live observatory](https://scasella.github.io/neural-mri/) · [ML & geometry paper (PDF)](https://github.com/scasella/neural-mri/blob/main/paper/venue_ml_geometry/ml_geometry_main.pdf) · [CellGemma paper (PDF)](https://github.com/scasella/neural-mri/blob/main/paper/venue_compbio_cellgemma/cellgemma_mri_main.pdf) · [monograph (PDF)](https://github.com/scasella/neural-mri/blob/main/paper/main.pdf)

<sub>Qwen3-4B · Granite-3.1-2B · CellGemma-E4B (all frozen) · built on one 24 GiB MacBook Pro · MIT</sub>

### [RegisterLoRA](https://github.com/scasella/register-lora): 16 KiB of working memory for frozen language models

Long-running agents are great at reading and terrible at keeping score. As soon as a session stretches past the context window and the KV cache gets evicted or compacted into summaries, exact state—which files are dirty, which variable changed fifty turns ago, which issues are still open—quietly drifts away. I wanted to give a frozen language model a real scratchpad without touching a single base weight.

RegisterLoRA bolts a tiny sidecar (0.29M–0.91M trainable parameters) onto frozen Transformers and hybrid models, pairing a discrete-gated associative memory bank with a 40-byte scalar register bank. After every chunk, the model throws away its own KV cache and carries forward just 16.04 KiB (or 32.04 KiB for key-value overwrite) of persistent working memory. Because its readback starts strictly at zero, step-0 outputs match the unmodified model exactly—and once trained on short 1.2K–2K streams, the same tiny state extrapolates zero-shot to 128K tokens and loads across Apple MLX and PyTorch in under two milliseconds.

- **72% vs 51% exact state, 9,474× smaller.** On Qwen2.5-7B-Instruct tracking edited files across 24–36 turns with the KV cache evicted every turn, RegisterLoRA hits 72.0% exact match (99.0% dirty-file accuracy) across three seeds—beating a parameter-matched LoRA that keeps its full 148.4 MiB cache (51.0%), RMT-LoRA (8.3%), and rolling `/compact` summaries (12.5%) while carrying just 16.04 KiB of state.
- **Trained at 2K, extrapolates zero-shot to 128K.** Trained only on 1.2K–2K token streams, a 32.04 KiB adapter extrapolates zero-shot to 128K tokens on official BABILong qa1: 82%, 90%, 82%, 68%, and 56% (28/50) at 128K, versus 8% for a 4K sliding window. It runs at a flat 2,695 tok/s and 14.63 GiB VRAM on a single 24 GB L4, where a full 7.00 GiB KV cache runs out of memory.
- **3 backbones (0.8B to 7.6B), zero forgetting.** The same unit-norm adapter transfers cleanly across hybrid and pure-attention models—outperforming full-cache LoRA on Qwen3.5-0.8B (62.0% vs. 52.7%), Granite-3.1-2B (73.0% vs. 61.0%, with 100% dirty-file accuracy), and Qwen2.5-7B-Instruct (72.0% vs. 51.0%). Calibrated checkpoints preserve general fluency too, improving live WikiText-2 loss (ΔNLL −0.158 on Granite, −0.067 on Qwen 7B).
- **Sub-2 ms MLX / PyTorch handoff.** Because the entire working memory is a single 16.4 KiB `.safetensors` file, I can run a session locally on Apple Silicon (MLX), save its state in ~0.5 ms, and load it into PyTorch in 1.1–1.8 ms: 25 of 25 prompts produced identical output strings across all four MLX and PyTorch handoff paths on both Qwen3.5-0.8B and Granite-3.1-2B.

<img src="assets/register-lora-horizon.svg" alt="Four panels. Top: zero-shot accuracy from 2K to 128K tokens for RegisterLoRA and five baselines on BABILong qa1, variable tracking, and issue-state tracking. Bottom: carried working-memory footprint on a log scale, where RegisterLoRA stays flat at 16.04 or 32.04 KiB while a full KV cache grows to 7.00 GiB." width="100%">

<sub>From the paper: zero-shot accuracy from 2K to 128K tokens across three long-horizon tasks after training on 1.2K–2K streams (top), while carried state stays flat at 16–32 KiB as a full KV cache grows to 7.00 GiB (bottom).</sub>

For architecture details, training recipes, ablations, and failure modes, read the [preprint](https://github.com/scasella/register-lora/blob/main/paper/RegisterLoRA_Casella_arXiv.pdf) ([Zenodo](https://doi.org/10.5281/zenodo.24848746)), try the [plain-language guide](https://github.com/scasella/register-lora/blob/main/paper/ELI5_REGISTER_LORA.md), or step through a live 128K run in the [interactive explorer](https://scasella.github.io/register-lora/).

[128K explorer](https://scasella.github.io/register-lora/) · [paper (PDF)](https://github.com/scasella/register-lora/blob/main/paper/RegisterLoRA_Casella_arXiv.pdf) · [Zenodo record](https://doi.org/10.5281/zenodo.24848746) · [plain-language guide](https://github.com/scasella/register-lora/blob/main/paper/ELI5_REGISTER_LORA.md) · [quick start](https://github.com/scasella/register-lora#quickstarts)

<sub>Qwen3.5-0.8B · Granite-3.1-2B · Qwen2.5-7B-Instruct (all frozen) · Apple MLX & PyTorch · Apache-2.0</sub>

## Tools

- **[Flightdeck](https://github.com/scasella/claude-flightdeck)** — A Claude Code mod that puts a live agent dashboard in your terminal: context and cost, an advisor timeline, every permission check, and your subagents as cards or swimlanes. It only watches and makes no network requests.
- **[Dynamic Workflows on Codex](https://github.com/scasella/claude-dynamic-workflows-codex)** — A Claude Code skill: describe a task, and Claude writes a multi-agent workflow script, runs it on Codex agents instead of Claude subagents, and shows the run as a live map.
- **[nanochat-mlx](https://github.com/scasella/nanochat-mlx)** — Train a small chatbot from scratch on Apple Silicon, from tokenizer training to a chat interface.
- **[Qwen Scope Lab](https://github.com/scasella/qwen-scope-lab)** — A browser workbench for sparse-autoencoder interpretability on Qwen3.5-2B, running on the Mac through MLX.

## Earlier research

Write-ups on [casella.dev/research.html](https://casella.dev/research.html).

**Inside the model**

- [Tracing a 12-head lookup circuit across two sizes of Qwen3](https://casella.dev/blog_qwen_lookup.html)
- [Blindly searching Gemma 3 1B for steerable internal features](https://casella.dev/blog_gemma_blind_search.html)
- [Reading factual accuracy from Llama 3.1 8B’s layer-19 activations](https://casella.dev/blog_fact_probe.html)
- [Llama’s hidden states know more about factual accuracy than its words admit](https://casella.dev/blog_interp.html)

**Agents on checkable problems**

- [Reusing OpenSSL machine-code proofs across dynamic-linking stubs](https://casella.dev/blog_reusable_binary_assurance.html)
- [Certifying 32-bit GPU indexing across 25 PyTorch kernels in Lean 4](https://casella.dev/blog_certified_narrowing.html)
- [Cutting a compiled PyTorch workload’s runtime by 26% with Lean 4](https://casella.dev/blog_pytorch_narrowing.html)
- [Finding 25 bugs in free-threaded CPython with agents and formal specs](https://casella.dev/blog_cpython_ft.html)
- [Letting an agent optimize Dafny code under frozen specs](https://casella.dev/blog_proof_optimizer.html)

**How training changes behavior**

- [Breaking an LLM’s favorite-number habit in 50 RL steps](https://casella.dev/blog_diversity.html)
- [Training a base model to debate as a panel of experts with RL](https://casella.dev/blog_multipersona.html)
- [Doubling competition-math accuracy by training on the goldilocks slice](https://casella.dev/blog_multipersona_rl.html)

## More software

**Machine-checked software.** A model proposes; a proof assistant or the toolchain decides what ships.

- **[Pith](https://github.com/scasella/Pith)** — A formally verified application core that a coding agent builds an application around, with a judge that says exactly which properties of the result are proved, model-checked, tested, or awaiting human review. Research prototype.
- **[HN, formally](https://github.com/scasella/hn-formal)** · [live site](https://scasella.github.io/hn-formal/) — The Hacker News front page and its 30 threads, rendered by a Lean 4 program proven to render every API input correctly, and redesigned every night by an LLM loop that releases without human review whenever a candidate passes.
- **[Faithful](https://github.com/scasella/faithful)** · [try it in your browser](https://scasella.github.io/faithful/) — Make one TypeScript function faster and see exactly how much of “it still does the same thing” was checked.
- **[Undefined](https://github.com/scasella/undefined)** · [try it in your browser](https://scasella.github.io/undefined/#/zen) — A live program that grows the functions you call but haven’t written, with a strict TypeScript compiler and tests deciding what is accepted.

**ML on Apple Silicon:** [gemma4-m4-pro](https://github.com/scasella/gemma4-m4-pro) · [train-gemma4-sudoku-on-your-macbook](https://github.com/scasella/train-gemma4-sudoku-on-your-macbook) · [ttt-discover-autoresearch-mlx](https://github.com/scasella/ttt-discover-autoresearch-mlx)

**Research code:** [bsf-steering](https://github.com/scasella/bsf-steering) · [society-of-thought-bench](https://github.com/scasella/society-of-thought-bench) · [hypothesis_forge](https://github.com/scasella/hypothesis_forge) · [adaptive_rag_rlm](https://github.com/scasella/adaptive_rag_rlm) · [autoresearch-evo](https://github.com/scasella/autoresearch-evo) · [Proofgrade](https://github.com/scasella/Proofgrade)

**macOS menu bar apps** (TabPilot, SunShift, SafariMarkdown, GhostLabel, PasteForge, TextDrop, and ClipDrop install with `brew install scasella/tap/<app>`, via [homebrew-tap](https://github.com/scasella/homebrew-tap)):
[TabPilot](https://github.com/scasella/TabPilot) · [SunShift](https://github.com/scasella/SunShift) · [SafariMarkdown](https://github.com/scasella/SafariMarkdown) · [GhostLabel](https://github.com/scasella/GhostLabel) · [PasteForge](https://github.com/scasella/PasteForge) · [TextDrop](https://github.com/scasella/TextDrop) · [ClipDrop](https://github.com/scasella/ClipDrop) · [DiskPulse](https://github.com/scasella/DiskPulse) · [PortSentry](https://github.com/scasella/PortSentry) · [ProcessBeacon](https://github.com/scasella/ProcessBeacon) · [BrewPilot](https://github.com/scasella/BrewPilot)

## Models

- [Random-choice adapter](https://huggingface.co/scasella91/qwen3-30b-a3b-answer-diversity-lora) — Qwen3-30B-A3B LoRA trained for 50 RL steps on picking a random integer from 1 to 100; reduces favorite-picking bias across nine untrained fixed-list tasks.
- [Panel-reasoning adapter](https://huggingface.co/scasella91/qwen3-30b-a3b-multipersona-debate-lora) — Qwen3-30B-A3B-Base LoRA trained with pure RL on GSM8K and MATH to debate as a panel of experts (~6–7× fewer tokens on jointly solved problems).

---

Personal projects. Not affiliated with or endorsed by my employer. Contact: [LinkedIn](https://www.linkedin.com/in/stevecasella/).
