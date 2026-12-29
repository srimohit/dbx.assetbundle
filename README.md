# Databricks Asset Bundle: dev and prod

A starter Databricks Asset Bundle that keeps a job and a pipeline in Git, with catalog and schema variables that change per target.

## What it shows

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
