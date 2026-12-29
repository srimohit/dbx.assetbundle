<img src="assets/banner.svg" alt="One bundle deployed to a dev and a prod target" width="100%">

# Databricks Asset Bundle: dev and prod

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Asset Bundles](https://img.shields.io/badge/Asset%20Bundles-B3261E?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

A starter Databricks Asset Bundle that keeps a job and a pipeline in Git, with catalog and schema variables that change per target.

## What it shows

```mermaid
flowchart LR
    g[("Git repo")] --> b["Asset bundle<br/>databricks.yml"]
    b -->|"--target dev"| d["Dev workspace folder"]
    b -->|"--target prod"| p["Prod workspace folder"]
    classDef key fill:#FF6B4A,stroke:#FF6B4A,color:#10182B,font-weight:bold
    classDef warn stroke:#FF6B4A,stroke-width:2px,stroke-dasharray:5 4
    class b key
```

- One project deployed to two targets, `dev` and `prod`, from the same code
- A job, defined in YAML, that runs a notebook
- A small pipeline (`dlt`) that creates a demo table

## Layout

```
dab/
  databricks.yml      bundle name and the dev and prod targets
  resources/          job and pipeline definitions
  src/                notebook and pipeline code
  tests/              test setup from the Databricks template
```

## Deploy

You need a Databricks workspace and the [Databricks CLI](https://docs.databricks.com/dev-tools/cli/databricks-cli.html), signed in. First change the workspace `host`, the user name and the paths in `databricks.yml` and `resources/` to your own.

```bash
cd dab
databricks bundle validate
databricks bundle deploy --target dev
databricks bundle run job1 --target dev
```

## Good to know

- `resources/pipelines/pipeline1.yml` holds pipeline settings exported from the workspace. To deploy the pipeline with the bundle, move them under `resources: pipelines:`.
- `tests/sample_taxis_test.py` is the template's example and needs a `taxis` module that this project does not include.

For a complete pipeline deployed as a bundle, see [flight-bookings-declarative-pipeline](https://github.com/srimohit/flight-bookings-declarative-pipeline).
