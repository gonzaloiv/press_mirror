Activates the virtual environment from the project root: .venv\Scripts\activate

Install Playwright and Chromium once: python -m pip install playwright; python -m playwright install chromium

Terminal 1 — launches the web app from the project root: python -m web_app.server

Terminal 2 — runs ingest, embed, cluster, and render in sequence: python pipeline.py

Renders missing images for all dated cluster snapshots and refreshes the latest day's images: python -m pipeline.render --clean

Each day is stored in its own folder under history/ as history/YYYY-MM-DD/headlines.json, history/YYYY-MM-DD/clusters.json, and rendered images under history/YYYY-MM-DD/maps/.

The web app opens on the newest cluster snapshot. Use the Newer day and Older day links to browse available snapshots; each day's grid and map pages use that date's archived data and images.

The grid shows the coverage-filtered clusters — those meeting the source, country, and representative-similarity minimums defined in `shared/cluster_selection.py`. From those it takes the five most similar plus any remaining cluster at or above the similarity floor, ordered most similar first. The same criteria decide which map images are rendered.

Cluster labels are extractive, not generated: each cluster reports up to seven terms that recur across its headlines, ranked by how many headlines they touch. The multilingual embedding model groups equivalent forms from different languages (for example "drone" / "Drohne" / "dron") into one concept, so translations compete as a single shared term. The list is stored as `terms`. A local LLM (Qwen2.5-1.5B-Instruct) rewrites those terms plus the cluster's headlines into one short neutral English headline for `label`, translating non-English clusters when needed; if the model is unavailable or fails, `label` falls back to placing the terms in the word order of the headline nearest the cluster centroid (for example "Moscow drone attack") or, failing that, joining them with ` · `. `label_source` records whether the label came from the LLM or the terms. Pages show `label` as the title and `terms` as the subtitle.

Label quality guards: known leader names are normalized to their standard English spelling in both the label and the displayed `terms` (for example Selenskyi -> Zelenskyy), labels are never cut to fit: the model is asked for nine words, a complete label of up to fourteen is accepted, a longer one is sent back to be shortened, and fallback headlines over fourteen words are skipped. A generated label is rejected and retried when it is still too long, ends mid-phrase, reads as non-English or subjective, or is not supported by the cluster's terms and headlines. The pipeline labels display candidates in similarity order until five carry a clean label, looking deeper than the usual pool when needed; a candidate without a usable label is dropped only once the daily five is already named, and otherwise the best term-assembled names fill the remaining daily slots. The detail page shows each cluster's `label_source` and review reason.

When available, each article's cleaned RSS summary is also passed to the label model as background context (a few, capped in length), which helps it pin down the specific event; clustering itself still uses titles only. Summaries are captured by ingest.py, so a snapshot taken before that change simply has none and labels fall back to titles alone.

Shared country-code helpers are in shared/, the curated feed list lives in config/sources.json (a feed that needs sanitized re-parsing sets "lenient": true), and the generated embedding artifact is stored at data/embeddings.npz.