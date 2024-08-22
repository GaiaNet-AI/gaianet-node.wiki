# August 22, 2024

## Gaianet Node

1. **Released Node version 0.3.2**
* Solved the CORS problem

2. New llama-api-server and rag-api-server
* New CLI options: `--threads` , `--grammar` , and `--json-schema`

3. Server Assistant
*push the node info to the frpc (lightweight & extensible)

### Integration with Stockbot
Description: Stockbot is a lightning fast AI Chatbot that responds with live interactive stock charts, financials, news, screeners, and more.
*How to Use:[[ https://docs.gaianet.ai/user-guide/apps/codegpt](https://docs.gaianet.ai/user-guide/apps/codegpt)](https://docs.gaianet.ai/user-guide/apps/stockbot/)


### Integration with CodeGPT
* Description: A vs code extension to help developers write code
* How to Use:[ https://docs.gaianet.ai/user-guide/apps/codegpt](https://docs.gaianet.ai/user-guide/apps/codegpt)

### Integration with Prompt Engineer toolkit 
* Description: A tool to test the performance of LLM
* How to Use:[ https://prompt-engineering-toolkit-rho.vercel.app/](https://prompt-engineering-toolkit-rho.vercel.app/)

### Create knowledge embeddings for Dave Krugman
* Description: build a digital agent for Dave Krugman.
* How to Use:[ https://dave.gaianet.network/?aia=38f84520bde99d0f](https://dave.gaianet.network/?aia=38f84520bde99d0f)


## GaiaNet Portal
* Finished several components of  the new website
* Developed Telegram MiniApp for Gaia Agents**


## Feedback/Q&A


# August 8, 2024
## Gaianet Node

> What we have done
1. Released Node version 2.5
* Upgrade the llama.cpp version to b 3463
* Fix the illegal instruction error (Addressing this critical issue enhances the node's reliability and prevents unexpected crashes, providing a smoother user experience)
* Important note: there was a conflict between the llama.cpp and the phi-3 models
* Release note: https://github.com/GaiaNet-AI/gaianet-node/releases
* By incorporating the latest version of llama.cpp, the foundation of many LLMs, Gaianet benefits from enhanced performance, bug fixes, and potential new features offered by the updated library, directly improving the quality of AI interactions

2. New LLM support
* Gemma-2-2b-it: https://huggingface.co/gaianet/gemma-2-2b-it-GGUF
* Mistral-Large-Instruct: https://huggingface.co/gaianet/Mistral-Large-Instruct-2407-GGUF
* Expanding the range of available LLMs empowers users with more diverse language model options

3. Integration with Llamatutor and Llama Coder
* https://docs.gaianet.ai/user-guide/apps/llamatutor
* Try it online: https://llamatutor.gaianet.ai/ and https://llamacoder.gaianet.ai/
* This integration simplifies the training process for users, accelerating development cycles and fostering experimentation with different AI models

4. Support creating embeddings from a CSV file.
* https://docs.gaianet.ai/creator-guide/knowledge/csv
* Allowing users to leverage their structured data, Gaianet becomes a more versatile platform, enabling the creation of highly customized AI applications tailored to specific use cases

5. Update the public nodes
* https://docs.gaianet.ai/user-guide/nodes/
* Ensuring public nodes are up-to-date with the latest version guarantees users access to the most advanced features and security enhancements

## GaiaNet Portal 
(https://www.gaianet.ai/chat)
> What we have done
* When creating a new conversation, do not retrieve information from the Node API to speed up the creation process.
* When deleting a conversation, clear the corresponding chat history.
* When the LLM response is incomplete, users are prevented from switching nodes.
* When a user has not created a new conversation, add a "New Chat" button on the guide page to make creating a new session easier.

## Feedback
- introduce GUI for faster adoption, choose the base model, add domain specific app, move into a stage
- next steps: create bounty for this GUI request, take Docker example, if core (Nov timeline), work with Cookbook.dev faster, more seamless GTM. 

https://console.akash.network/
The “one click deploy” is important, and it’s what made Heroku popular. Akash was very difficult to deploy via CLI, and once there was a UI it was much easier and more popular.

The “one click deploy” is important, and it’s what made Heroku popular. Switching from CLI to UI will increase the number of node runners.

- discuss with Dabl Club on Core Eng IRL meetup


# July 9, 2024

## GaiaNet Node

1. Add a new CLI option –upgrade
https://github.com/GaiaNet-AI/gaianet-node/pull/82
1. Allow user to customize the chat_batch-size and embedding_batch_size
https://github.com/GaiaNet-AI/gaianet-node/pull/79
1. Upgrade the underlying llama.cpp to 3295
    - The gaianet installer will download the new version automatically
1. Support Google’s gemma-2-9b and gemma-2-27b
 https://github.com/GaiaNet-AI/node-configs/tree/main/gemma-2-9b-it
1. Optimize the integration with Llamaindex
https://github.com/GaiaNet-AI/docs/pull/15
1. Integration with Groqbook — Generate an entire book with GaiaNet
https://docs.gaianet.ai/user-guide/apps/llamaedgebook
1. Integration with Obsidian Local GPT
https://docs.gaianet.ai/user-guide/apps/obsidian
1. Integration with GPTPDF
https://docs.gaianet.ai/creator-guide/knowledge/pdf#tool-2-gptpdf
1. Integration with Translation agent
https://docs.gaianet.ai/tutorial/translator-agent

### Architecture
API Proxy vs Data Aggregator


## GaiNet Domain
- Adding load balancer for Gaianet domain

## GaiaNet Portal
- Improve classification of model store


## Developer events
- Abtribum meetup in India


# June 27, 2024
## GaiaNet Node

What we have done:

Important notice: Please use the following command line to install gaianet node.

``` curl -sSfL 'https://github.com/GaiaNet-AI/gaianet-node/releases/latest/download/install.sh' | bash``` 

1. Add Docker support: https://github.com/GaiaNet-AI/gaianet-node/pull/66
2. Sync config.json to config_pub.json at gaianet start : https://github.com/GaiaNet-AI/gaianet-node/pull/73
3. Improve the CI workflow: https://github.com/GaiaNet-AI/gaianet-node/pull/72
4. Release version 0.1.0 and 0.1.1: 
- https://github.com/GaiaNet-AI/gaianet-- node/releases/tag/0.1.1
- https://github.com/GaiaNet-AI/gaianet-node/releases/tag/0.1.0
5. Update the uninstall.sh script: https://github.com/GaiaNet-AI/gaianet-node/releases/tag/0.1.1

## GaiaNet Domain
1. Working on the load balancer in domains

## GaiaNet Portal
1. Add new types of the agent: codestral and chemistry
2. When you chat with a node, permissioned access (wallet access/aa)
3. Improve the chatbot UI
4. Improve the node provider list
5. Improve the model store

## Asks:
- If you have some problems, create a GitHub Issues
- Collaborate on zkML research
- Ambassador Program

## Q&A: 

---

# June 13, 2024

## Gaianet Node

What we have done:

* Integration with **Dify**: you can now orchestrate your LLM apps
    * https://docs.gaianet.ai/user-guide/apps/dify
* Integration with **Anything LLM**: devs can now run a docker app and configure
    * https://docs.gaianet.ai/user-guide/apps/anything_llm
* Integration with **LobeChat**: custombizable chatbot UI with backend LLM API
    * https://docs.gaianet.ai/user-guide/apps/lobechat
    * automatically fetch LLMs
* Integration with **Open WebUI**:
    * https://docs.gaianet.ai/user-guide/apps/openwebui
    * a self-hosted WebUI, using any GaiaNet node as the backend LLM API
    * allows you to use your own or community GaiaNet nodes in any application built on Open WebUI

Ongoing
* Log improvement: https://github.com/GaiaNet-AI/gaianet-node/pull/63
* Add Docker support: https://github.com/GaiaNet-AI/gaianet-node/pull/66
* Add optional chat_name and embedding name: https://github.com/GaiaNet-AI/gaianet-node/pull/68
* Add uninstaller script: https://github.com/GaiaNet-AI/gaianet-node/pull/69



Tools
* Generate your database vector with one click https://tools.gaianet.xyz/



## GaiNet Domain

* Working on the load balancer in domains 

## GaiaNet Portal
* Bind your node with your Metamask account / 0x wallet
* Agent store page https://www.gaianet.ai/agents


## Asks:
* Add more language versions for the repo README
* If you like our work, give us a star https://github.com/GaiaNet-AI/gaianet-node
* If you have some problems, create a GitHub Issues
*  More tools to generate vector collections from documents (eg using LangChain or LlamaIndex)
* Use cases for model finetuning and knowledge base
* If we are going to build a node that understands on-chain TX data, we need examples

## Q&A:

