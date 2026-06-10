# Platform Workspace Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace
```

Platform workspace for the workflow execution

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## workspace Type

`object` ([Platform Workspace](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md))

# workspace Properties

| Property                      | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                                          |
| :---------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [id](#id)                     | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/id")                     |
| [name](#name)                 | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/name")                 |
| [fullName](#fullname)         | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-full-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/fullName")        |
| [organization](#organization) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-organization.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/organization") |

## id

Workspace identifier

`id`

* is optional

* Type: `string` ([Workspace ID](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-id.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/id")

### id Type

`string` ([Workspace ID](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-id.md))

## name

Workspace name

`name`

* is optional

* Type: `string` ([Workspace Name](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/name")

### name Type

`string` ([Workspace Name](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-name.md))

## fullName

Workspace full name

`fullName`

* is optional

* Type: `string` ([Workspace Full Name](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-full-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-full-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/fullName")

### fullName Type

`string` ([Workspace Full Name](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-full-name.md))

## organization

Organization name

`organization`

* is optional

* Type: `string` ([Workspace Organization](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-organization.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-organization.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace/properties/organization")

### organization Type

`string` ([Workspace Organization](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace-properties-workspace-organization.md))
