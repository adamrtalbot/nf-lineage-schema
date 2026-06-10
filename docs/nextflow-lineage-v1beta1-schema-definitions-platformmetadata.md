# PlatformMetadata Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata
```

Seqera Platform metadata associated with a workflow execution (introduced in Nextflow 26.04).

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## PlatformMetadata Type

`object` ([PlatformMetadata](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md))

# PlatformMetadata Properties

| Property                    | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                           |
| :-------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [workflowId](#workflowid)   | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowId")                  |
| [workflowUrl](#workflowurl) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-url.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowUrl")                |
| [user](#user)               | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user")                      |
| [workspace](#workspace)     | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace")            |
| [computeEnv](#computeenv)   | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv") |
| [pipeline](#pipeline)       | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline")              |
| [labels](#labels)           | `array`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/labels")                  |
| Additional Properties       | Any      | Optional | can be null    |                                                                                                                                                                                                                                                                      |

## workflowId

Seqera Platform workflow identifier

`workflowId`

* is optional

* Type: `string` ([Workflow ID](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-id.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowId")

### workflowId Type

`string` ([Workflow ID](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-id.md))

### workflowId Examples

```json
"wf1234"
```

## workflowUrl

Seqera Platform watch URL for the workflow execution

`workflowUrl`

* is optional

* Type: `string` ([Workflow URL](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-url.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-url.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowUrl")

### workflowUrl Type

`string` ([Workflow URL](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflow-url.md))

## user

Platform user executing the workflow

`user`

* is optional

* Type: `object` ([Platform User](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user")

### user Type

`object` ([Platform User](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md))

## workspace

Platform workspace for the workflow execution

`workspace`

* is optional

* Type: `object` ([Platform Workspace](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace")

### workspace Type

`object` ([Platform Workspace](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md))

## computeEnv

Platform compute environment for the workflow execution

`computeEnv`

* is optional

* Type: `object` ([Platform Compute Environment](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv")

### computeEnv Type

`object` ([Platform Compute Environment](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md))

## pipeline

Platform pipeline for the workflow execution

`pipeline`

* is optional

* Type: `object` ([Platform Pipeline](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline")

### pipeline Type

`object` ([Platform Pipeline](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md))

## labels

Platform labels attached to the workflow execution

`labels`

* is optional

* Type: `string[]` ([Platform Label](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels-platform-label.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/labels")

### labels Type

`string[]` ([Platform Label](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels-platform-label.md))

## Additional Properties

Additional properties are allowed and do not have to follow a specific schema
