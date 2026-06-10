# Nextflow Lineage Schema

## ⚠️ Disclaimer

This is an **unofficial schema** for the Nextflow lineage feature.

- It is built manually by me
- It is **not supported** in any way, shape, or form
- Use at your own risk

## Compatibility

- **Updated for Nextflow 26.04**: `WorkflowRun` now includes an optional `metadata` field capturing the raw workflow execution metadata, including Seqera Platform context (`platform`), introduced in Nextflow 26.04 (PR #6545). The field is absent for runs recorded by older Nextflow versions.
- **Nextflow 25.10+**: The schema supports the version/kind/spec wrapper format introduced in Nextflow 25.10 (PR #6075). Serialized lineage objects are wrapped with `version`, `kind`, and `spec` fields for better type discrimination and forward compatibility.
- The lineage data model version remains `lineage/v1beta1`.

## Documentation

See the [`docs`](./docs/README.md) directory for the documentation on the nf-lineage models.

Documentation is automatically generated using [@adobe/jsonschema2md](https://github.com/adobe/jsonschema2md).

## Contributing

Please feel free to:

- Open issues for bugs, questions, or suggestions
- Submit pull requests for improvements
- Help make this schema better for the community

## Schema

The main schema file is `nextflow-lineage-v1beta1-schema.json` which defines the structure for Nextflow lineage data.

## Usage

You can use the schema with any system that supports JSON schema version 2020-12. See the [JSON schema documents for more tools](https://json-schema.org/tools) which can use this schema file.

As an example, I have built documentation for the schema using [@adobe/jsonschema2md](https://github.com/adobe/jsonschema2md) which can be found in the [`docs`](./docs/README.md) directory. This also writes the `out/nextflow-lineage-v1beta1-schema.json` file which is parsed by the docs tool.
