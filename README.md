<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&color=8b5cf6&center=true&vCenter=true&width=700&pause=1200&lines=Filipino+NLP+datasets+and+models;On-device+inference+after+setup;Spec-driven+releases+with+TAM;HoardCore+agent+research+memory;Single-file+apps+with+CubbiFile" alt="Typing animation: Filipino NLP datasets and models, on-device inference after setup, spec-driven releases with TAM, HoardCore agent research memory, single-file apps with CubbiFile" />
</p>

<h1 align="center">Jessie James T. Jarder</h1>
<p align="center">ML Builder &middot; Filipino NLP &middot; on-device AI &middot; CubbiFile &middot; TAM &middot; HoardCore</p>

## About Me

I build Filipino sentiment datasets and models that run on a phone after the model file is placed. I curated HiliSenti and TagaSenti, fine-tuned XLM-RoBERTa-large, quantized it to INT8 ONNX, and shipped it in Flutter.

I also build agent tooling and the process around shipping: **The Artifact Method (TAM)**, a spec-to-release pipeline with frozen contracts, gates, and device-tested evidence; **HoardCore**, a local SQLite research memory for agents with hybrid retrieval and machine-audited citations; and **CubbiFile**, an Android runner for offline single-file HTML/Python apps (successor to Monofile).

BSIT, Central Philippines State University, Hinigaran &middot; Best in Programmer (1 of 3 among 140 BSIT graduates) &middot; Best in On-the-Job Training (sole recipient), Negros Occidental, Philippines.

**56,781 training sentences** &middot; **0.8915 test macro-F1** &middot; **537 MB INT8 ONNX, sideloaded** &middot; **DOI 10.57967/hf/8737 &middot; 10.57967/hf/9620**

