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
| [runName](#runname)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-run-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/runName")                   |
| [scriptId](#scriptid)               | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptId")                 |
| [scriptFile](#scriptfile)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-file.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptFile")             |
| [scriptName](#scriptname)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptName")             |
| [repository](#repository)           | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/repository")              |
| [commitId](#commitid)               | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commit-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commitId")                 |
| [revision](#revision)               | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/revision")                  |
| [start](#start)                     | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start-time.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/start")                   |
| [commandLine](#commandline)         | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-command-line.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commandLine")           |
| [nextflow](#nextflow)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/nextflow") |
| [projectDir](#projectdir)           | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectDir")       |
| [projectName](#projectname)         | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectName")           |
| [launchDir](#launchdir)             | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launch-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/launchDir")         |
| [outputDir](#outputdir)             | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-output-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/outputDir")         |
| [workDir](#workdir)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-work-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/workDir")             |
| [homeDir](#homedir)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-home-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/homeDir")             |
| [userName](#username)               | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-user-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/userName")                 |
| [profile](#profile)                 | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/profile")                    |
| [sessionId](#sessionid)             | `string`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-session-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/sessionId")               |
| [resume](#resume)                   | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/resume")                      |
| [stubRun](#stubrun)                 | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stub-run.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/stubRun")                   |
| [preview](#preview)                 | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/preview")                    |
| [containerEngine](#containerengine) | `string`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container-engine.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/containerEngine")   |
| [container](#container)             | Multiple  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/container")                |
| [configFiles](#configfiles)         | `array`   | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles")    |
| [manifest](#manifest)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/manifest")                  |
| [wave](#wave)                       | `object`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-wave-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/wave")                 |
| [fusion](#fusion)                   | `object`  | Optional | can be null    | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fusion-metadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/fusion")             |
| [failOnIgnore](#failonignore)       | `boolean` | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fail-on-ignore.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/failOnIgnore")        |
| [platform](#platform)               | `object`  | Optional | cannot be null | [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/platform")                                         |
| Additional Properties               | Any       | Optional | can be null    |                                                                                                                                                                                                                                                                       |

## runName

Mnemonic name of the workflow run

`runName`

* is optional

* Type: `string` ([Run Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-run-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-run-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/runName")

### runName Type

`string` ([Run Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-run-name.md))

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

* Type: `string` ([Script ID](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-id.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptId")

### scriptId Type

`string` ([Script ID](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-id.md))

## scriptFile

Path/URI of the main workflow script

`scriptFile`

* is optional

* Type: `string` ([Script File](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-file.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-file.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptFile")

### scriptFile Type

`string` ([Script File](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-file.md))

## scriptName

File name of the main workflow script

`scriptName`

* is optional

* Type: `string` ([Script Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/scriptName")

### scriptName Type

`string` ([Script Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-script-name.md))

## repository

Workflow project repository URL, or null if run locally

`repository`

* is optional

* Type: `string` ([Repository](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/repository")

### repository Type

`string` ([Repository](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-repository.md))

## commitId

Git commit identifier of the workflow project, or null

`commitId`

* is optional

* Type: `string` ([Commit ID](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commit-id.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commit-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commitId")

### commitId Type

`string` ([Commit ID](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-commit-id.md))

## revision

Git branch or tag of the workflow project, or null

`revision`

* is optional

* Type: `string` ([Revision](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/revision")

### revision Type

`string` ([Revision](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-revision.md))

## start

Timestamp when the workflow run started (ISO 8601 format)

`start`

* is optional

* Type: `string` ([Start Time](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start-time.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start-time.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/start")

### start Type

`string` ([Start Time](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-start-time.md))

### start Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## commandLine

Command line used to launch the workflow run

`commandLine`

* is optional

* Type: `string` ([Command Line](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-command-line.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-command-line.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/commandLine")

### commandLine Type

`string` ([Command Line](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-command-line.md))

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

* Type: `string` ([Project Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-directory.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectDir")

### projectDir Type

`string` ([Project Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-directory.md))

## projectName

Name of the workflow project

`projectName`

* is optional

* Type: `string` ([Project Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/projectName")

### projectName Type

`string` ([Project Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-project-name.md))

## launchDir

Directory where the workflow run was launched

`launchDir`

* is optional

* Type: `string` ([Launch Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launch-directory.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launch-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/launchDir")

### launchDir Type

`string` ([Launch Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-launch-directory.md))

## outputDir

Workflow output directory

`outputDir`

* is optional

* Type: `string` ([Output Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-output-directory.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-output-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/outputDir")

### outputDir Type

`string` ([Output Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-output-directory.md))

## workDir

Directory where tasks temporary files are stored

`workDir`

* is optional

* Type: `string` ([Work Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-work-directory.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-work-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/workDir")

### workDir Type

`string` ([Work Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-work-directory.md))

## homeDir

User home directory

`homeDir`

* is optional

* Type: `string` ([Home Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-home-directory.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-home-directory.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/homeDir")

### homeDir Type

`string` ([Home Directory](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-home-directory.md))

## userName

Name of the user that launched the workflow run

`userName`

* is optional

* Type: `string` ([User Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-user-name.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-user-name.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/userName")

### userName Type

`string` ([User Name](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-user-name.md))

## profile

Used configuration profile(s)

`profile`

* is optional

* Type: `string` ([Profile](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/profile")

### profile Type

`string` ([Profile](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-profile.md))

## sessionId

Unique identifier (UUID) associated with the execution session

`sessionId`

* is optional

* Type: `string` ([Session ID](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-session-id.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-session-id.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/sessionId")

### sessionId Type

`string` ([Session ID](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-session-id.md))

## resume

Whether the run was launched with the resume option

`resume`

* is optional

* Type: `boolean` ([Resume](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/resume")

### resume Type

`boolean` ([Resume](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-resume.md))

## stubRun

Whether the run was launched in stub-run mode

`stubRun`

* is optional

* Type: `boolean` ([Stub Run](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stub-run.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stub-run.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/stubRun")

### stubRun Type

`boolean` ([Stub Run](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-stub-run.md))

## preview

Whether the run was launched in preview mode

`preview`

* is optional

* Type: `boolean` ([Preview](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/preview")

### preview Type

`boolean` ([Preview](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-preview.md))

## containerEngine

Container engine used to execute tasks, or null

`containerEngine`

* is optional

* Type: `string` ([Container Engine](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container-engine.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container-engine.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/containerEngine")

### containerEngine Type

`string` ([Container Engine](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container-engine.md))

## container

Default container image, or a map of process name to container image

`container`

* is optional

* Type: any of the following: `string` or `object` ([Container](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md))

* can be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/container")

### container Type

any of the following: `string` or `object` ([Container](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-container.md))

## configFiles

Configuration files used for the run

`configFiles`

* is optional

* Type: `string[]` ([Configuration File](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files-configuration-file.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles")

### configFiles Type

`string[]` ([Configuration File](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files-configuration-file.md))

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

* Type: `boolean` ([Fail On Ignore](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fail-on-ignore.md))

* cannot be null

* defined in: [Nextflow Lineage Data Model v1beta1](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fail-on-ignore.md "https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/failOnIgnore")

### failOnIgnore Type

`boolean` ([Fail On Ignore](nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-fail-on-ignore.md))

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
