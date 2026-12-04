I study frozen language models: reading rules and cross-model structures out of their geometry, and adding fixed-size working memory without changing base weights.

Findings, write-ups and every repo: **[casella.dev](https://casella.dev)**

## Current focus

Two projects on frozen language models. Each finding below comes with the baseline it was measured against and the place it stops working.

### [Neural MRI](https://github.com/scasella/neural-mri): reading rules and transferable structures out of frozen language models

Thirteen checksum-locked campaigns on frozen Qwen3-4B, Granite-3.1-2B and CellGemma-E4B ask one thing of the geometry in a model’s middle layers: when can it be compiled into a few weights you can read, and when does that fail? The answer depends on the material. Code and agent traces compile all the way down to standard-library rules. Open prose needs a small structure in coordinates the two models share. Each result ships with the null that could have killed it.

- **1,593× faster than its teacher.** A 9-weight Python scanner that uses only the standard library, distilled from Qwen3-4B’s layer 20, scores a function in 157.8 µs. On 7 unseen repos it reaches 0.6584 AUROC at separating buggy functions from clean ones, against 0.5775 for the model it came from and 0.5536 for a complexity baseline. The teacher is weak here: one pass over isolated functions.
- **One 10-weight structure, two models.** Predicting which of two r/ChangeMyView replies changed the poster’s mind, a 10-weight structure in coordinates shared by Qwen3-4B and Granite-3.1-2B matches its 4,608-dimension teacher on 418 held-out pairs (60.05%) and transfers zero-shot from Qwen to Granite at 59.57%, against 45.45% for a control without the shared coordinates. The teacher’s own ceiling is that 60.05%.
- **Failures matched across fields, 76.56% top-1.** With no labels, an atlas built from both models matches 128 unseen software and power-grid failure cases to the same mechanism in six non-computing fields at 76.56% top-1, against 14.84% for TF-IDF. An 8-weight structure for picking the remedy then cut a shared bias toward authoritative-sounding placebos from 95.31% to 56.25%, with the unseen cases going from 85.16% to 80.47%. The 512 cases are individually authored descriptions; on real postmortems, static remedy rules failed (44.44%).
- **0 of 128 survived our own null.** The toolkit ships five conditional-null gates. One took the 120 of 128 gene-atlas blocks in CellGemma that looked like tori under a naive test down to 0. Separately, of 20 frozen dark-proteome leads checked against DepMap, HPA and STRING, 9 were corroborated, 5 were resolved as misassignments and 6 showed no support (one of the 6 was never measured). As a group, the unanimous leads did not score significantly higher on those checks than the other measured dark genes, so the support holds gene by gene. Nothing has been tested in a wet lab.

<img src="assets/neural-mri-depth-substrates.svg" alt="Two panels. Left: by layer of Qwen3-4B, an epistemic-validity signal rises to a peak of 0.6894 at layer 20, while anatomy and world-location signals stay near zero. Right: held-out scores in five studies for a conventional baseline, the distilled rule or structure, and the black-box teacher." width="100%">

<sub>Figure 1 of the monograph. Left: the signal the project reads peaks mid-network, at layer 20 of 36. Right: held-out scores for a conventional baseline, the distilled rule or structure, and the black-box teacher in each of five studies.</sub>

**Where it stops.** One author, one 24 GiB MacBook Pro. Steering failed first: single-direction edits hit 0 of 8 open-ended anatomical targets (7 of 8 with an explicit cue in the prompt), which is what turned the project toward reading the geometry instead. The closed-loop control results are simulations. Preprints, not peer reviewed, and not yet reproduced outside this project.

Three preprints, PDFs in the repo. [live observatory](https://scasella.github.io/neural-mri/) · [ML and geometry paper (PDF)](https://github.com/scasella/neural-mri/blob/main/paper/venue_ml_geometry/ml_geometry_main.pdf) · [CellGemma paper (PDF)](https://github.com/scasella/neural-mri/blob/main/paper/venue_compbio_cellgemma/cellgemma_mri_main.pdf) · [monograph (PDF)](https://github.com/scasella/neural-mri/blob/main/paper/main.pdf)

<sub>Qwen3-4B (layer 20) · Granite-3.1-2B (layer 22) · CellGemma-E4B, all frozen · 19 of 19 SHA-256 manifests over 1,082 locked paths, 178 of them tracked in the public repo · MIT</sub>

### [RegisterLoRA](https://github.com/scasella/register-lora): 16 KiB of working memory for a frozen language model

Long-running agents lose exact state every time their context is compacted. RegisterLoRA attaches a small sidecar (0.29M–0.91M trainable parameters) to a frozen model and carries a fixed 16.04 KiB or 32.04 KiB of state across chunk boundaries, while the model’s own cache is thrown away after every chunk. No base weight changes, and at step 0 the logits match the unmodified model exactly.

- **72% against 51% exact state after compaction.** On Qwen2.5-7B-Instruct, tracking which files an agent has edited across 24–36 turns with the cache evicted every turn: 72.00 ± 3.61% fully exact, against 51.00 ± 4.36% for a parameter-matched LoRA that keeps its whole cache. Three seeds, and 9,474× less carried state (16.04 KiB against 148.4 MiB).
- **Trained at 2K, run at 128K.** Trained on streams of about 1.2K–2K tokens and evaluated zero-shot on official BABILong qa1: 82%, 90%, 82%, 68%, then 56% (28/50) at 128K, where a 4K sliding window scores 8.0% (4/50). The full-cache baseline is ahead at the shortest length (96% against 82%) and out of memory at 128K on a 24 GB GPU.
- **Three backbones, 0.8B to 7.6B, one design.** The same sidecar runs on Qwen3.5-0.8B (62.00 ± 21.66%), Granite-3.1-2B (73.0%, 1 seed) and Qwen2.5-7B-Instruct, ahead of the full-cache LoRA on each (52.67 ± 10.41%, 61.0% and 51.00 ± 4.36%). The 0.8B spread is wide because one of its three seeds drifted.
- **State that moves between runtimes, 25 of 25.** A saved 16,780 B state file loads in 1.12–1.75 ms and gave identical output strings on 25 of 25 prompts across all four Apple MLX and PyTorch hand-off paths, on two backbones. Identical is not correct: 14 and 15 of those 25 matched the gold answer.

<img src="assets/register-lora-horizon.svg" alt="Four panels. Accuracy against context length for RegisterLoRA and five baselines on BABILong qa1, a variable-tracking task and issue-state tracking, each out to 128K tokens; and carried state against context length, where RegisterLoRA stays flat at 16.04 or 32.04 KiB while a full cache grows to 7.00 GiB." width="100%">

<sub>Figure 1 of the paper. Top: accuracy against context length on three tasks, trained at about 1.2K–2K tokens. Bottom: carried state against context length on a log scale.</sub>

**Where it stops.** It trails the 4K sliding window on two-actor counting (BABILong qa7: 48.0% against 52.0% at 128K, both under the 56.0% always-“one” baseline) and reaches only 20.0% on multi-hop variable tracking at 128.4K. Fixed 256-dimension keys bound how many bindings fit, and each method was trained with its own recipe. Preprint, not peer reviewed, and not yet reproduced outside this project.

Preprint on Zenodo ([10.5281/zenodo.24848746](https://doi.org/10.5281/zenodo.24848746)). [128K explorer](https://scasella.github.io/register-lora/) · [paper (PDF)](https://github.com/scasella/register-lora/blob/main/paper/RegisterLoRA_Casella_arXiv.pdf) · [plain-language guide](https://github.com/scasella/register-lora/blob/main/paper/ELI5_REGISTER_LORA.md) · [quick start](https://github.com/scasella/register-lora#quickstarts)

<sub>Qwen3.5-0.8B · Granite-3.1-2B · Qwen2.5-7B-Instruct, all frozen · Apple MLX and PyTorch (CUDA / MPS / CPU) · 128K runs on one 24 GB NVIDIA L4 · Apache-2.0</sub>

## Tools

- **[Flightdeck](https://github.com/scasella/claude-flightdeck)** — A Claude Code mod that puts a live agent dashboard in your terminal: context and cost, an advisor timeline, every permission check, and your subagents as cards or swimlanes. It only watches and makes no network requests.
- **[Dynamic Workflows on Codex](https://github.com/scasella/claude-dynamic-workflows-codex)** — A Claude Code skill: describe a task, and Claude writes a multi-agent workflow script, runs it on Codex agents instead of Claude subagents, and shows the run as a live map.
- **[nanochat-mlx](https://github.com/scasella/nanochat-mlx)** — Train a small chatbot from scratch on Apple Silicon, from tokenizer training to a chat interface.
- **[Qwen Scope Lab](https://github.com/scasella/qwen-scope-lab)** — A browser workbench for sparse-autoencoder interpretability on Qwen3.5-2B, running on the Mac through MLX.

## Earlier research

12 write-ups on [casella.dev/research.html](https://casella.dev/research.html). Each lists its model, data, code and open issues.

**Inside the model**

- [Agents traced a lookup pathway in Qwen3](https://casella.dev/blog_qwen_lookup.html)
- [A search for internal signals in Gemma, built and tested by agents](https://casella.dev/blog_gemma_blind_search.html)
- [What Llama’s internal signals reveal about factual accuracy](https://casella.dev/blog_fact_probe.html)
- [Testing internal signals for factual accuracy in legal answers and biographies](https://casella.dev/blog_interp.html)

**Agents on checkable problems**

- [Agents reused proofs of OpenSSL routines across three callers](https://casella.dev/blog_reusable_binary_assurance.html)
- [Agents turned a one-kernel Lean proof into a checker that certified 25 PyTorch kernels](https://casella.dev/blog_certified_narrowing.html)
- [A Lean proof let agents cut a compiled PyTorch workload’s runtime by 26%](https://casella.dev/blog_pytorch_narrowing.html)
- [25 bugs in free-threaded CPython, found by agents](https://casella.dev/blog_cpython_ft.html)
- [Agents optimized four naive routines without changing their specifications](https://casella.dev/blog_proof_optimizer.html)

**How training changes behavior**

- [Training on random integers changes fixed-list choices across tasks](https://casella.dev/blog_diversity.html)
- [A panel-format adapter produces shorter answers with lower accuracy](https://casella.dev/blog_multipersona.html)
- [Exploratory follow-up on training with partially solved math problems](https://casella.dev/blog_multipersona_rl.html)

## More software

**Machine-checked software.** A model proposes; a proof assistant or the toolchain decides what ships.

- **[Pith](https://github.com/scasella/Pith)** — A formally verified application core that a coding agent builds an application around, with a judge that says exactly which properties of the result are proved, model-checked, tested, or awaiting human review. Research prototype.
- **[HN, formally](https://github.com/scasella/hn-formal)** · [live site](https://scasella.github.io/hn-formal/) — The Hacker News front page and its 30 threads, rendered by a Lean 4 program proven to render every API input correctly, and redesigned every night by an LLM loop that releases without human review whenever a candidate passes.
- **[Faithful](https://github.com/scasella/faithful)** · [try it in your browser](https://scasella.github.io/faithful/) — Make one TypeScript function faster and see exactly how much of “it still does the same thing” was checked.
- **[Undefined](https://github.com/scasella/undefined)** · [try it in your browser](https://scasella.github.io/undefined/#/zen) — A live program that grows the functions you call but haven’t written, with a strict TypeScript compiler and tests deciding what is accepted.

**ML on Apple Silicon:** [gemma4-m4-pro](https://github.com/scasella/gemma4-m4-pro) · [train-gemma4-sudoku-on-your-macbook](https://github.com/scasella/train-gemma4-sudoku-on-your-macbook) · [ttt-discover-autoresearch-mlx](https://github.com/scasella/ttt-discover-autoresearch-mlx)

**Research code:** [bsf-steering](https://github.com/scasella/bsf-steering) · [society-of-thought-bench](https://github.com/scasella/society-of-thought-bench) · [hypothesis_forge](https://github.com/scasella/hypothesis_forge) · [adaptive_rag_rlm](https://github.com/scasella/adaptive_rag_rlm) · [autoresearch-evo](https://github.com/scasella/autoresearch-evo) · [Proofgrade](https://github.com/scasella/Proofgrade)

**macOS menu bar apps** (TabPilot, SunShift, SafariMarkdown, GhostLabel, PasteForge, TextDrop and ClipDrop install with `brew install scasella/tap/<app>`, via [homebrew-tap](https://github.com/scasella/homebrew-tap)):
[TabPilot](https://github.com/scasella/TabPilot) · [SunShift](https://github.com/scasella/SunShift) · [SafariMarkdown](https://github.com/scasella/SafariMarkdown) · [GhostLabel](https://github.com/scasella/GhostLabel) · [PasteForge](https://github.com/scasella/PasteForge) · [TextDrop](https://github.com/scasella/TextDrop) · [ClipDrop](https://github.com/scasella/ClipDrop) · [DiskPulse](https://github.com/scasella/DiskPulse) · [PortSentry](https://github.com/scasella/PortSentry) · [ProcessBeacon](https://github.com/scasella/ProcessBeacon) · [BrewPilot](https://github.com/scasella/BrewPilot)

## Models

- [Random-choice adapter](https://huggingface.co/scasella91/qwen3-30b-a3b-answer-diversity-lora) — a Qwen3-30B-A3B LoRA for experiments with fixed-list sampling behavior.
- [Panel-reasoning adapter](https://huggingface.co/scasella91/qwen3-30b-a3b-multipersona-debate-lora) — the Qwen3-30B-A3B LoRA from the accuracy and completion-length comparison.

---

Personal projects. Not affiliated with or endorsed by my employer. Contact: [LinkedIn](https://www.linkedin.com/in/stevecasella/).