[Email](mailto:jj.jarder.dev@gmail.com) &middot; [GitHub](https://github.com/jjjardev) &middot; [Hugging Face](https://huggingface.co/jjjardev)

## Projects

### FiliSenti: Filipino NLP suite

One sentiment model for Tagalog and Hiligaynon, trained on the two datasets below. Inference runs on the phone after the model file is placed on it.

- 0.8915 test macro-F1 on the combined test set (Hiligaynon 0.917, Tagalog 0.881), from XLM-RoBERTa-large at 355M parameters.
- 56,781 training sentences: 35,686 Tagalog plus 21,095 Hiligaynon train/val.
- Tokenizer ported to pure-Dart Unigram SentencePiece (Viterbi), because the Dart package did not fit XLM-RoBERTa's format.

**Decision:** sideloaded a single-file 537 MB INT8 ONNX instead of bundling it in the 80 MB APK, because at this size it exceeds the 150 MB Play limit and ONNX Runtime runs it with no server.

[Hugging Face model](https://huggingface.co/jjjardev/filisenti) &middot; [GitHub repository](https://github.com/jjjardev/filisenti)
Code Apache-2.0, weights CC BY-NC-SA 4.0.

### HiliSenti v1: dataset, suite input 01

The first large-scale multi-domain sentiment dataset for Hiligaynon, a language spoken by over 10 million people. 23,337 sentences with natural Tagalog and English code-switching, hybrid human–AI annotation. The 93.5% baseline is first reported. There was nothing to beat yet.

- 93.5% test accuracy, 0.9336 test macro-F1 on the held-out test set.

[Dataset](https://huggingface.co/datasets/jjjardev/hilisenti-v1) &middot; [DOI 10.57967/hf/8737](https://doi.org/10.57967/hf/8737) &middot; [Model DOI 10.57967/hf/9302](https://doi.org/10.57967/hf/9302)

### TagaSenti: dataset and model, suite input 02

The same recipe on Tagalog and Taglish: 35,686 rows at v6, including roughly 10k targeted adversarial rows over four generations for sarcasm, negation, and idiom. Zero-shot on Hiligaynon: 0.586.

- 0.848 test macro-F1 (v6, shipped).

**Decision:** shipped the dataset-aligned v6 over the higher v4 (0.866), because the v4 weights were pruned during training and never published. Reproducible beat 1.8 points.

[Dataset](https://huggingface.co/datasets/jjjardev/tagasenti) &middot; [DOI 10.57967/hf/9620](https://doi.org/10.57967/hf/9620) &middot; [Model](https://huggingface.co/jjjardev/tagasenti_model)

> **Benchmark: 13 models, 6 scoring sets.** Three-class means: FiliSenti 0.7572, HiliSenti model 0.7024, TagaSenti model 0.6873; best outsider 0.6206. Caveat, stated in the repo: the TagaSenti and Hiligaynon sets are in my training data and the FiliSenti–TagaSenti overlap was not row-checked; without TagaSenti the mean is 0.7221 vs 0.7138. Binary neutral-free scores are a different metric and are not ranked against these. [Read the run (CSV and notebook)](https://github.com/jjjardev/filisenti-benchmark)
>
> Downstream: [Review Pulso](https://github.com/jjjardev/pulso_n8n) runs the TagaSenti INT8 model in a self-hosted n8n pipeline: Filipino review CSV in, one-page A4 PDF out, no API keys.

### CubbiFile: single-file apps on Android

An Android app that runs single-file apps written by any AI (.html, .py, or one hybrid file), completely offline, each with its own private SQLite database. Share or paste a file in, approve what it asks for, and it runs. No account, no telemetry, no servers. The successor to Monofile (archived), built under [the method below](#the-artifact-method-tam).

- HTML runs in its own WebView sandbox. Python runs in Pyodide 314.0.8, standard library only, no sockets; hybrid files run both.
- A file reaches its private database only through a token-checked bridge, parameterized SQL only. Network hosts are declared in its manifest and approved by you before it runs.
- Upgrades snapshot the database, dry-run migrations on a copy, check integrity plus a schema diff, then apply, with one-tap rollback and version history.
- Exported Monofile app files import with manifest, schema, hosts and embedded saved data; old Monofile libraries, keys and backups do not migrate.

**Decision:** I kept downloaded native/dex code out. The runtime is bundled and hash-verified, so a shared file stays a file until you approve it. I kept the same logo/icon/splash as Monofile across the identity change and used a new app id so CubbiFile installs beside the archived app. Example apps live in a separate [depository](https://github.com/jjjardev/cubbifile-apps). Nothing is bundled in the APK.

<p align="center">
  <img src="https://raw.githubusercontent.com/jjjardev/github_page_portfolio/main/cubbifile-library.webp" alt="CubbiFile library screen with installed single-file apps, captured on a real device" width="320" />
</p>

Public GitHub release v1.0.0 (signed universal + arm64 APK and AAB), verified on a TECNO KL6 (Android 14), with 12 apps transferred from Monofile with saved data. The Monofile repository is archived with a notice. Not on Play yet: name clearance, closed testing, and one-time Pro billing are still pending.

[GitHub repository](https://github.com/jjjardev/CubbiFile) &middot; [Download APK](https://github.com/jjjardev/CubbiFile/releases)
Android API 26+ &middot; Flutter and Pyodide &middot; Apache-2.0

<p align="center"><img src="https://raw.githubusercontent.com/jjjardev/the-artifact-method/main/assets/logo-reversed.svg" alt="The Artifact Method logo" width="160"></p>

### The Artifact Method (TAM)

You answer forced-choice questions and freeze a spec. An agent builds between gates; you decide at each gate. The human owns intent, the contract, what happens next, and every checkpoint. The agent does the implementation, audits, and device testing.

- Stage 0/1 is built in: forced-choice rounds with a visible completeness meter, ending in a frozen spec/spec.md, decisions.md, and open-questions.md. No build starts from a draft. (This absorbed the earlier artifact-spec skill, archived 2026-12-06.)
- Gates check receipts, not opinions: analyzer and tests, correctness then design audits, a pre-push sweep, and real-device runs. The first artifact never ships.
- Run only the tier you need. Tier 1 is the frozen spec in one sitting; Tier 4 is shipped, device-verified evidence.
- Proof, scoped honestly: Monofile was taken from frozen spec to signed v1.0.0 under TAM, then rebranded and shipped as CubbiFile 1.0.0 (public GitHub release, signed APK/AAB, Monofile archived). Same author. Separate-project case study, with no independent metered study yet.

**Decision:** I moved the decisions before the code and the verification to checkpoints with receipts, because silent assumptions are the expensive failures: twenty questions at hour zero beat a confident wrong guess executed at hour six.

[GitHub repository](https://github.com/jjjardev/the-artifact-method) &middot; [CubbiFile case study](https://github.com/jjjardev/the-artifact-method/blob/main/docs/case-study-cubbifile.md) &middot; [Monofile case study](https://github.com/jjjardev/the-artifact-method/blob/main/docs/case-study-monofile.md) &middot; [skills.sh listing](https://www.skills.sh/jjjardev/the-artifact-method)
Android driver-tested &middot; web driver-level &middot; iOS untested &middot; MIT skill

### HoardCore: research memory for agents

HoardCore is not an agent harness. It hosts no LLM and manages no context. Your agent reads skill.md and calls the CLI: pages and local files go into a SQLite vault, and retrieval fuses FTS5 with dense ONNX vectors by RRF (k=60).

- One research command is one DISCOVER, INGEST, RECALL, EMIT pass. skill.md loops it: 3, 6, or 10 passes.
- Only [V#N] citations are machine-audited: verbatim in the cited source. [E] and [H] are labels, not verification.
- Four plugin groups (parsers, fetchers, providers, chunkers) plus an event bus. If the dense model is unavailable, retrieval falls back to sparse hashing; an FTS fast path can skip the vector scan when keywords fill the results.

**Decision:** embeddings run through fastembed on ONNX Runtime (default model BAAI/bge-small-en-v1.5), not PyTorch, so retrieval runs on CPU with no GPU.

[GitHub repository](https://github.com/jjjardev/HoardCore) &middot; [skill.md: the agent manual](https://github.com/jjjardev/HoardCore/blob/main/skill.md)
Append-only versioned SQLite vault &middot; Python 3.11+ &middot; MIT &middot; v0.18.1

### TalaKo: offline credit book for sari-sari stores

An offline Android app for sari-sari stores, replacing the paper credit notebook. Mine was inconsistent enough to lose track. The packaged APK asks for no INTERNET permission.

- Credit Book: partial payments (overpayment rejected), overdue flags at 7+ and 14+ days, Undo after save and payment.
- Shelf is macro only: no counting, ever. Tap cycles Well Stocked, Running Low, Out of Stock; the shopping list builds itself from Low and Out.

**Decision:** money is integer centavos in on-device SQLite (schema v8), so totals are exact. Backups are plain files you control: JSON with checksum, or the raw database.

v2.17.1 &middot; 84 tests &middot; schema v8

[Download APK](https://github.com/jjjardev/talako/releases/tag/v2.17.1) &middot; [GitHub repository](https://github.com/jjjardev/talako)

### CPSU Linux Server (2025)

In 2025 I deployed a production Ubuntu Server for Central Philippines State University, Hinigaran Campus (Apache, PHP, MySQL, internal DNS). I chose LXQt for low resource use and a GUI non-technical staff already knew. Five or more teaching staff update web content by remote FTP; I coordinated deployment of the third-party Transcript of Records system into the admin dashboard.

*Production deployment. No public repository.*

## Skills

- **Filipino NLP:** datasets and benchmark above. INT8 ONNX shipped in the FiliSenti app; models trained on free Colab (Tesla T4).
- **On-device Android:** Flutter apps with on-device ONNX inference and a pure-Dart tokenizer. CubbiFile adds Pyodide workers, per-app WebView sandboxes, and snapshot rollback.
- **Spec and agents:** HoardCore with FTS5 and dense ONNX (RRF k=60) and [V#N] audit. TAM: frozen spec to signed CubbiFile v1.0.0 (after Monofile), author-run case study.
- **Production Linux:** the CPSU server above: Ubuntu, LAMP, internal DNS, LXQt, with five or more staff on remote FTP.

## Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jjjardev/jjjardev/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jjjardev/jjjardev/output/github-snake.svg" />
    <img alt="Animated snake eating the GitHub contribution grid for jjjardev" src="https://raw.githubusercontent.com/jjjardev/jjjardev/output/github-snake.svg" />
  </picture>
</p>

<details>
<summary>Journey (condensed)</summary>

- **2025:** Deployed a production Linux server for CPSU Hinigaran. Five or more teaching staff update content by remote FTP without visiting the server room.
- **May 2026:** HiliSenti v1 released with DOI 10.57967/hf/8737 (40+ downloads and 14,600+ Reddit views in 48 hours). Graduated BSIT at CPSU Hinigaran the same month.
- **July 2026:** Ran the HiliSenti pipeline on Tagalog in six days on free Colab, with roughly 10k adversarial rows. The higher v4 checkpoint was pruned unpublished, so v6 shipped.
- **August 2026:** FiliSenti shipped in Flutter. The blocker was porting SentencePiece to pure-Dart Viterbi; the model is sideloaded, not bundled.
- **September 2026:** HoardCore opened up: a local SQLite vault agents cite from, with [V#N] claims a CLI audit checks against the cited source.
- **December 2026:** Monofile reached v1.5.0 signed sideloads under TAM, verified on a TECNO KL6 (Android 14). It was then rebranded as CubbiFile 1.0.0 in a new repository (same logo, new app id `com.jjjardev.cubbifile`), released publicly on GitHub with signed APK/AAB, and verified on device with 12 transferred apps; the Monofile repository is archived with a notice.
- **Next:** the HiliSenti paper is in preparation. CubbiFile's Play launch gates are next: name clearance, closed testing, and Pro billing.

</details>

## Connect

[Email](mailto:jj.jarder.dev@gmail.com) &middot; [GitHub](https://github.com/jjjardev): code and releases &middot; [Hugging Face](https://huggingface.co/jjjardev): models and datasets &middot; [LinkedIn](https://linkedin.com/in/jessie-james-jarder-2661b83b7)

<p align="center"><code>$ echo "built by hand"</code></p>
