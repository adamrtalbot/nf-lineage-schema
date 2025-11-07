# Untitled undefined type in Nextflow Lineage Data Model v1beta1 Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/spec
```

The actual lineage object data wrapped in the spec field

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## spec Type

merged type ([Details](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-spec.md))

one (and only one) of

* [WorkflowRun](nextflow-lineage-v1beta1-schema-definitions-workflowrun.md "check type definition")

* [WorkflowOutput](nextflow-lineage-v1beta1-schema-definitions-workflowoutput.md "check type definition")

* [Workflow](nextflow-lineage-v1beta1-schema-definitions-workflow.md "check type definition")

* [TaskRun](nextflow-lineage-v1beta1-schema-definitions-taskrun.md "check type definition")

* [TaskOutput](nextflow-lineage-v1beta1-schema-definitions-taskoutput.md "check type definition")

* [FileOutput](nextflow-lineage-v1beta1-schema-definitions-fileoutput.md "check type definition")
