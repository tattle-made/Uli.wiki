Notes on Python and Elixir (Phoenix) integration, scripts, and how to setup vector search end-to-end.

## How Python is set up and how it communicates with Elixir Phoenix
- **Python location**: Python code lives in `lib/python/` with modules like `text_vec.py`, `video_vec.py`, and `clustering.py`. A project-local virtualenv is created by the build using `uv` - [see more here](https://github.com/tattle-made/Uli/tree/main/uli-community#setup-python-and-install-relevant-dependencies).
- **Interop library**: We are using the `Export` library (which wraps `ErlPort`) to start a Python interpreter and call Python functions from Elixir.
- **Model Download**: A GenServer `UliCommunity.MediaProcessing.TextVecRepVyakyarth` downloads the ML model and loads it into RAM
- **Config**: The Python executable and path are read from `config/*` via `Application.compile_env(:uli_community, [:python, :python_path])`. The Dockerfile installs Python 3.10 and ships the virtualenv + HF cache dirs so this works inside containers.

### Step-by-step commands to set up vector search
1. Exec into the running container (or pod) and open IEx remote shell:
   - Docker Compose: `docker compose exec app bin/uli_community remote`
   - Generic: `bin/uli_community remote`

2. Seed crowdsourced slur data (if not already seeded):
   - Run in IEx: `Scripts.SeedCrowdsourcedSlurData210525.run()`
   - What it does: reads `priv/crowdsourced-21-14-2025/slur_metadata.json`, decodes JSON, and inserts records into the `crowdsourced_slurs` domain tables via `UliCommunity.UserContribution`.

3. Enqueue embedding jobs for unique, unprocessed slurs:
   - Run in IEx: `Scripts.ExtractCrowdsourcedSlurEmbedding.enqueue_unprocessed_texts_batch()`
   - What it does: queries `crowdsourced_slurs` left-joined with `text_vec_store_vyakyarth` to find items without embeddings (deduped by lowercased trimmed label). It enqueues batches (size 128) to Oban `:text_index`.

4. Background embedding extraction (automatic once jobs are enqueued):
   - Worker: `UliCommunity.Workers.TextEmbeddingWorker`
   - What it does: for each batch, calls `UliCommunity.MediaProcessing.TextVecRepVyakyarth.get_embeddings/1`.
     - The GenServer bridges to Python via `Export.Python` and calls `text_vec.get_embeddings(items)`.
     - It upserts embeddings into `text_vec_store_vyakyarth` with the `crowdsourced_slur_id`.

5. Cluster the stored embeddings:
   - Run in IEx: `Scripts.ClusterTextVecStore.run()`
   - What it does: fetches all rows from `text_vec_store_vyakyarth`, converts the `Pgvector` to lists, and calls Python `clustering.get_clusters(...)`. The returned cluster assignments are written back to the same table's `cluster` field.

6. Done: after embeddings are stored and clusters are assigned, vector search in the UI will start working.

### Available scripts and what they do
- `Scripts.SeedCrowdsourcedSlurData210525.run()`
  - Inserts seed data from `priv/crowdsourced-21-14-2025/slur_metadata.json` into domain tables.
  - Run: `Scripts.SeedCrowdsourcedSlurData210525.run()`

- `Scripts.ExtractCrowdsourcedSlurEmbedding.enqueue_unprocessed_texts_batch()`
  - Enqueues Oban jobs to compute embeddings for slurs missing entries in `text_vec_store_vyakyarth` (deduplicated by normalized label).
  - Run: `Scripts.ExtractCrowdsourcedSlurEmbedding.enqueue_unprocessed_texts_batch()`

- `Scripts.ClusterTextVecStore.run()`
  - Performs clustering over all stored embeddings by delegating to Python `clustering.get_clusters`, then persists cluster IDs back to `text_vec_store_vyakyarth`.
  - Run: `Scripts.ClusterTextVecStore.run()`

- `Scripts.SeedPluginSlurMetadata280125.run()`
  - Seeds a large curated list of plugin slur metadata entries via `UliCommunity.PublicDataset.create_plugin_slur_metadata/1`.
  - Run: `Scripts.SeedPluginSlurMetadata280125.run()`

Notes:
- Ensure the application has started the `TextVecRepVyakyarth` GenServer (it’s in the supervision tree). If you are using `bin/uli_community remote` inside the running release, it is already running.
- Python model initialization happens once via `text_vec.initialize()`; subsequent calls reuse the same Python process in the GenServer. Clustering runs its own short-lived Python session.