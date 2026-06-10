# Workflow Run Name Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/name
```

Workflow run name - often auto-generated or user-provided

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## name Type

`string` ([Workflow Run Name](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-workflow-run-name.md))

## name Constraints

**minimum length**: the minimum number of characters for this string is: `1`

## name Examples

```json
"silly_darwin"
```

```json
"user_analysis_run"
```

```json
"my-workflow-2024"
```
