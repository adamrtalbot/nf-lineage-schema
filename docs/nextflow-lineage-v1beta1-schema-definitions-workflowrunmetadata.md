# WorkflowRunMetadata Schema

```txt
https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata
```

Raw metadata describing the workflow execution context, derived from Nextflow's workflow metadata. End-of-run properties (completed, duration, exitStatus, errorMessage, errorReport, stats, success) are excluded because the record is written at the start of the run. Additional properties are permitted to accommodate future metadata fields.

| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                   |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [nextflow-lineage-v1beta1-schema.json\*](../out/nextflow-lineage-v1beta1-schema.json "open original schema") |

## WorkflowRunMetadata Type

`object` ([WorkflowRunMetadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata.md))

# WorkflowRunMetadata Properties

| Property                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                            |
| :---------------------------------- | :-------- | :------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [runName](#runname)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-runname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/runName")                    |
| [scriptId](#scriptid)               | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptId")                  |
| [scriptFile](#scriptfile)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptfile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptFile")              |
| [scriptName](#scriptname)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptName")              |
| [repository](#repository)           | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/repository")              |
| [commitId](#commitid)               | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commitId")                  |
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
| [sessionId](#sessionid)             | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/sessionId")                |
| [resume](#resume)                   | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/resume")                      |
| [stubRun](#stubrun)                 | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stubrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/stubRun")                    |
| [preview](#preview)                 | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/preview")                    |
| [containerEngine](#containerengine) | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-containerengine.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/containerEngine")    |
| [container](#container)             | Multiple  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/container")                |
| [configFiles](#configfiles)         | `array`   | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles")    |
| [manifest](#manifest)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/manifest")                  |
| [wave](#wave)                       | `object`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/wave")                 |
| [fusion](#fusion)                   | `object`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/fusion")             |
| [failOnIgnore](#failonignore)       | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-failonignore.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/failOnIgnore")          |
| [platform](#platform)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/platform")                                         |
| Additional Properties               | Any       | Optional | can be null    |                                                                                                                                                                                                                                                                       |

## runName

Mnemonic name of the workflow run

`runName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-runname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/runName")

### runName Type

`string`

### runName Examples

```json
"big_kare"
```

```json
"silly_darwin"
```

## scriptId

Checksum of the main workflow script

`scriptId`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptId")

### scriptId Type

`string`

## scriptFile

Path/URI of the main workflow script

`scriptFile`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptfile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptFile")

### scriptFile Type

`string`

## scriptName

File name of the main workflow script

`scriptName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-scriptname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptName")

### scriptName Type

`string`

## repository

Workflow project repository URL, or null if run locally

`repository`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/repository")

### repository Type

`string`

## commitId

Git commit identifier of the workflow project, or null

`commitId`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commitid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commitId")

### commitId Type

`string`

## revision

Git branch or tag of the workflow project, or null

`revision`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/revision")

### revision Type

`string`

## start

Timestamp when the workflow run started (ISO 8601 format)

`start`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/start")

### start Type

`string`

### start Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## commandLine

Command line used to launch the workflow run

`commandLine`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commandline.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commandLine")

### commandLine Type

`string`

### commandLine Examples

```json
"nextflow run 'https://github.com/nextflow-io/hello' -name big_kare -with-tower -r master"
```

## nextflow

Nextflow runtime information (version, build, language settings)

`nextflow`

* is optional

* Type: `object` ([Nextflow Runtime Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/nextflow")

### nextflow Type

`object` ([Nextflow Runtime Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md))

### nextflow Examples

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

## projectDir

Directory where the workflow project is stored

`projectDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-projectdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectDir")

### projectDir Type

`string`

## projectName

Name of the workflow project

`projectName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-projectname.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectName")

### projectName Type

`string`

## launchDir

Directory where the workflow run was launched

`launchDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launchdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/launchDir")

### launchDir Type

`string`

## outputDir

Workflow output directory

`outputDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-outputdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/outputDir")

### outputDir Type

`string`

## workDir

Directory where tasks temporary files are stored

`workDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-workdir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/workDir")

### workDir Type

`string`

## homeDir

User home directory

`homeDir`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-homedir.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/homeDir")

### homeDir Type

`string`

## userName

Name of the user that launched the workflow run

`userName`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-username.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/userName")

### userName Type

`string`

## profile

Used configuration profile(s)

`profile`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/profile")

### profile Type

`string`

## sessionId

Unique identifier (UUID) associated with the execution session

`sessionId`

* is optional

* Type: `string`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-sessionid.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/sessionId")

### sessionId Type

`string`

## resume

Whether the run was launched with the resume option

`resume`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/resume")

### resume Type

`boolean`

## stubRun

Whether the run was launched in stub-run mode

`stubRun`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stubrun.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/stubRun")

### stubRun Type

`boolean`

## preview

Whether the run was launched in preview mode

`preview`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/preview")

### preview Type

`boolean`

## containerEngine

Container engine used to execute tasks, or null

`containerEngine`

* is optional

* Type: `string`

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-containerengine.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/containerEngine")

### containerEngine Type

`string`

## container

Default container image, or a map of process name to container image

`container`

* is optional

* Type: any of the following: `string` or `object` ([Details](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/container")

### container Type

any of the following: `string` or `object` ([Details](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md))

## configFiles

Configuration files used for the run

`configFiles`

* is optional

* Type: `string[]`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles")

### configFiles Type

`string[]`

## manifest

Workflow manifest as defined in the configuration

`manifest`

* is optional

* Type: `object` ([Manifest](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/manifest")

### manifest Type

`object` ([Manifest](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md))

## wave

Wave container service metadata, when enabled

`wave`

* is optional

* Type: `object` ([Wave Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/wave")

### wave Type

`object` ([Wave Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md))

## fusion

Fusion file system metadata, when enabled

`fusion`

* is optional

* Type: `object` ([Fusion Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/fusion")

### fusion Type

`object` ([Fusion Metadata](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md))

## failOnIgnore

Whether the run fails on ignored errors

`failOnIgnore`

* is optional

* Type: `boolean`

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-failonignore.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/failOnIgnore")

### failOnIgnore Type

`boolean`

## platform

Seqera Platform metadata associated with a workflow execution (introduced in Nextflow 26.04).

`platform`

* is optional

* Type: `object` ([PlatformMetadata](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/platform")

### platform Type

`object` ([PlatformMetadata](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md))

## Additional Properties

Additional properties are allowed and do not have to follow a specific schema
