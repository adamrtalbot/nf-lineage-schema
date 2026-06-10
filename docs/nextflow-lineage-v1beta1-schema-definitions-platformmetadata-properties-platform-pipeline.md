# Platform Pipeline Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline
```

Platform pipeline for the workflow execution

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## pipeline Type

`object` ([Platform Pipeline](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md))

# pipeline Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                      |
| :-------------------- | :------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [id](#id)             | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/id")             |
| [name](#name)         | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/name")         |
| [revision](#revision) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/revision") |
| [commitId](#commitid) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/commitId") |

## id

Pipeline identifier

`id`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/id")

### id Type

`string`

## name

Pipeline name

`name`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/name")

### name Type

`string`

## revision

Pipeline revision

`revision`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/revision")

### revision Type

`string`

## commitId

Pipeline commit identifier

`commitId`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline/properties/commitId")

### commitId Type

`string`
