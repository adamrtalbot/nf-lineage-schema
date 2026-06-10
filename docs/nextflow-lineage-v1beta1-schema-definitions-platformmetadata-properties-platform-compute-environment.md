# Platform Compute Environment Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv
```

Platform compute environment for the workflow execution

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## computeEnv Type

`object` ([Platform Compute Environment](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md))

# computeEnv Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                                                       |
| :-------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [id](#id)             | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv/properties/id")             |
| [name](#name)         | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv/properties/name")         |
| [platform](#platform) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-platform.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv/properties/platform") |

## id

Compute environment identifier

`id`

* is optional

* Type: `string` ([Compute Environment ID](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-id.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv/properties/id")

### id Type

`string` ([Compute Environment ID](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-id.md))

## name

Compute environment name

`name`

* is optional

* Type: `string` ([Compute Environment Name](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv/properties/name")

### name Type

`string` ([Compute Environment Name](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-name.md))

## platform

Compute environment platform (e.g. aws-batch, azure-batch)

`platform`

* is optional

* Type: `string` ([Compute Environment Platform](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-platform.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-platform.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv/properties/platform")

### platform Type

`string` ([Compute Environment Platform](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment-properties-compute-environment-platform.md))
