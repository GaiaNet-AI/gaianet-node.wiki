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

