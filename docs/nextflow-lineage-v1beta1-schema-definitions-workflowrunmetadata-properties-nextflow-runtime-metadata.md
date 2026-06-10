# Nextflow Runtime Metadata Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/nextflow
```

Nextflow runtime information (version, build, language settings)

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## nextflow Type

`object` ([Nextflow Runtime Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md))

## nextflow Examples

```json
{
  "version": "26.04.0",
  "build": "5950",
  "timestamp": "2026-04-01T00:00:00Z",
  "enable": {
    "dsl": 2
  }
}
```
