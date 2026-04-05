## Introduction

- Integrate OpenCode AI into Azure DevOps pipelines
- To maintain the highest security and privacy level, install a local GPT OSS LLM and configure the OpenCode to use this model.

This is a high-level deployment diagram of the solution:

<img src="https://github.com/user-attachments/assets/1de19768-b645-4cad-9ddf-f8313219813f" width="50%" height="50%">

The following sections will describe these steps in detail.

These steps are for a MacOS environment, but if you are on MS Windows or Linux, you should find similar commands.

## Install llama.cpp & GPT OSS

- [llama.cpp](https://github.com/ggml-org/llama.cpp) is an open-sourced LLM inference. It provides a simple way to interact with famous LLM models like **openai/gpt**, **LLaMA**, **Qwen models**, ...

- The **GPT OSS 20B** model is selected as just an example.

* Install
```
brew install llama.cpp
```

* To run **gpt-oss-20B** locally
```
llama-server -hf ggml-org/gpt-oss-20b-GGUF --n-cpu-moe 12 -c 32768 --jinja --no-mmap
```
**Important**
The above parameters depend on the machine hardware; refer to this for more details
https://github.com/ggml-org/llama.cpp/discussions/15396

### Configure API key

By using an API key, you can authenticate access to your LLM to allow only requests that have the correct key.

* Create an API key (any string/secret) and save to a file
* Start the server with these params
`--host 0.0.0.0 --api-key-file <PATH-TO-FILE>`

With this setup, all the requests must use the following HTTP header:
```
Authorization: Bearer <your-api-key>
```
### Web UI

After executing the `llama-server`, there is a web UI running at http://localhost:8080. This provides a user-friendly way to interact with the model from a browser.

* When the API key is enabled, follow these steps to access the web UI with Chrome:
  * Install the ModHeader extension https://chromewebstore.google.com/detail/modheader-modify-http-hea/idgpnmonknjnojddfkpgkljpfnnfcklj?hl=en
  * Configure the extension:
    * Request Header
    * Request URL filter

  Sample configuration

<img src="https://github.com/user-attachments/assets/49600f87-c135-4e26-ba8e-fbfc4555a0ee" width="30%" height="30%">

## Install OpenCode

[OpenCode](https://opencode.ai/docs/) is an open source AI coding agent. It provides a flexible way to connect with a variety of LLM inference backends, while building on the OpenAI-compatible interface to make integration into your AI solutions more reliable and straightforward.

* Install OpenCode
```
$ brew install anomalyco/tap/opencode
```

* Configure OpenCode (for llama & gpt-oss)
  * Create the config file as follows `~/.config/opencode/opencode.json`
```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "llama.cpp": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "llama-server (local)",
      "options": {
        "baseURL": "http://<SERVER-IP-ADDRESS>:8080/v1"
      },
      "models": {
        "gpt-oss-20B": {
          "name": "GPT OSS 20B (local)"
        }
      }
    }
  }
}
```
  * If you enable an API-KEY in the llama.cpp config, add an `apiKey` into the `options` section as follows
```json
      "options": {
        ...
        "apiKey": "API-KEY-VALUE"
        ...
      },
```

## Setup a local Azure pipeline agent

Refer to [Self-hosted agents](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/agents?view=azure-devops&tabs=yaml%2Cbrowser#install) for details.

Here are the main steps:

### Step 1 - Create a self-hosted agent pool

* Need to be done by a **project Administrator**
* Inside project -> Project Settings -> Agent pools -> Add pool
Select the **Self-Hosted** type

<img src="https://github.com/user-attachments/assets/59e79293-e0d9-4e7d-a065-716cb63daeb2" width="20%" height="20%">

### Step 2 - Create a Personal Access Token (PAT)

* Go to the User Settings menu at the top-right of the Azure portal, select **Personal Access Tokens**

<img src="https://github.com/user-attachments/assets/c4ac171d-deac-4b9d-a25c-8235ca2c9c81" width="20%" height="20%">

* Make sure to grant **Read & Manage** permission for the Agent Pool scope

<img src="https://github.com/user-attachments/assets/b3f5d185-9f94-41c9-b415-fe4a75a71535" width="20%" height="20%">

* Save the generated token as it is only shown once!

### Step 3 - Set up a local machine as an agent

* Inside the project's agent pool view, select the pool created above, then **New agent**
* Download the agent package for your machine
  * On a MAC, execute this command to **clear extended attributes** inside the package
```bash
xattr -c vsts-agent-osx-x64-V.v.v.tar.gz
```
Not doing this will cause multiple permission errors when running the scripts.
* Once unzipped, configure the local machine
```bash
./config.sh
```
Input the requested info to complete the registration.

<img src="https://github.com/user-attachments/assets/9cf97632-2a05-440f-9220-ba23c91d1411" width="20%" height="20%">

* Confirm the agent is shown inside the pool view in **Active** status.
