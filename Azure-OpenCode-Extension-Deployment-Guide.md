# Azure OpenCode Extension Deployment Guide

## Introduction

- Integrate OpenCode AI into Azure DevOps pipelines
- To maintain the highest security and privacy level, install a local GPT OSS LLM and configure the OpenCode to use this model.

This is a high-level deployment diagram of the solution:

<img src="https://github.com/user-attachments/assets/1de19768-b645-4cad-9ddf-f8313219813f" width="50%" height="50%">

The following sections will describe these steps in detail.

These steps are for a MacOS environment, but if you are on MS Windows or Linux, you should find similar commands.

## Install a local LLM with llama.cpp & GPT OSS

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

### Configure llama.cpp with an API key

* Create an API key (any string/secret) and save to a file
* Start the server with these params
`--host 0.0.0.0 --api-key-file <PATH-TO-FILE>`
With this setup, all the requests must use the following HTTP header:
```
Authorization: Bearer <your-api-key>
```
### llama.cpp web UI

After executing the `llama-server`, there is a web UI running at http://localhost:8080

* When the API key is enabled, follow these steps to access the web UI with Chrome:
  * Install the ModHeader extension https://chromewebstore.google.com/detail/modheader-modify-http-hea/idgpnmonknjnojddfkpgkljpfnnfcklj?hl=en
  * Configure the extension:
    * Request Header
    * Request URL filter

  Sample configuration

<img src="https://github.com/user-attachments/assets/49600f87-c135-4e26-ba8e-fbfc4555a0ee" width="30%" height="30%">

## Install and configure OpenCode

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

