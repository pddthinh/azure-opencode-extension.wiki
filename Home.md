Refer to the [Deployment Guide](https://github.com/pddthinh/azure-opencode-extension/wiki/Azure-OpenCode-Extension-Deployment-Guide) for detailed instructions.

Once deployed into an organization, the OpenCode pipeline extension can be integrated as follows:

### Create a pipeline config

An example `azure_pipelines.yml` file to use the extension

```yml
trigger:
  branches:
    exclude:
      - '*'

pr:
  branches:
    include:
      - '*'

stages:
- stage: CodeReview
  displayName: 'Code Review'
  # Refer: https://stackoverflow.com/a/62692683/4234055
  pool:
    name: '<YOUR-POOL-NAME>'
    demands:
      - Agent.Name -equals <YOUR-AGENT-NAME>
  jobs:
    - job: CodeReview
    steps:
      - task: OpenCodePrRewiew@1
      inputs:
        ocProvider: 'llama-cpp-Thinh-Local'
        ocModel: 'ms-phi3-mini'
        ocAgent: 'local-assistant'
        ocPrompt: 'Hi'
```

In which:
* The `pool` section specifies the job to be executed on the exact pool and agent.
* The `task` section requests to use the custom `OpenCodePrReview` extension with some input arguments

### Demo

Here are some screenshots of the pipeline log and PR comment (a response from the LLM)

<img src="https://github.com/user-attachments/assets/fdc76612-15a9-418e-a9b1-bfd92ae23b8c" width="50%" height="50%"><br>
<img src="https://github.com/user-attachments/assets/25f4d786-c8dc-4e51-99b7-0742058e71fe" width="50%" height="50%">


