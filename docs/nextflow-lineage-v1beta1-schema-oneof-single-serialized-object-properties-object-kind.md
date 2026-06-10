# Object Kind Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/kind
```

Type discriminator for polymorphic lineage objects

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## kind Type

`string` ([Object Kind](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-object-kind.md))

## kind Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value              | Explanation |
| :----------------- | :---------- |
| `"WorkflowRun"`    |             |
| `"WorkflowOutput"` |             |
| `"Workflow"`       |             |
| `"TaskRun"`        |             |
| `"TaskOutput"`     |             |
| `"FileOutput"`     |             |
