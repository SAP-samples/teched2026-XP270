# Exercise 11 - Call the Joule Agent via the Agent Gateway

In this exercise you call a Joule agent through the Agent Gateway. The setup in SAP for Me and SAP Cloud Identity Services was **completed in advance on your behalf** — you cannot perform it live in the workshop, but you will **read through** what was configured so you understand the trust chain. You then discover the callable agent via [Agent Resource Discovery (ARD)](https://agenticresourcediscovery.org/) and invoke it with the [Bruno API client](https://www.usebruno.com/).

The sub-steps:
- **11.1 & 11.2** — *read-through*: understand the Agent Gateway Consumer and the SAP Cloud Identity Services OIDC application that were created for you.
- **11.3** — *discover*: use ARD to find which agents are callable and read the identifiers you need.
- **11.4** — *call*: invoke the agent end-to-end in Bruno.

> [!IMPORTANT]
> ***System details and credentials for this exercise 🔐*** <br/><br/>
> The table below shows the systems you will use in this exercise. Refer to [Exercise 00](../ex0/README.md) for the full credentials list.
>
> | System | URL | Credentials |
> | ---- | ---- | ---- |
> | SAP Cloud Identity Services (token endpoint) | https://teched02.accounts.cloud.sap | User `XP270-NNN` (your participant number) + client ID and client secret from `resources.zip` |
> | Agent Gateway | https://eu10.access.sapdas.cloud.sap | Token from the Bruno requests **(1)** and **(2)** |

## Exercise 11.1 - SAP for Me: Creating an Agent Gateway Consumer System

> **Read-through only.** The steps below were already performed in advance for your workshop tenant — you are not expected (and will not have the access) to do them live. Read them to understand how the external agent's identity was established. The full procedure is documented in the official SAP Help tutorial: [Creating an Agent Gateway Consumer System](https://help.sap.com/docs/CROSS_DOMAIN_AGENTS/4d8be6737cf24797bf753cbcc6e2288f/f6f218644e704192b3a9b7af0f5794b4.html).

An Agent Gateway Consumer system in SAP for Me represents the external agent that is integrated with SAP agents through the Agent Gateway. It establishes the agent's identity record and is referenced by all subsequent formation assignments.

### Creating the System

1. Log in to **SAP for Me** with your cloud administrator credentials.

2. Navigate to **Portfolio & Products** > **My Product Packages** > **Joule** > **Customer Landscape** > **Systems**.

![](./images/sap4me-1.jpg)

3. Create a new system of type **Agent Gateway Consumer** with the following settings:

   | Field | Value |
   |---|---|
   | **System Type** | Agent Gateway Consumer |
   | **Resource URL** | leave blank |
   | **JWKS Endpoint URL** | leave blank |
   | **Name** | `XP270-AGW-Consumer` |
   | **Application Identifier** | e.g. `xp270` |

![](./images/sap4me-2.jpg)
![](./images/sap4me-3.jpg)

4. Confirm that the system is created successfully. The system name identifies the third-party client (Agent Gateway Consumer) in all subsequent formations.

![](./images/sap4me-4.jpg)

### Assigning the System to Formations

Three formations must be assigned in order. Each formation produces a configuration that the next depends on — do not create Formation 2 before Formation 1 reaches `READY` state, and do not create Formation 3 before Formation 2 reaches `READY` state.

**Formation 1: Integration with SAP Cloud Identity Services**

1. Navigate to the **Formations** tab.
2. Find the formation of type **Integration with SAP Cloud Identity Services**. Click **Include Systems**.
3. Select your `XP270-AGW-Consumer` system and click **Next Step**.
4. Review the selected system and click **Include**.

> **Result:** A single-tenant OIDC application representing your system is created in SAP Cloud Identity Services, establishing the agent's identity.

![](./images/sap4me-8.jpg)
![](./images/sap4me-9.jpg)
![](./images/sap4me-10.jpg)

**Formation 2: Integration with Agent Gateway for Third Party**

1. Click **Create Formation**.
2. Enter a **Formation Name** (e.g. `Agent Gateway for Third Party`), set **Formation Type** to **Integration with Agent Gateway for Third Party**, and click **Next Step**.
3. Select the **Agent Gateway** system, **SAP Cloud Identity** system and your `XP270-AGW-Consumer` system (System Type: Agent Gateway Consumer) and click **Next Step**.
4. Review and **Create**.

> **Result:** The dependency between the agent's identity and the Agent Gateway is established, enabling your system to call SAP agents through the Agent Gateway.

![](./images/sap4me-5.png)
![](./images/sap4me-6.png)

**Formation 3: Integration with Agent Gateway Consumer**

1. Click **Create Formation**.
2. Enter a **Formation Name** (e.g. `XP270 Agent Gateway Consumer`), set **Formation Type** to **Integration with Agent Gateway Consumer**, and click **Next Step**.
3. Select the **Agent Gateway** system and your `XP270-AGW-Consumer` system (System Type: Agent Gateway Consumer).
4. Select the SAP agents and/or assistants you want your system to be able to invoke.
5. Click **Next Step**, review and **Create**.

> **Result:** Formation 3 is created with the systems included, establishing the allow list of SAP agents your Agent Gateway Consumer is permitted to invoke.

![](./images/sap4me-11.jpg)
![](./images/sap4me-12.jpg)
![](./images/sap4me-13.jpg)
![](./images/sap4me-14.jpg)

## Exercise 11.2 - SAP Cloud Identity Services: Configure the Agent Gateway Consumer

> **Read-through only.** As with 11.1, this configuration was done in advance. The resulting **Client ID** and **Client Secret** are **provided to you** for the workshop — you will not generate them live. Read through to understand where these credentials come from and how the Agent Gateway trusts your Agent Gateway Consumer. Reference documentation: [Configuring Client Credentials-Based Access for Third-Party Agents](https://help.sap.com/docs/CROSS_DOMAIN_AGENTS/4d8be6737cf24797bf753cbcc6e2288f/72cdc81ab3c648268dda8a16ad547453.html?ai=true).

When the Agent Gateway Consumer system was included in the **Integration with SAP Cloud Identity Services** formation, a single-tenant OIDC application named `XP270-AGW-Consumer` was created in SAP Cloud Identity Services. That application carries the client credentials used to obtain tokens.

1. In SAP Cloud Identity Services, the Agent Gateway Consumer application named `XP270-AGW-Consumer` is selected. Under **Client Authentication** → **Secrets**, a secret is added.
![](./images/sci-1.png)

2. The secret is added with the API access settings **Application** and **OpenID**.
![](./images/sci-2.png)

3. The **Client ID** and **Client Secret** are captured here. In the workshop these values are **handed to you** — the secret is only shown once at creation time and cannot be retrieved again afterwards.
![](./images/sci-3.png)

4. Under **Dependencies**, you can see the trust relationship to the **Agent Gateway** (API name: **external**) that was established by Formation 2. This dependency is what allows your application to request a token scoped to the Agent Gateway resource (`urn:sap:identity:application:provider:name:agent-gateway`) during the token exchange — which you will do in Exercise 11.4.

![](./images/sci-4.png)

## Exercise 11.3 - Discover the Agent via ARD

Before you can call an agent, you need to know **which** agents are reachable through the Agent Gateway and **which of them are callable**. The Agent Gateway exposes an **Agent Resource Discovery (ARD)** document for exactly this: a catalogue of the agents behind the gateway, each with its identifier, agent-card URL, and metadata. The ARD document is the high-level overview; the **agent card** of the callable agent then gives you the specific details — including the A2A endpoint you need to invoke it.

You run discovery with the provided Bruno collection, starting from the same OAuth token flow you will reuse to invoke the agent.

1. Open Bruno (discard the welcome screen if it pops up) and open the provided collection from [`exercises/ex11/bruno/`](./bruno/) (if not already imported). 
<br>![](./images/bruno-5.png)
Select the folder [`exercises/ex11/bruno/`](./bruno/)

> **No Bruno installation?** Run the same API calls from [macOS Terminal or Windows PowerShell with curl](./bruno/CURL.md).

Configure the environment variables:
    <br>![](./images/bruno-6.png)
    <br>![](./images/bruno-7.png)

Add or adjust the following entries:
   - `ias_host` — your SAP Cloud Identity Services tenant URL
   - `client_id` and `client_secret` — the credentials handed to you through the password protected zip file
   - `username` and `password` — your SAP Cloud Identity Services user credentials (user `XP270-NNN`)
   - `agent_gateway_host` — your Agent Gateway endpoint

> **Note** Windows shows a "send" button on Bruno to send a request while Mac shows only an arrow.
2. Run **(1) Fetch User Token**-Call. *(1) Fetch User Token* sends a `password` grant to `{{ias_host}}/oauth2/token` and returns a JWT access token.
<br>![](./images/bruno-9.png)

3. Then run **(2) Exchange User Token**. ; *(2) Exchange User Token* performs a JWT bearer grant (`urn:ietf:params:oauth:grant-type:jwt-bearer`) scoped to the Agent Gateway resource. The exchanged token is stored as `agent_gateway_token` and reused by the upcoming requests.
<br>![](./images/bruno-10.png)

4. Run the **(3) Fetch ARD Document** request. It sends a GET to `{{agent_gateway_host}}/v1/.well-known/ard.json` with the exchanged token as a Bearer Token and returns the discovery document.
<br>![](./images/bruno-11.png)

5. Inspect the response. It has the shape:

   ```json
   {
     "specVersion": "1.0",
     "entries": [
       {
         "identifier": "urn:air:sap.com:sap.joule:agent1:v1",
         "displayName": "Joule Agent 1",
         "type": "application/a2a-agent-card+json",
         "url": "https://eu10.access.sapdas.cloud.sap/v1/a2a/sap.joule:agent1:v1/ba8c48c3-c204-4786-a194-e5fefc2abb9a/.well-known/agent-card.json",
         "version": "1.0.0",
         "metadata": {
           "ordId": "sap.joule:agent1:v1",
           "callable": false
         }
       },
       {
         "identifier": "urn:air:sap.com:sap.joule:agent2:v1",
         "displayName": "Joule Agent 2",
         "type": "application/a2a-agent-card+json",
         "url": "https://eu10.access.sapdas.cloud.sap/v1/a2a/sap.joule:agent2:v1/cb4c48c3-c204-3786-a094-a6fefb2ebfff/.well-known/agent-card.json",
         "metadata": {
           "ordId": "sap.joule:agent2:v1",
           "callable": true
         }
       },
       ...
     ]
   }
   ```
    [Agentic Resource Discovery Specification (ARD)](https://agenticresourcediscovery.org/) is an open discovery protocol for agentic resources ([GitHub: ards-project/ard-spec](https://github.com/ards-project/ard-spec)). It allows an AI client to ask: "What is available for this task?" and lets a discovery service answer with matching resources. For how the Agent Gateway exposes these endpoints, see [Discovering SAP Agents Using Agentic Resource Discovery Endpoints](https://help.sap.com/docs/CROSS_DOMAIN_AGENTS/4d8be6737cf24797bf753cbcc6e2288f/418a00aac347473e866cb7987119b9f9.html).

6. Find the entry whose `metadata.callable` is `true` — that is the agent you are allowed to invoke. Note that some entries are **not** callable: `Joule Agent 1` itself has `"callable": false`, while the **Joule Agent 2** is callable (this reflects which agents were included in Formation 3 together with our Agent Gateway Consumer system). As an example, inspect the [Billing Assistant](https://discovery-center.cloud.sap/ai-assistant/c2af7b30-3f8b-4651-b63b-3f193d0dc05d/) where the [Billing Orchestration Agent](https://help.sap.com/docs/AUTONOMOUS_FINANCE_DOMAIN/c4c363ea6a7148dd896991679f786cf6/4eab1b8efe5e4b78b59be7106a0e1460.html) serves as a unified conversational interface to other billing agents via Joule. Based on the nature of your request, the agent delegates billing-related tasks to the responsible agent, like the Billing Creation Agent, the Billing Anomaly Agent, the Billing Adjustment Agent, the Billing Posting Agent or the Error Explanation and Resolution Agent. All the agents can be discovered in the ARD document, the response of the *(3) Fetch ARD Document* request.

To filter the response for the Billing Orchestration Agent, the entry point of the Billing Assistant, use the **"Filter with JSONPath"** option in Bruno.
<br>![](./images/bruno-12.png)

Use `$.entries[?(@.displayName == 'Billing Orchestration Agent')]` to show its entry in the ARD document.
    <br>![](./images/bruno-13.png)

7. From the callable entry, read its agent-card `url` and set the Bruno environment variable **manually**:
   - `joule_agent_agent_card_url` ← the entry's `url` verbatim (the `.../v1/a2a/<ord>/<tenant>/.well-known/agent-card.json` endpoint)

   For example, given the callable entry's `url`:

   ```
   https://eu10.access.sapdas.cloud.sap/v1/a2a/sap.joule:agent2:v1/cb4c48c3-c204-3786-a094-a6fefb2ebfff/.well-known/agent-card.json
   ```

   you set:

   | Variable | Value |
   |---|---|
   | `joule_agent_agent_card_url` | `https://eu10.access.sapdas.cloud.sap/v1/a2a/sap.joule:agent2:v1/cb4c48c3-c204-3786-a094-a6fefb2ebfff/.well-known/agent-card.json` |

      <br>![](./images/bruno-14.png)

8. The ARD document gave you the high-level catalogue. Now fetch the **agent card** to get the specific details of that agent. Run the **(4) Fetch Agent Card** request — it sends a GET to `{{joule_agent_agent_card_url}}` with the exchanged token as a Bearer Token and returns the agent's capability descriptor.
<br>![](./images/bruno-15.png)

9. In the agent-card response, locate the agent's A2A endpoint — the top-level `url` field of the agent card — and set it on the Bruno environment:
   - `joule_agent_a2a_server_url` ← the agent card's `url` field (the JSON-RPC endpoint, e.g. `<agent_gateway_host>/v1/a2a/<ordId>/<tenant>/jsonrpc`)

   This is the endpoint you invoke in Exercise 11.4.
<br>![](./images/bruno-16.png)

### Optional: Discover agents with a technical token

The Bruno collection also has two requests that use a **technical token** instead of a user token. Try them if you have time.

1. Run **(9.1) Fetch Client Credentials (Technical Token)**. It sends a `client_credentials` grant to `{{ias_host}}/oauth2/token` with your `client_id` and `client_secret`, scoped to the Agent Gateway resource (`urn:sap:identity:application:provider:name:agent-gateway`). The token is stored as `ias_technical_token`. You don't need a username or password for this request.

2. Run **(9.2) Fetch ARD Document (Technical Token)**. It sends the same GET to `{{agent_gateway_host}}/v1/.well-known/ard.json` as **(3) Fetch ARD Document**, but with the technical token as the Bearer Token.

3. Compare the response with the one from **(3) Fetch ARD Document**. The technical token identifies only your Agent Gateway Consumer and carries no user context, while the exchanged token from **(2) Exchange User Token** acts on behalf of your user.

> **Note** Use the user-based token from **(2) Exchange User Token** to invoke the agent in Exercise 11.4.

## Exercise 11.4 - Invoke the SAP Agent with Bruno

With `joule_agent_a2a_server_url` read from the agent card in discovery, you now call the agent end-to-end. After completing these steps you will have successfully called the Joule agent through the Agent Gateway using the Agent Gateway Consumer.

1. Make sure the environment variables from Exercise 11.3 are configured, including `joule_agent_a2a_server_url` read from the agent card.

2. If your `agent_gateway_token` has expired, re-run **(1) Fetch User Token** and **(2) Exchange User Token** to refresh it.

3. Run the **(5) Invoke Agent** request. It sends an A2A (Agent-to-Agent Protocol) call as a JSON-RPC 2.0 `message/send` to `{{joule_agent_a2a_server_url}}` with a user message — feel free to change the `text` field to something of your own e.g., `"What can you do for me?"`. Inspect the response and verify the agent replied correctly.
<br>![](./images/bruno-17.png)

> **Note** Since this is an agentic request, the request can take some time (up to 2min)

## Summary

You've now read through the Agent Gateway Consumer setup in SAP for Me and SAP Cloud Identity Services, discovered the callable agent via ARD, and successfully called the Joule agent through the Agent Gateway.

## Next

Return to the 👉 [hands-on workshop overview](../../README.md).
