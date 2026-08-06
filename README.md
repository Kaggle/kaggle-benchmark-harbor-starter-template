# ileo/sample-dataset

This is a starter repository for building Agentic Benchmarks using the [Harbor Benchmark Framework](https://github.com/kaggle/harbor) to be ran on Kaggle.

## Initialising your Harbor Dataset

You can initialise the repository using the following command

```bash
uv venv .venv
source .venv/bin/activate
uv pip install harbor
echo ".venv/" > .gitignore
harbor init --dataset ileo/sample-dataset
harbor init --task ileo/example-task -o tasks
```

## Generating your Kaggle Credentials

Before running your first task locally.

Install the Kaggle CLI and mint authentication credentials using the commands below:

```bash
pip install kaggle
kaggle auth login
kaggle benchmarks auth -y --env-file .env
```

This will in turn mint a .env file with the credentials needed to connect to the model proxy server.

```toml
MODEL_PROXY_URL=
MODEL_PROXY_API_KEY=
MODEL_PROXY_EXPIRY_TIME=2026-07-20T22:18:38.291000Z
```

Once you've minted your first set of credentials, you should then verify that they work by testing it as seen below.

```bash
source .env
curl "${MODEL_PROXY_URL%/}/openapi/v1/chat/completions" \
  -H "Authorization: Bearer ${MODEL_PROXY_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"google/gemini-3.5-flash","messages":[{"role":"user","content":"Reply with exactly: ok"}]}'
```

If you'd like to test it with an Anthropic compatible endpoint, you can use the following

```bash
source .env
curl "${MODEL_PROXY_URL%/}/anthropic/v1/messages" \
  -H "x-api-key: ${MODEL_PROXY_API_KEY}" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model":"google/gemini-3.5-flash","messages":[{"role":"user","content":"Reply with exactly: ok"}],"max_tokens":100}'
```

We also support the responses API as seen below if you're using the new OpenAI models.

```bash
source .env
curl "${MODEL_PROXY_URL%/}/openapi/v1/responses" \
  -H "Authorization: Bearer ${MODEL_PROXY_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"google/gemini-3.5-flash","input":"Reply with exactly: ok"}'
```

## Your First Run

After initialising your dataset and generating your Kaggle credentials, perform your first local run to verify that your Docker environment and task verifier work end-to-end.

To test the baseline environment, you can run the NOP agent. This builds the Docker image and runs the test suite without modifications (expecting Reward: 0.0).

```bash
harbor run --path tasks/example-task --agent nop
```

To test the task reference solution, you can run the Oracle agent. The `oracle` agent executes `solution/solve.sh` inside the container to solve the task and verify that your test suite passes (expecting Reward: 1.0).

```bash
harbor run --path tasks/example-task --agent oracle
```

To run an LLM agent (e.g. `mini-swe-agent`) locally using your Kaggle Model Proxy credentials:

```bash
source .env
OPENAI_API_KEY="${MODEL_PROXY_API_KEY}" \
OPENAI_BASE_URL="${MODEL_PROXY_URL%/}/openapi/v1" \
harbor run --path tasks/example-task --agent mini-swe-agent --model openai/google/gemini-3.5-flash
```

After the run finishes, you can inspect the run results in `jobs/`. You can view a summary using `harbor view jobs`, or check detailed logs in `jobs/<timestamp>/<task-name>/trial.log` and `jobs/<timestamp>/<task-name>/verifier/ctrf.json`.

## Testing against Kaggle

You can verify and run a task using `mini-swe-agent` on the Kaggle Harbor executor Docker image locally:

```bash
source .env
docker run --rm -it \
  --privileged \
  -v "$PWD/kaggle/working:/kaggle/working" \
  -v "harbor-dind-data:/var/lib/docker" \
  -e KAGGLE_TASK_REPO_URL="git@github.com:Kaggle/kaggle-benchmark-starter-template.git" \
  -e KAGGLE_TASK_PATH="tasks/hello-world" \
  -e KAGGLE_HARBOR_AGENT="mini-swe-agent" \
  -e LLM_DEFAULT="openai/google/gemini-3.5-flash" \
  -e KAGGLE_HARBOR_MODEL="openai/google/gemini-3.5-flash" \
  -e MODEL_PROXY_BASE_URL="${MODEL_PROXY_URL%/}/openapi/v1" \
  -e MODEL_PROXY_API_KEY="${MODEL_PROXY_API_KEY}" \
  us-west1-docker.pkg.dev/kaggle-playground-170215/kaggle-benchmarks/harbor-git-v1:latest
```

> **Note:**
>
> - The executor container automatically sets `ANTHROPIC_API_KEY` if it detects a Claude model, and sets `OPENAI_API_KEY` otherwise.
> - Additional environment variables can be passed into the container using extra `-e VAR_NAME="value"` flags.

Alternatively, run `./run_mini_swe_agent.sh` to execute the task using the pre-configured script.

## Running your task on Kaggle

Kaggle runs Harbor tasks whose definition and assets are delivered as **mounted Kaggle Datasets** — there is no git clone and no Docker image for you to build or push. You upload your task definition as a Kaggle Dataset, then register a benchmark task that points at a pinned version of it.

To gain access to the Kaggle API that allows you to push/run these tasks on Kaggle, contact [kaggle-benchmarks@google.com](mailto:kaggle-benchmarks@google.com) from the email associated with your Kaggle user so we can review the request and grant access. After you're confirmed to have been granted access, follow the instructions below to use the API. **NOTE: This feature is currently under active development and the API is subject to change as needed.**

### 1. Push your task definition as a Kaggle Dataset

Your datasets can be private — Kaggle resolves them against your own read access, so no registry permissions or service-account grants are needed. Upload the repository root as a single dataset so that every task under `tasks/` (and shared code such as `agents/`) travels together:

```bash
# From the repository root. Creates dataset-metadata.json — edit the `id`
# field to "<your-kaggle-username>/<dataset-slug>" before uploading.
kaggle datasets init -p .

# First upload. Use `-r tar` so the nested task directories are preserved
# rather than skipped.
kaggle datasets create -p . -r tar

# Every subsequent change to a task creates a new version.
kaggle datasets version -p . -r tar -m "Update hello-world verifier"
```

Any data your task needs at run time that isn't part of the task definition (large binaries, private corpora, model weights) should be uploaded as **separate** datasets the same way. They get mounted alongside the definition at paths you choose.

Note the version number of each upload — the API requires it.

### 2. Register the task

Using the same API key you generated in [Generating your Kaggle Credentials](#generating-your-kaggle-credentials), send a POST request like this:

```shell
curl -X POST https://www.kaggle.com/api/v1/benchmarks/tasks/push \
  -H "Authorization: Bearer KGAT_..." \
  -H "Content-Type: application/json" -d '{ ... }'
```

Use the following payload for **either** new tasks **or** updates to existing tasks (which produce new versions). JSON does not support comments — strip them before sending:

```json
{
  // This is a unique slug that you determine. If a task that you own already
  // exists under this slug, a new version will be created.
  "slug": "my-harbor-task",
  "definition": {
    "harborKaggleDatasets": {
      // The dataset holding your task definition (task.toml, environment/,
      // tests/, solution/, instruction.md).
      "definitionSource": {
        // NOTE: The "/versions/N" segment is REQUIRED. Requests without an
        // explicit version are rejected — a task must be pinned and
        // reproducible, so there is no "latest" equivalent here.
        "datasetVersionSlug": "my-username/kaggle-benchmark-starter-template/versions/1",
        // Sub-directory within the dataset that contains task.toml. Omit (or
        // leave empty) when task.toml sits at the dataset root.
        "subPath": "tasks/hello-world"
      },
      // Optional. Additional datasets mounted read-only into the container at
      // paths you choose, so a task ported from local development can keep
      // reading from the paths it already expects.
      "mounts": [
        {
          "datasetVersionSlug": "my-username/my-asset-data/versions/3",
          "mountPath": "/data/asset-a"
        }
      ]
    }
  }
}
```

Mount rules worth knowing before you pick paths:

- The task-definition dataset is mounted for you at `/kaggle/input/<dataset-slug>`, and `KAGGLE_TASK_DEFINITION_PATH` is set to that path plus your `subPath`. You do not specify a `mountPath` for it.
- Asset `mountPath` values must be absolute, may only contain letters, digits, `-`, `_`, `.` and `/`, and must be unique across the mount list.
- Paths owned by the platform are rejected: `/var/lib/docker`, `/kaggle/working`, the injected-secrets directory, and the reserved `/kaggle/input`, `/kaggle/src` and `/kaggle/lib` roots.
- All mounts are read-only. Write your outputs to `/kaggle/working`.
- The number of asset mounts per task version is capped by the same site limit that applies to notebook data sources.

Your read access to every referenced dataset version is re-checked on **every run**, against whoever invokes the run rather than whoever created the task. If a dataset is made private or access is revoked after the task is registered, later runs fail rather than silently falling back to a different version. Sharing a task does not share its datasets — collaborators need their own read access to each one.

> **Note:** Unlike the Docker-image task type, the dataset-backed definition does not currently accept `envVariables`, `secrets`, `description`, or `title`. Task-level configuration belongs in `task.toml` — declare anything your task or verifier needs under `[environment.env]` and `[verifier.env]`.

### 3. Run it and read the logs

Schedule runs against one or more models:

```shell
curl -X POST https://www.kaggle.com/api/v1/benchmarks/tasks/schedule \
  -H "Authorization: Bearer KGAT_..." \
  -H "Content-Type: application/json" \
  -d '{
        "taskSlugs": [{ "taskSlug": "my-harbor-task" }],
        "modelVersionSlugs": ["claude-sonnet-4-6-default"]
      }'
```

Then use the Kaggle CLI to fetch logs from the run:

```shell
# Replace my-harbor-task with the unique slug you used above.
kaggle benchmarks tasks logs my-harbor-task
```

If you run into any unexpected problems, reach out to your Kaggle engineer (or [kaggle-benchmarks@google.com](mailto:kaggle-benchmarks@google.com) if you aren't sure who that would be) so we can help investigate. As mentioned above, this is an API under development so we may encounter some bugs along the way.
