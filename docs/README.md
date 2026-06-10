# README

## Top-level Schemas

* [Nextflow Lineage Data Model v1beta1](./nextflow-lineage-v1beta1-schema.md "JSON Schema for Nextflow lineage data model version v1beta1") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json`

## Other Schemas

### Objects

* [Checksum](./nextflow-lineage-v1beta1-schema-definitions-checksum.md "Models a checksum including the value as well as the algorithm and mode used to compute it") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Checksum`

* [Configuration](./nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-configuration.md "Resolved Configuration") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/config`

* [DataPath](./nextflow-lineage-v1beta1-schema-definitions-datapath.md "Models a data path which includes the path and a checksum to validate the content of the path") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/DataPath`

* [FileOutput](./nextflow-lineage-v1beta1-schema-definitions-fileoutput.md "Model a base class for workflow and task outputs representing real files with metadata") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput`

* [Global Variables](./nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-global-variables.md "Global variables defined in the task run") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/globalVars`

* [Manifest](./nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-manifest.md "Workflow manifest as defined in the configuration") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/manifest`

* [Multiple Workflow Runs](./nextflow-lineage-v1beta1-schema-oneof-multiple-workflow-runs.md "Multiple workflow runs lineage data") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/1`

* [Nextflow Runtime Metadata](./nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-nextflow-runtime-metadata.md "Nextflow runtime information (version, build, language settings)") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/nextflow`

* [Parameter](./nextflow-lineage-v1beta1-schema-definitions-parameter.md "Model Workflow and Task Parameters including input/output channels and environment variables") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Parameter`

* [Platform Compute Environment](./nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-compute-environment.md "Platform compute environment for the workflow execution") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/computeEnv`

* [Platform Pipeline](./nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-pipeline.md "Platform pipeline for the workflow execution") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/pipeline`

* [Platform User](./nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-user.md "Platform user executing the workflow") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/user`

* [Platform Workspace](./nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-workspace.md "Platform workspace for the workflow execution") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/workspace`

* [PlatformMetadata](./nextflow-lineage-v1beta1-schema-definitions-platformmetadata.md "Seqera Platform metadata associated with a workflow execution (introduced in Nextflow 26") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata`

* [Single Serialized Object](./nextflow-lineage-v1beta1-schema-oneof-single-serialized-object.md "Single lineage object (WorkflowRun, TaskRun, FileOutput, etc") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/0`

* [TaskOutput](./nextflow-lineage-v1beta1-schema-definitions-taskoutput.md "Models task results") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput`

* [TaskRun](./nextflow-lineage-v1beta1-schema-definitions-taskrun.md "Models a task execution including code, environment, and execution context") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun`

* [Workflow](./nextflow-lineage-v1beta1-schema-definitions-workflow.md "Models a workflow definition including source code and version control information") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow`

* [WorkflowOutput](./nextflow-lineage-v1beta1-schema-definitions-workflowoutput.md "Models the results of a workflow execution") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput`

* [WorkflowRun](./nextflow-lineage-v1beta1-schema-definitions-workflowrun.md "Models a Workflow Execution including the workflow definition, runtime parameters, and configuration") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun`

* [WorkflowRunMetadata](./nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata.md "Raw metadata describing the workflow execution context, derived from Nextflow's workflow metadata") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata`

### Arrays

* [Binary Entries](./nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-binary-entries.md "Binaries used in the task run") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/binEntries`

* [Configuration Files](./nextflow-lineage-v1beta1-schema-definitions-workflowrunmetadata-properties-configuration-files.md "Configuration files used for the run") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRunMetadata/properties/configFiles`

* [Labels](./nextflow-lineage-v1beta1-schema-definitions-fileoutput-properties-labels.md "Labels attached to the data") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/FileOutput/properties/labels`

* [Platform Labels](./nextflow-lineage-v1beta1-schema-definitions-platformmetadata-properties-platform-labels.md "Platform labels attached to the workflow execution") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/PlatformMetadata/properties/labels`

* [Script Files](./nextflow-lineage-v1beta1-schema-definitions-workflow-properties-script-files.md "List of script files defining a workflow (main script and modules)") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/Workflow/properties/scriptFiles`

* [Task Input Parameters](./nextflow-lineage-v1beta1-schema-definitions-taskrun-properties-task-input-parameters.md "Task run input") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskRun/properties/input`

* [Task Output Labels](./nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-labels.md "Labels attached to the task output") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/labels`

* [Task Output Parameters](./nextflow-lineage-v1beta1-schema-definitions-taskoutput-properties-task-output-parameters.md "Output of the task") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/TaskOutput/properties/output`

* [Workflow Output Parameters](./nextflow-lineage-v1beta1-schema-definitions-workflowoutput-properties-workflow-output-parameters.md "Workflow output") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowOutput/properties/output`

* [Workflow Parameters](./nextflow-lineage-v1beta1-schema-definitions-workflowrun-properties-workflow-parameters.md "Workflow parameters") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/definitions/WorkflowRun/properties/params`

* [Workflow Runs Collection](./nextflow-lineage-v1beta1-schema-oneof-multiple-workflow-runs-properties-workflow-runs-collection.md "Collection of workflow execution instances with their parameters and configurations") – `https://nextflow.io/schemas/lineage/v1beta1/lineage-schema.json#/oneOf/1/properties/workflowRuns`
