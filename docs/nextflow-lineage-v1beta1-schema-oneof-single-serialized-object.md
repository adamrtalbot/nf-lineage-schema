# Single Serialized Object Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0
```

Single lineage object (WorkflowRun, TaskRun, FileOutput, etc.) serialized with version/kind/spec wrapper

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Forbidden             | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## 0 Type

`object` ([Single Serialized Object](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object.md))

# 0 Properties

| Property            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                         |
| :------------------ | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [version](#version) | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-version.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/version")  |
| [kind](#kind)       | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-object-kind.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/kind")         |
| [spec](#spec)       | Merged   | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-object-spec.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/spec") |

## version

Lineage model version identifier - must be 'lineage/v1beta1'

`version`

* is required

* Type: `string` ([Lineage Version](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-version.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-version.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/version")

### version Type

`string` ([Lineage Version](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-version.md))

### version Constraints

**constant**: the value of this property must be equal to:

```json
"lineage/v1beta1"
```

### version Examples

```json
"lineage/v1beta1"
```

## kind

Type discriminator for polymorphic lineage objects

`kind`

* is required

* Type: `string` ([Object Kind](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-object-kind.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-object-kind.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/kind")

### kind Type

`string` ([Object Kind](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-object-kind.md))

### kind Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value              | Explanation |
| :----------------- | :---------- |
| `"WorkflowRun"`    |             |
| `"WorkflowOutput"` |             |
| `"Workflow"`       |             |
| `"TaskRun"`        |             |
| `"TaskOutput"`     |             |
| `"FileOutput"`     |             |

## spec

The actual lineage object data wrapped in the spec field

`spec`

* is required

* Type: merged type ([Lineage Object Spec](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-object-spec.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-object-spec.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0/properties/spec")

### spec Type

merged type ([Lineage Object Spec](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object-properties-lineage-object-spec.md))

one (and only one) of

* [WorkflowRun](nextflow-lineage-v1beta1-schema-definitions-workflowrun.md "check type definition")

* [WorkflowOutput](nextflow-lineage-v1beta1-schema-definitions-workflowoutput.md "check type definition")

* [Workflow](nextflow-lineage-v1beta1-schema-definitions-workflow.md "check type definition")

* [TaskRun](nextflow-lineage-v1beta1-schema-definitions-taskrun.md "check type definition")

* [TaskOutput](nextflow-lineage-v1beta1-schema-definitions-taskoutput.md "check type definition")

* [FileOutput](nextflow-lineage-v1beta1-schema-definitions-fileoutput.md "check type definition")
