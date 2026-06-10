# Nextflow Lineage Data Model v1beta1 Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json
```

JSON Schema for Nextflow lineage data model version v1beta1. This schema validates data lineage information produced by Nextflow workflows including checksums, file paths, task runs, workflow runs, and their relationships.

| Abstract               | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                 |
| :--------------------- | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :--------------------------------------------------------------------------------------------------------- |
| Cannot be instantiated | Yes        | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## Nextflow Lineage Data Model v1beta1 Type

`object` ([Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema.md))

one (and only one) of

* [Single Serialized Object](nextflow-lineage-v1beta1-schema-oneof-single-serialized-object.md "check type definition")

* [Multiple Workflow Runs](nextflow-lineage-v1beta1-schema-oneof-multiple-workflow-runs.md "check type definition")

# Nextflow Lineage Data Model v1beta1 Definitions

## Definitions group Checksum

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum"}
```

| Property                | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                       |
| :---------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [value](#value)         | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum-properties-value.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum/properties/value")         |
| [algorithm](#algorithm) | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum-properties-algorithm.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum/properties/algorithm") |
| [mode](#mode)           | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum-properties-mode.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum/properties/mode")           |

### value

The checksum value as a hexadecimal string

`value`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum-properties-value.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum/properties/value")

#### value Type

`string`

#### value Constraints

**minimum length**: the minimum number of characters for this string is: `1`

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^[a-fA-F0-9]+$
```

[try pattern](https://regexr.com/?expression=%5E%5Ba-fA-F0-9%5D%2B%24 "try regular expression with regexr.com")

#### value Examples

```json
"a1b2c3d4e5f6"
```

```json
"1234567890abcdef"
```

### algorithm

The algorithm used to compute the checksum. Currently only 'nextflow' is supported.

`algorithm`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum-properties-algorithm.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum/properties/algorithm")

#### algorithm Type

`string`

#### algorithm Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value        | Explanation |
| :----------- | :---------- |
| `"nextflow"` |             |

### mode

The hashing mode used to compute the checksum

`mode`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum-properties-mode.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum/properties/mode")

#### mode Type

`string`

#### mode Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value        | Explanation |
| :----------- | :---------- |
| `"standard"` |             |
| `"deep"`     |             |
| `"lenient"`  |             |
| `"sha256"`   |             |

#### mode Examples

```json
"standard"
```

```json
"deep"
```

```json
"lenient"
```

```json
"sha256"
```

## Definitions group DataPath

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/DataPath"}
```

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                             |
| :-------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [path](#path)         | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-datapath-properties-path.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/DataPath/properties/path") |
| [checksum](#checksum) | `object` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/DataPath/properties/checksum")             |

### path

Real path of the data as a URI (file://, s3://, etc.)

`path`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-datapath-properties-path.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/DataPath/properties/path")

#### path Type

`string`

#### path Constraints

**URI**: the string must be a URI, according to [RFC 3986](https://tools.ietf.org/html/rfc3986 "check the specification")

#### path Examples

```json
"file:///path/to/script.nf"
```

```json
"file:///path/to/input.txt"
```

### checksum

Models a checksum including the value as well as the algorithm and mode used to compute it

`checksum`

* is required

* Type: `object` ([Checksum](nextflow-lineage-v1beta1-schema-definitions-checksum.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/DataPath/properties/checksum")

#### checksum Type

`object` ([Checksum](nextflow-lineage-v1beta1-schema-definitions-checksum.md))

## Definitions group Parameter

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter"}
```

| Property          | Type          | Required | Nullable       | Defined by                                                                                                                                                                                                                           |
| :---------------- | :------------ | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [type](#type)     | `string`      | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-type.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter/properties/type")             |
| [name](#name)     | `string`      | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter/properties/name")             |
| [value](#value-1) | Not specified | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-parameter-value.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter/properties/value") |

### type

The parameter type - one of the supported Nextflow parameter types

`type`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-type.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter/properties/type")

#### type Type

`string`

#### type Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value          | Explanation |
| :------------- | :---------- |
| `"stdout"`     |             |
| `"stdin"`      |             |
| `"path"`       |             |
| `"val"`        |             |
| `"env"`        |             |
| `"eval"`       |             |
| `"each"`       |             |
| `"Path"`       |             |
| `"String"`     |             |
| `"Collection"` |             |
| `"Map"`        |             |

#### type Examples

```json
"path"
```

```json
"val"
```

```json
"env"
```

```json
"String"
```

```json
"Collection"
```

### name

The parameter name - must be a valid identifier

`name`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter/properties/name")

#### name Type

`string`

#### name Constraints

**minimum length**: the minimum number of characters for this string is: `1`

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^[a-zA-Z_][a-zA-Z0-9_]*$
```

[try pattern](https://regexr.com/?expression=%5E%5Ba-zA-Z_%5D%5Ba-zA-Z0-9_%5D*%24 "try regular expression with regexr.com")

#### name Examples

```json
"input_file"
```

```json
"output_dir"
```

```json
"threads"
```

```json
"sample_id"
```

### value

The parameter value - can be any type depending on the parameter type. For 'path' types, may contain file paths or lid:// URIs. For 'val' types, contains primitive values.

`value`

* is required

* Type: unknown ([Parameter Value](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-parameter-value.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-parameter-value.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter/properties/value")

#### value Type

unknown ([Parameter Value](nextflow-lineage-v1beta1-schema-definitions-parameter-properties-parameter-value.md))

#### value Examples

```json
"file:///path/to/input.txt"
```

```json
"lid://abc123/output.txt"
```

```json
42
```

```json
"sample_name"
```

```json
[
  "item1",
  "item2"
]
```

## Definitions group FileOutput

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput"}
```

| Property                    | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                               |
| :-------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [path](#path-1)             | `string`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-path.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/path")               |
| [checksum](#checksum-1)     | `object`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/checksum")                             |
| [source](#source)           | `string`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-source.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/source")           |
| [workflowRun](#workflowrun) | `string`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/workflowRun") |
| [taskRun](#taskrun)         | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-taskrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/taskRun")         |
| [size](#size)               | `integer` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-size.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/size")               |
| [createdAt](#createdat)     | `string`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-createdat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/createdAt")     |
| [modifiedAt](#modifiedat)   | `string`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-modifiedat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/modifiedAt")   |
| [labels](#labels)           | `array`   | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/labels")           |

### path

Real path of the output data as a URI (file://, s3://, etc.)

`path`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-path.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/path")

#### path Type

`string`

#### path Constraints

**URI**: the string must be a URI, according to [RFC 3986](https://tools.ietf.org/html/rfc3986 "check the specification")

#### path Examples

```json
"file:///path/to/output.txt"
```

```json
"s3://bucket/output.txt"
```

### checksum

Models a checksum including the value as well as the algorithm and mode used to compute it

`checksum`

* is required

* Type: `object` ([Checksum](nextflow-lineage-v1beta1-schema-definitions-checksum.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/checksum")

#### checksum Type

`object` ([Checksum](nextflow-lineage-v1beta1-schema-definitions-checksum.md))

### source

Entity that generated the data - lid:// URI referencing FileOutput, TaskRun, or WorkflowRun

`source`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-source.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/source")

#### source Type

`string`

#### source Constraints

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^lid://[a-fA-F0-9]+(/.*)?$
```

[try pattern](https://regexr.com/?expression=%5Elid%3A%2F%2F%5Ba-fA-F0-9%5D%2B\(%2F.*\)%3F%24 "try regular expression with regexr.com")

#### source Examples

```json
"lid://1234567890abcdef"
```

```json
"lid://abc123/output.txt"
```

### workflowRun

Reference to the WorkflowRun that generated the data - lid:// URI

`workflowRun`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/workflowRun")

#### workflowRun Type

`string`

#### workflowRun Constraints

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^lid://[a-fA-F0-9]+$
```

[try pattern](https://regexr.com/?expression=%5Elid%3A%2F%2F%5Ba-fA-F0-9%5D%2B%24 "try regular expression with regexr.com")

#### workflowRun Examples

```json
"lid://1234567890abcdef"
```

### taskRun

Reference to the task that generated the data - lid:// URI (null for workflow-level outputs)

`taskRun`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-taskrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/taskRun")

#### taskRun Type

`string`

#### taskRun Constraints

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^lid://[a-fA-F0-9]+$
```

[try pattern](https://regexr.com/?expression=%5Elid%3A%2F%2F%5Ba-fA-F0-9%5D%2B%24 "try regular expression with regexr.com")

#### taskRun Examples

```json
"lid://abc123def456"
```

```json
null
```

### size

Size of the data

`size`

* is required

* Type: `integer`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-size.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/size")

#### size Type

`integer`

#### size Constraints

**minimum**: the value of this number must greater than or equal to: `0`

### createdAt

Data creation date (ISO 8601 format)

`createdAt`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-createdat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/createdAt")

#### createdAt Type

`string`

#### createdAt Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

### modifiedAt

Data last modified date (ISO 8601 format)

`modifiedAt`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-modifiedat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/modifiedAt")

#### modifiedAt Type

`string`

#### modifiedAt Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

### labels

Labels attached to the data

`labels`

* is optional

* Type: `string[]` ([Label](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-labels-label.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/labels")

#### labels Type

`string[]` ([Label](nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-labels-label.md))

## Definitions group TaskOutput

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput"}
```

| Property                      | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                     |
| :---------------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [taskRun](#taskrun-1)         | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-taskrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/taskRun")               |
| [workflowRun](#workflowrun-1) | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/workflowRun")       |
| [createdAt](#createdat-1)     | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-createdat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/createdAt")           |
| [output](#output)             | `array`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/output") |
| [labels](#labels-1)           | `array`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/labels")     |

### taskRun

Reference to the task that generated the output

`taskRun`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-taskrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/taskRun")

#### taskRun Type

`string`

### workflowRun

Reference to the WorkflowRun that generated the output

`workflowRun`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/workflowRun")

#### workflowRun Type

`string`

### createdAt

Creation date of this task output description (ISO 8601 format)

`createdAt`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-createdat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/createdAt")

#### createdAt Type

`string`

#### createdAt Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

### output

Output of the task

`output`

* is required

* Type: `object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/output")

#### output Type

`object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

### labels

Labels attached to the task output

`labels`

* is optional

* Type: `string[]` ([Label](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-labels-label.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/labels")

#### labels Type

`string[]` ([Label](nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-labels-label.md))

## Definitions group TaskRun

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun"}
```

| Property                      | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                             |
| :---------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [sessionId](#sessionid)       | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/sessionId")         |
| [name](#name-1)               | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/name")                   |
| [codeChecksum](#codechecksum) | `object` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/codeChecksum")                          |
| [script](#script)             | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-script.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/script")               |
| [input](#input)               | `array`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-task-input-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/input") |
| [container](#container)       | `string` | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/container")         |
| [conda](#conda)               | `string` | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-conda.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/conda")                 |
| [spack](#spack)               | `string` | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-spack.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/spack")                 |
| [architecture](#architecture) | `string` | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-architecture.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/architecture")   |
| [globalVars](#globalvars)     | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-global-variables.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/globalVars") |
| [binEntries](#binentries)     | `array`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-binary-entries.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/binEntries")   |
| [workflowRun](#workflowrun-2) | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/workflowRun")     |

### sessionId

Execution session identifier - UUID format

`sessionId`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/sessionId")

#### sessionId Type

`string`

#### sessionId Constraints

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$
```

[try pattern](https://regexr.com/?expression=%5E%5B0-9a-fA-F%5D%7B8%7D-%5B0-9a-fA-F%5D%7B4%7D-%5B0-9a-fA-F%5D%7B4%7D-%5B0-9a-fA-F%5D%7B4%7D-%5B0-9a-fA-F%5D%7B12%7D%24 "try regular expression with regexr.com")

#### sessionId Examples

```json
"550e8400-e29b-41d4-a716-446655440000"
```

### name

Task name as defined in the workflow

`name`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/name")

#### name Type

`string`

#### name Constraints

**minimum length**: the minimum number of characters for this string is: `1`

#### name Examples

```json
"FASTQC"
```

```json
"BWA_MEM"
```

```json
"SAMTOOLS_SORT"
```

### codeChecksum

Models a checksum including the value as well as the algorithm and mode used to compute it

`codeChecksum`

* is required

* Type: `object` ([Checksum](nextflow-lineage-v1beta1-schema-definitions-checksum.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-checksum.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/codeChecksum")

#### codeChecksum Type

`object` ([Checksum](nextflow-lineage-v1beta1-schema-definitions-checksum.md))

### script

Resolved task script

`script`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-script.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/script")

#### script Type

`string`

### input

Task run input

`input`

* is required

* Type: `object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-task-input-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/input")

#### input Type

`object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

### container

Container used for the task run

`container`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/container")

#### container Type

`string`

### conda

Conda environment used for the task run

`conda`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-conda.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/conda")

#### conda Type

`string`

### spack

Spack environment used for the task run

`spack`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-spack.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/spack")

#### spack Type

`string`

### architecture

Architecture defined in the Spack environment used for the task run

`architecture`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-architecture.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/architecture")

#### architecture Type

`string`

### globalVars

Global variables defined in the task run

`globalVars`

* is optional

* Type: `object` ([Global Variables](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-global-variables.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-global-variables.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/globalVars")

#### globalVars Type

`object` ([Global Variables](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-global-variables.md))

### binEntries

Binaries used in the task run

`binEntries`

* is optional

* Type: `object[]` ([DataPath](nextflow-lineage-v1beta1-schema-definitions-datapath.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-binary-entries.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/binEntries")

#### binEntries Type

`object[]` ([DataPath](nextflow-lineage-v1beta1-schema-definitions-datapath.md))

### workflowRun

Workflow run associated to the task run

`workflowRun`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/workflowRun")

#### workflowRun Type

`string`

## Definitions group Workflow

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow"}
```

| Property                    | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                            |
| :-------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [scriptFiles](#scriptfiles) | `array`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow-properties-script-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/scriptFiles") |
| [repository](#repository)   | `string` | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/repository")    |
| [commitId](#commitid)       | `string` | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/commitId")        |

### scriptFiles

List of script files defining a workflow (main script and modules)

`scriptFiles`

* is required

* Type: `object[]` ([DataPath](nextflow-lineage-v1beta1-schema-definitions-datapath.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow-properties-script-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/scriptFiles")

#### scriptFiles Type

`object[]` ([DataPath](nextflow-lineage-v1beta1-schema-definitions-datapath.md))

#### scriptFiles Constraints

**minimum number of items**: the minimum number of items for this array is: `1`

#### scriptFiles Examples

```json
[
  {
    "path": "file:///path/to/main.nf",
    "checksum": {
      "value": "abc123",
      "algorithm": "nextflow",
      "mode": "standard"
    }
  }
]
```

### repository

Workflow repository URL (git, github, etc.) or null if local

`repository`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/repository")

#### repository Type

`string`

#### repository Constraints

**URI**: the string must be a URI, according to [RFC 3986](https://tools.ietf.org/html/rfc3986 "check the specification")

#### repository Examples

```json
"https://github.com/user/workflow.git"
```

```json
null
```

### commitId

Git commit identifier (SHA) or null if not from a repository

`commitId`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/commitId")

#### commitId Type

`string`

#### commitId Constraints

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^[a-fA-F0-9]{6,40}$
```

[try pattern](https://regexr.com/?expression=%5E%5Ba-fA-F0-9%5D%7B6%2C40%7D%24 "try regular expression with regexr.com")

#### commitId Examples

```json
"a1b2c3d4e5f6789"
```

```json
"1234567890abcdef1234567890abcdef12345678"
```

```json
null
```

## Definitions group WorkflowOutput

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput"}
```

| Property                      | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                 |
| :---------------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [createdAt](#createdat-2)     | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-createdat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/createdAt")               |
| [workflowRun](#workflowrun-3) | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/workflowRun")           |
| [output](#output-1)           | `array`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-workflow-output-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/output") |

### createdAt

Creation date of the workflow output (ISO 8601 format)

`createdAt`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-createdat.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/createdAt")

#### createdAt Type

`string`

#### createdAt Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

### workflowRun

Workflow run that generated the output

`workflowRun`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-workflowrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/workflowRun")

#### workflowRun Type

`string`

### output

Workflow output

`output`

* is required

* Type: `object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-workflow-output-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/output")

#### output Type

`object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

## Definitions group WorkflowRun

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun"}
```

| Property                  | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                    |
| :------------------------ | :------- | :------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [workflow](#workflow)     | `object` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/workflow")                                 |
| [sessionId](#sessionid-1) | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/sessionId")        |
| [name](#name-2)           | `string` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/name")                  |
| [params](#params)         | `array`  | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-workflow-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/params") |
| [config](#config)         | `object` | Required | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-configuration.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/config")       |
| [metadata](#metadata)     | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/metadata")                      |

### workflow

Models a workflow definition including source code and version control information

`workflow`

* is required

* Type: `object` ([Workflow](nextflow-lineage-v1beta1-schema-definitions-workflow.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflow.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/workflow")

#### workflow Type

`object` ([Workflow](nextflow-lineage-v1beta1-schema-definitions-workflow.md))

### sessionId

Execution session identifier - UUID format

`sessionId`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/sessionId")

#### sessionId Type

`string`

#### sessionId Constraints

**pattern**: the string must match the following regular expression:&#x20;

```regexp
^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$
```

[try pattern](https://regexr.com/?expression=%5E%5B0-9a-fA-F%5D%7B8%7D-%5B0-9a-fA-F%5D%7B4%7D-%5B0-9a-fA-F%5D%7B4%7D-%5B0-9a-fA-F%5D%7B4%7D-%5B0-9a-fA-F%5D%7B12%7D%24 "try regular expression with regexr.com")

#### sessionId Examples

```json
"550e8400-e29b-41d4-a716-446655440000"
```

### name

Workflow run name - often auto-generated or user-provided

`name`

* is required

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/name")

#### name Type

`string`

#### name Constraints

**minimum length**: the minimum number of characters for this string is: `1`

#### name Examples

```json
"silly_darwin"
```

```json
"user_analysis_run"
```

```json
"my-workflow-2024"
```

### params

Workflow parameters

`params`

* is required

* Type: `object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-workflow-parameters.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/params")

#### params Type

`object[]` ([Parameter](nextflow-lineage-v1beta1-schema-definitions-parameter.md))

### config

Resolved Configuration

`config`

* is required

* Type: `object` ([Configuration](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-configuration.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-configuration.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/config")

#### config Type

`object` ([Configuration](nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-configuration.md))

### metadata

Raw metadata describing the workflow execution context, derived from Nextflow's workflow metadata. End-of-run properties (completed, duration, exitStatus, errorMessage, errorReport, stats, success) are excluded because the record is written at the start of the run. Additional properties are permitted to accommodate future metadata fields.

`metadata`

* is optional

* Type: `object` ([WorkflowRunMetadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/metadata")

#### metadata Type

`object` ([WorkflowRunMetadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata.md))

## Definitions group WorkflowRunMetadata

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata"}
```

| Property                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                            |
| :---------------------------------- | :-------- | :------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [runName](#runname)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-runname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/runName")                    |
| [scriptId](#scriptid)               | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptId")                  |
| [scriptFile](#scriptfile)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptfile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptFile")              |
| [scriptName](#scriptname)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptName")              |
| [repository](#repository-1)         | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/repository")              |
| [commitId](#commitid-1)             | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commitId")                  |
| [revision](#revision)               | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/revision")                  |
| [start](#start)                     | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/start")                        |
| [commandLine](#commandline)         | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commandline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commandLine")            |
| [nextflow](#nextflow)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/nextflow") |
| [projectDir](#projectdir)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-projectdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectDir")              |
| [projectName](#projectname)         | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-projectname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectName")            |
| [launchDir](#launchdir)             | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launchdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/launchDir")                |
| [outputDir](#outputdir)             | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-outputdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/outputDir")                |
| [workDir](#workdir)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-workdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/workDir")                    |
| [homeDir](#homedir)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-homedir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/homeDir")                    |
| [userName](#username)               | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-username.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/userName")                  |
| [profile](#profile)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/profile")                    |
| [sessionId](#sessionid-2)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/sessionId")                |
| [resume](#resume)                   | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/resume")                      |
| [stubRun](#stubrun)                 | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stubrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/stubRun")                    |
| [preview](#preview)                 | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/preview")                    |
| [containerEngine](#containerengine) | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-containerengine.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/containerEngine")    |
| [container](#container-1)           | Multiple  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/container")                |
| [configFiles](#configfiles)         | `array`   | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles")    |
| [manifest](#manifest)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/manifest")                  |
| [wave](#wave)                       | `object`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/wave")                 |
| [fusion](#fusion)                   | `object`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/fusion")             |
| [failOnIgnore](#failonignore)       | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-failonignore.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/failOnIgnore")          |
| [platform](#platform)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/platform")                                         |
| Additional Properties               | Any       | Optional | can be null    |                                                                                                                                                                                                                                                                       |

### runName

Mnemonic name of the workflow run

`runName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-runname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/runName")

#### runName Type

`string`

#### runName Examples

```json
"big_kare"
```

```json
"silly_darwin"
```

### scriptId

Checksum of the main workflow script

`scriptId`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptId")

#### scriptId Type

`string`

### scriptFile

Path/URI of the main workflow script

`scriptFile`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptfile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptFile")

#### scriptFile Type

`string`

### scriptName

File name of the main workflow script

`scriptName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptName")

#### scriptName Type

`string`

### repository

Workflow project repository URL, or null if run locally

`repository`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/repository")

#### repository Type

`string`

### commitId

Git commit identifier of the workflow project, or null

`commitId`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commitId")

#### commitId Type

`string`

### revision

Git branch or tag of the workflow project, or null

`revision`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/revision")

#### revision Type

`string`

### start

Timestamp when the workflow run started (ISO 8601 format)

`start`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/start")

#### start Type

`string`

#### start Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

### commandLine

Command line used to launch the workflow run

`commandLine`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commandline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commandLine")

#### commandLine Type

`string`

#### commandLine Examples

```json
"nextflow run 'https://github.com/nextflow-io/hello' -name big_kare -with-tower -r master"
```

### nextflow

Nextflow runtime information (version, build, language settings)

`nextflow`

* is optional

* Type: `object` ([Nextflow Runtime Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/nextflow")

#### nextflow Type

`object` ([Nextflow Runtime Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md))

#### nextflow Examples

```json
{
  "version": "26.04.0",
  "build": "5950",
  "timestamp": "2026-04-01T00:00:00Z",
  "enable": {
    "dsl": 2
  }
}
```

### projectDir

Directory where the workflow project is stored

`projectDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-projectdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectDir")

#### projectDir Type

`string`

### projectName

Name of the workflow project

`projectName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-projectname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectName")

#### projectName Type

`string`

### launchDir

Directory where the workflow run was launched

`launchDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launchdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/launchDir")

#### launchDir Type

`string`

### outputDir

Workflow output directory

`outputDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-outputdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/outputDir")

#### outputDir Type

`string`

### workDir

Directory where tasks temporary files are stored

`workDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-workdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/workDir")

#### workDir Type

`string`

### homeDir

User home directory

`homeDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-homedir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/homeDir")

#### homeDir Type

`string`

### userName

Name of the user that launched the workflow run

`userName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-username.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/userName")

#### userName Type

`string`

### profile

Used configuration profile(s)

`profile`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/profile")

#### profile Type

`string`

### sessionId

Unique identifier (UUID) associated with the execution session

`sessionId`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/sessionId")

#### sessionId Type

`string`

### resume

Whether the run was launched with the resume option

`resume`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/resume")

#### resume Type

`boolean`

### stubRun

Whether the run was launched in stub-run mode

`stubRun`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stubrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/stubRun")

#### stubRun Type

`boolean`

### preview

Whether the run was launched in preview mode

`preview`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/preview")

#### preview Type

`boolean`

### containerEngine

Container engine used to execute tasks, or null

`containerEngine`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-containerengine.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/containerEngine")

#### containerEngine Type

`string`

### container

Default container image, or a map of process name to container image

`container`

* is optional

* Type: any of the following: `string` or `object` ([Details](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/container")

#### container Type

any of the following: `string` or `object` ([Details](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md))

### configFiles

Configuration files used for the run

`configFiles`

* is optional

* Type: `string[]`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles")

#### configFiles Type

`string[]`

### manifest

Workflow manifest as defined in the configuration

`manifest`

* is optional

* Type: `object` ([Manifest](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/manifest")

#### manifest Type

`object` ([Manifest](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md))

### wave

Wave container service metadata, when enabled

`wave`

* is optional

* Type: `object` ([Wave Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/wave")

#### wave Type

`object` ([Wave Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md))

### fusion

Fusion file system metadata, when enabled

`fusion`

* is optional

* Type: `object` ([Fusion Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/fusion")

#### fusion Type

`object` ([Fusion Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md))

### failOnIgnore

Whether the run fails on ignored errors

`failOnIgnore`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-failonignore.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/failOnIgnore")

#### failOnIgnore Type

`boolean`

### platform

Seqera Platform metadata associated with a workflow execution (introduced in Nextflow 26.04).

`platform`

* is optional

* Type: `object` ([PlatformMetadata](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/platform")

#### platform Type

`object` ([PlatformMetadata](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md))

### Additional Properties

Additional properties are allowed and do not have to follow a specific schema

## Definitions group PlatformMetadata

Reference this group by using

```json
{"$ref":"https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata"}
```

| Property                    | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                           |
| :-------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [workflowId](#workflowid)   | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflowid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowId")                   |
| [workflowUrl](#workflowurl) | `string` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflowurl.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowUrl")                 |
| [user](#user)               | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user")                      |
| [workspace](#workspace)     | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace")            |
| [computeEnv](#computeenv)   | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv") |
| [pipeline](#pipeline)       | `object` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline")              |
| [labels](#labels-2)         | `array`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/labels")                  |
| Additional Properties       | Any      | Optional | can be null    |                                                                                                                                                                                                                                                                      |

### workflowId

Seqera Platform workflow identifier

`workflowId`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflowid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowId")

#### workflowId Type

`string`

#### workflowId Examples

```json
"wf1234"
```

### workflowUrl

Seqera Platform watch URL for the workflow execution

`workflowUrl`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-workflowurl.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workflowUrl")

#### workflowUrl Type

`string`

### user

Platform user executing the workflow

`user`

* is optional

* Type: `object` ([Platform User](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user")

#### user Type

`object` ([Platform User](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md))

### workspace

Platform workspace for the workflow execution

`workspace`

* is optional

* Type: `object` ([Platform Workspace](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace")

#### workspace Type

`object` ([Platform Workspace](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md))

### computeEnv

Platform compute environment for the workflow execution

`computeEnv`

* is optional

* Type: `object` ([Platform Compute Environment](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv")

#### computeEnv Type

`object` ([Platform Compute Environment](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md))

### pipeline

Platform pipeline for the workflow execution

`pipeline`

* is optional

* Type: `object` ([Platform Pipeline](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline")

#### pipeline Type

`object` ([Platform Pipeline](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md))

### labels

Platform labels attached to the workflow execution

`labels`

* is optional

* Type: `string[]`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/labels")

#### labels Type

`string[]`

### Additional Properties

Additional properties are allowed and do not have to follow a specific schema
