# Apr 30, 2025

## 1. Network Development

**Completed Features: **

1. Fixed the login problem
2. Chatbot UI improvements to support models with `thinking` ability.
3. Feature to allow domain operators to adjust the LLM requirements

## 2. Node

**Completed Features: **

1. Pre-released **GaiaNet-Node v0.5.0**
    - Add gaia-nexus to make the LLM API server async
    - Upgrade to a new version of llama-api-server.wasm
    - Remove `rag-api-server`
    - Remove `server-assistant`
2. Released **GaiaNet-Node v0.4.27**
    - Support for llama-4 tool calls
    - Improve the reliability of handling the concurrent requests
3. Released **GaiaNet-Node v0.4.26**
    - Support [[Llama-4](https://huggingface.co/second-state/Llama-4-Scout-17B-16E-Instruct-GGUF)](https://huggingface.co/second-state/Llama-4-Scout-17B-16E-Instruct-GGUF) (text-only)
    - Fix the generation mixing issue when handling multiple requests
    - upgrade `ggml plugin b5074`
4. Support for new models
   1. https://huggingface.co/gaianet/Llama-4-Scout-17B-16E-Instruct-GGUF
   2. https://huggingface.co/collections/gaianet/qwen3-68119646494dfe83a14c15e7
   3. https://huggingface.co/gaianet/Tessa-T1-14B-GGUF
   4. https://huggingface.co/gaianet/Mistral-Small-3.1-24B-Instruct-2503-GGUF
   5. https://huggingface.co/gaianet/Llama-4-Scout-17B-16E-Instruct-GGUF
5. A initial demo of MCP server with Gaia
    - https://github.com/apepkuss/mcp-examples/releases/tag/0.1.0
6. Test upgrading node version seamlessly

**Ongoing Features**:

1. Support keyword search



---
# Feb 20, 2025

## 1. Network Development

**Completed Features**:

1. Change the way to join a domain
2. Rebuild the landing page
3. Force using Developer API key to access developer domain

## 2. Node

**Feature completed:**

1. New release **GaiaNet-Node v0.4.19**
    - Upgrade to `server-assistant v0.4.2`
    - fix bugs in the `rag-apiserver.wasm`
    - Add `--include-usage` CLI option. Note that the `include_usage` param in requests has higher priority than the `--include-usage` CLI option.
2. Update the local chatbot UI to support deepseek’s think function.
3. Convert new models
    1. https://huggingface.co/gaianet/Llama-3.2-3B-Instruct-Uncensored-GGUF
4. Update the existing new models
    1. https://huggingface.co/gaianet/Meta-Llama-3.1-8B-Instruct-GGUF
    2. https://huggingface.co/gaianet/Llama-3.2-1B-Instruct-GGUF
    3. https://huggingface.co/gaianet/Llama-3.2-3B-Instruct-GGUF

**Ongoing Features**:

1. Testing: Support ARM 64 platform
2. Recruiting native Windows support

## Agent:

1. Agent
https://agent.drpepe.ai/

Built with Eliza, Decentralized by Gaia

2. 

**Ongoing Features**:

1. Allow domain to change the required LLM

# Feb 6, 2025

## 1. Network Development
1. Support the latest LLMs on gaia nodes on the continuous basis
- DeepSeek-R1, locally in 10 mins 
> - https://www.npmjs.com/package/gaia-deploy
> - https://huggingface.co/gaianet/DeepSeek-R1-Distill-Llama-8B-GGUF
> - https://x.com/HarishKotra/status/1882403316640161855

**Completed Features**:

1. Better error message when the gaiaCredit is not enough
    1. Make it easier for user to understand
2. Better instruction when buying a Gaia domain name 
    - Recommend users to buy Gaia Domain Package instead of a single domain name
3.  Add clear instruction to instruct users to launch their domain
    - Remind users to launch the domain after buying successfully..
4. Add clear instruction to instruct users to join a domain when connected node successfully
    - Remind users to join a Gaia domain after bought successfully.
5. Add a new task: launch a Gaia Domain
    - Simple message inbox
    - Add a notification system to the website, allowing operators to publish various types of system notifications to all users, such as version upgrades, new feature releases, and events, etc. Support configuration of message title, content, and click-to-jump links.

## 2. Agents
Agents with on-chain rails: https://x.com/sydneylai/status/1887584340013699423

1. Launch tokens for your agents
- https://github.com/harishkotra/gaia-meme-coin-generator
2. Agent Store
    - Supports user Domain joining
    - Direct Chat Bot interaction with Domain
    - Domain API interaction support
3. Agent Classification
    - Configurable Domain types in operations backend
    - Multiple layout style support
4. Backend Configuration
    - Added Domain support in Agent backend

# Jan 23, 2025

# 1. Network Development

**Completed Features**:

1. API KEY [[API PREFERENCE]](https://docs.gaianet.ai/getting-started/api-reference/) [[GET YOUR API KEY]](https://docs.gaianet.ai/getting-started/authentication/)
    - Users can create their own API key on the settings page and name it accordingly.
    - The domain can recognize whether the API key exists, but it does not perform request interception.
    - Update the documentation and website regarding API call examples, adding examples of how to use API keys.
    - Prepare a system notification to remind users to use API keys when making API calls, to be sent out after the system goes live.
2. Free API credits for developer
    - We provide a feature for developers to apply for free credits, which allows them to access specific domains offered by Gaia. Note that once a free developer account is created, it will not be eligible to participate in community reward activities, and the generated throughputs will not be counted towards scoring points. If developers want to participate in community reward activities, they need to register a new wallet account.

3. 3. Gaia Domain for developer API request. 
    - After applying for free credits, the developer can only access the Gaia Domain through API and cannot earn score rewards from their free API credits usage.

```
https://rustcoder.gaia.domains/v1
https://llama3b.gaia.domains/v1
https://qwen72b.gaia.domains/v1
https://qwen7b.gaia.domains/v1
```

4. Chat UI Improvements
    - Move Domain selection to the right side of the Chat UI, display selected domain on the left. Adjust button layout for a better user interaction experience.

5. Notification
    - Simple message inbox
    - Add a notification system to the website, allowing operators to publish various types of system notifications to all users, such as version upgrades, new feature releases, and events, etc. Support configuration of message title, content, and click-to-jump links.

6. 20+ LLM Libraries supported
Reorganize the LLM Library's structure to support users selecting LLMs based on model brand, parameter size, and vectorization version, and display Domain grouping for different versions of LLMs used.
* 1. https://huggingface.co/gaianet/Sky-T1-32B-Preview-GGUF
* 2. https://huggingface.co/gaianet/Phi-3.5-MoE-instruct-GGUF
* 3. https://huggingface.co/gaianet/phi-4-GGUF

# 1.2 Node
Feature completed:

1. Released v0.4.15
    1. Upgrade to `server-assistant v0.3.5`: https://github.com/GaiaNet-AI/server-assistant/releases/tag/0.3.5
        - Provide system information, including CPU, GPU, RAM and OS, in `server_info` ( Fixes [[#144](https://github.com/GaiaNet-AI/gaianet-node/issues/144)](https://github.com/GaiaNet-AI/gaianet-node/issues/144) )
    2. Update the value of `domain` field in `config.json` from `us.gaianet.network` to `gaia.domains`
    3. upgrade the llama.cpp plugin version to 4273
2. Release llama-api-server 0.16.0
    1. Refactor llama-api-server and rag-api-server to adapt to breaking changes in llama.cpp
    2. Support new models: Phi-4, DeepSeek-V3, Qwen2-VL, Falcon3-7B-instruct, Falcon3-10B-Instruct, and Megrez-3b-intruct
    3. Add the `--split-mode` CLI option
    4. Waiting for v0.4.16 release
3. Under testing: support Qwen-VL

# 1.3 Agent

1. Chat UI [[link1]](https://www.gaianet.ai/chat)
    - Supports user selection of Domain and Node for interaction
    - Maintains compatibility with non-Domain nodes during the transition period
2. Agent Store
    - Supports user Domain joining
    - Direct Chat Bot interaction with Domain
    - Domain API interaction support
3. Agent Classification
    - Configurable Domain types in operations backend
    - Multiple layout style support
4. Backend Configuration
    - Added Domain support in Agent backend
5. Usage Statistics
    - Added chat usage statistics and feature toggles
    - Prepared for future billing implementation with real-time balance checking

# Jan 9, 2025 - H1 2025 Engineering Roadmap

# Network Development 
### 1. EigenLayer AVS integration
* Monitor uptime and availability of node network
* Currently 150B+ in throughput processed 
* https://www.gaianet.ai/network-map
* Verifiable and provable uptime metrics
* Immediate penalties for node downtime/misbehavior
* Improve reliability
### 2. Migration to full EigenLayer slashing mechanism
* EigenLayer slashing is the security mechanism

# Portal Development
### 1. AI agent launchpad
* Partnering with MotherDAO on agent launches. Season 0 has begun
* MotherDAO and Gaia devs have built out 3 AI agents to fully run an autonomous hackathon. The grants agent paid out 43K USDC. Additionally 3 more are being built
* 2 week sprint, Treasury Manager Agent and Community Manager Agent still needed
### 3. Eliza Integration
* In collaboration with Collabland, Lit Protocol, Ai16z, Gaia
* https://github.com/collabland/AI-Agent-Starter-Kit
### 4. Network/ProtocolAgent store: 
* domains joining, agent interacting with domains, Domain API interaction support
* Supports user Domain joining
* Direct agent app interaction with Domain
* Domain API interaction support
* Network/ProtocolAgent store: domains joining, agent interacting with domains, Domain API interaction support
### 5. Node feature complete and new models supported
* Enhance RAG functionality and support for new models
* Gaia can now support 20+ models, not all published on the Gaia [website](https://www.gaianet.ai/llm-library)
* Why does it matter? Task-Specific Performance, Cost and Resource Efficiency, Customization and Control
#### Additional 
* https://huggingface.co/gaianet/Falcon3-3B-Instruct-GGUF/ 
* https://huggingface.co/gaianet/Falcon3-1B-Instruct-GGUF 
* https://huggingface.co/gaianet/Megrez-3B-Instruct-GGUF
* https://huggingface.co/gaianet/Falcon3-7B-Instruct-GGUF
* https://huggingface.co/gaianet/Falcon3-10B-Instruct-GGUF
* https://huggingface.co/gaianet/Llama-3_1-Nemotron-51B-Instruct-GGUF
* https://huggingface.co/gaianet/OuteTTS-0.2-500M-GGUF
### 6. AI agent Marketplaces
* Data marketplace (Vana)
* No-code GUIs






# Oct 10, 2024

## Gaia Node
Current: 140K nodes
Last week, Nodes: 87,724 to 120,141 (37%)

1. Gaia node released v0.4.6
    * Description:
        * Use Llama-3.2-3b as the default node
        * Nodes can now join a domain by modifying its confi settings
        * Optimize the default config.json
            * Moved the entries around so that they can be roughly divided into 4 sections: Node information, Chat LLM, Embedding model, and RAG Knowledge base
            * Reduced the chat model context size so that it can run on small devices
            * Used correct context size for the embedding model
            * Remove calls to finish_single in ```compute_stream``` func for llama-api-server.wasm and rag-api-server.wasm
                * performance optimization (memory management)
                * scale/efficiency
                * handling AI computation streams
    * How to Use: Download the v0.4.6 version


### Node apps
* CMS tool monitors the status of nodes within the online node list
    * Nodes with a 404 status will be removed from the Node List in the Chat UI, and high-quality nodes will be prioritized and listed at the top for user access
    * Video translation to showcase LLM capabilities [[Dub your video into various languages]](https://video-translator.gaianet.ai/)
    * Mantle agent
Description: Mantle is a layer 2 project.
How to use: https://www.gaianet.ai/chat?subdomain=mantle.us.gaianet.network

## Gaia Portal

1. GDN White List Phase Launch
    * **Description:** The GDN sales event has officially commenced, enabling users to directly search for and acquire domain names or purchase packages for redemption.
        * [GDN](https://www.gaianet.ai/gaia-domain-name) sales begun
            * 607 holders
            * 76% minted

    * **How to Use:**
        * To participate, navigate to the event page at https://www.gaianet.ai/gaia-domain-name and search for "Gaia Domain Name". Enter the activation code to complete your purchase.
        * Alternatively, access the event page at https://www.gaianet.ai/gaia-domain-name, select a package, and enter the activation code to finalize your purchase.
        * Following a successful transaction, you can access the list of purchased domain names by navigating to the "Assets-Gaia Domain Name" option within the login menu.
        * Additionally, you can view records of individual name orders and package orders by accessing the "Assets-Order History" option within the login menu.
        * The GDN homepage provides real-time statistics on the number of minted domain names, available discounts, and owner demographics.
* **Enhanced Throughputs Display in Assets**
    * Description: The cumulative Throughputs indicator in Assets will now display a more comprehensive set of usage data for users who have not logged into the portal, providing a more detailed understanding of their activity.
* **Agent Category Launch**
    * Description: Support for backend expansion of category quantity and corresponding agent addition


# Week of Sept 5th
We have rebranded to Gaia!  Check out [this tweet](https://twitter.com/Gaianet_AI/status/1828417215625928765) for more information!

## Gaia Node
1. Initial support for web search
Description: allow gaia node to search web content
* How to Use:  Waiting for the new version
2. Pre-Release Gaia node version 0.4.0
Description:Migrate to WasmEdge 0.1.4.0
* Add Server Assistant component
* fix the bug: The regular expression does not fully match the output of the tool-call
* Add **BreezeInstructPrompt** to support the Breeze-7B-Instruct-v1_0-GGUF model.
* How to Use:  **curl -sSfL** '<https://github.com/GaiaNet-AI/gaianet-node/releases/download/0.4.0/install.sh>' | bash

3. Improve Cryptobot to support web search
* Description: Cryptobot is a lightning-fast AI Chatbot that responds with live interactive stock charts, financials, news, screeners, and more. When the tool can’t return results, the cryptobot will search content on the web.
How to Use:[ https://cryptobot-on-gaia.pages.dev/](https://cryptobot-on-gaia.pages.dev/)
Developer docs: https://github.com/JYC0413/cryptobot-on-gaia

4. Integration with Agent Zero
* Description: Agent Zero is a general purpose AI agent application. You can simply ask it to accomplish tasks on the command line. It is designed to be dynamic, organically growing, and learning as users use it.
How to Use:[ https://docs.gaianet.ai/user-guide/apps/agent-zero](https://docs.gaianet.ai/user-guide/apps/agent-zero)

5. Integration with Cursor
* Description: Cursor is an AI-powered code editor / IDE. Using LLMs to generate and review code, Cursor is an alternative to the very popular GitHub Copilot.
How to Use:[ https://docs.gaianet.ai/user-guide/apps/cursor](https://docs.gaianet.ai/user-guide/apps/cursor)

6. Build an agent for GaryVee
Description: Build a digital agent for GaryVee.
How to Use:[ https://gary.gaianet.network](https://gary.gaianet.network/)

**New LLM models**
* https://huggingface.co/gaianet/Llama-3-Taiwan-70B-Instruct-GGUF
* https://huggingface.co/gaianet/Llama-3-Taiwan-70B-Instruct-GGUF
* https://huggingface.co/gaianet/Breeze-7B-Instruct-v1_0-GGUF
* xLAM-7b-fc-r-GGUF:[ https://huggingface.co/gaianet/xLAM-7b-fc-r-GGUF](https://huggingface.co/gaianet/xLAM-7b-fc-r-GGUF)
* xLAM-8*7b-r-GGUF:[ https://huggingface.co/gaianet/xLAM-8x7b-r-GGUF](https://huggingface.co/gaianet/xLAM-8x7b-r-GGUF)
* xLAM-8*22b-r-GGUF:[ https://huggingface.co/gaianet/xLAM-8x22b-r-GGUF](https://huggingface.co/gaianet/xLAM-8x22b-r-GGUF)
* xLAM-1b-fc-r-GGUF:[ https://huggingface.co/gaianet/xLAM-1b-fc-r-GGUF/](https://huggingface.co/gaianet/xLAM-1b-fc-r-GGUF/)


## Gaia Portal
What we have done
A brand new website has been launched! 
1. Optimized Video Loading Time on Homepage
1. Revised Footer and Menu Text
1. Removed Link to Network Map
1. Modified Welcome Page Text in Chat UI
1. Corrected Logo for Trending Agent
1. Resolved Missing Information in Node Info after Node Binding
1. Fixed Font Display Error in Node List after Node Binding
1. Resolved Bug in Email Subscription Function
1. Modified Response after Successful Email Subscription
1. Displayed 404 Page when Clicking on Grant Program Link in Footer
1. Removed Bug Bounty from Grant Program
1. Revised Search Box Prompt Text in LLM Library Section
1. Fixed Endpoint Display Error in API Tutorial of Chat UI

## Feedback/Q&A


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
1. Alaa - Danielle
Do you think it would be useful for LLM libraries to include recommended GPU/hardware specs for running models smoothly? Additionally, should there be a classification of modalities (e.g., text, audio, code, images, multimodal) to help users understand the model's capabilities?
2. 33Audits & dOrg, smart contracts (Carlos)
3. Gui - follow-up on RLY integration mobile vs web, team vs solo
4. Gui - needs the new updated GUI for chatbot experience (old one is gone, new brand)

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

