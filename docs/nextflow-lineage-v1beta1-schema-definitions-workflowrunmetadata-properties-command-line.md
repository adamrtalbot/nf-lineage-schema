# Command Line Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commandLine
```

Command line used to launch the workflow run

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## commandLine Type

`string` ([Command Line](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-command-line.md))

## commandLine Examples

```json
"nextflow run 'https://github.com/nextflow-io/hello' -name big_kare -with-tower -r master"
```
