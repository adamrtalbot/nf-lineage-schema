# Platform User Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user
```

Platform user executing the workflow

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## user Type

`object` ([Platform User](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md))

# user Properties

| Property                      | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                      |
| :---------------------------- | :------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [id](#id)                     | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user-properties-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user/properties/id")                     |
| [userName](#username)         | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user-properties-username.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user/properties/userName")         |
| [organization](#organization) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user-properties-organization.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user/properties/organization") |

## id

User identifier

`id`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user-properties-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user/properties/id")

### id Type

`string`

## userName

User name

`userName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user-properties-username.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user/properties/userName")

### userName Type

`string`

## organization

User organization

`organization`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user-properties-organization.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user/properties/organization")

### organization Type

`string`
