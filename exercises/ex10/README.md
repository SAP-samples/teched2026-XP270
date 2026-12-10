# Exercise 10 - Integration with Third-Party Agents

Understanding these environments is the foundation for all subsequent exercises.

## Overview

After completing these steps you will have:

- An overview of the SAP Business AI Platform and the components relevant to this session (the Agent Gateway, SAP Cloud Identity Services, and the already-deployed Joule agent)
- Understood the end-to-end architecture: how a third-party client will eventually call through the Agent Gateway to a Joule agent

> [!IMPORTANT]
> ***System details and credentials for this exercise 🔐*** <br/><br/>
> This exercise needs no system login. You only need the password for `resources.zip`, which your session speakers will give you. Refer to [Exercise 00](../ex0/README.md) for the full credentials list.

## Prerequisites

Make sure the following tools are installed on your machine:

- [Git](https://git-scm.com/downloads), to clone this repository
- [Bruno](https://www.usebruno.com/downloads), the API client used in Exercise 11. If you can't install Bruno, you can run the same calls with curl instead (see [CURL.md](../ex11/bruno/CURL.md)).
- [Visual Studio Code](https://code.visualstudio.com/) or any other text editor

## Clone this Repository

The exercises use Bruno API collections and configuration files from this repository. Clone it to your local machine before proceeding.

1. Open a Terminal or the PowerShell and run:

```bash
git clone https://github.com/SAP-samples/teched2026-XP270.git
cd teched2026-XP270
git switch dsag_ai_days
```

Using following command you can check that you are in the correct branch `dsag_ai_days`

```bash
git branch --show-current
```

<br>![](./images/cmd-1.png)

2. You will point the Bruno API client at this repository's collection in Exercise 11 — so keep the terminal handy.

3. Get your logins and variables

- Open the cloned `teched2026-XP270` (and switch to `dsag_ai_days`-branch ) repository folder (note the location in Terminal) and extract the archive `resources.zip` by right-clicking and selecting `Extract All...`
![](./images/extract-parameters-1.png)
- Continue with `Extract`
![](./images/extract-parameters-2.png)
- You will be prompted for a password, which you get from your session speakers - enter it and click `OK`
![](./images/extract-parameters-3.png)
> [!NOTE]
> On macOS, open Terminal in the repository folder and run `unzip resources.zip` instead. Enter the password when prompted.

- Open the extracted file `dsag-ki.txt`
![](./images/extract-parameters-4.png)
- Choose Visual Studio Code
![](./images/extract-parameters-5.png)
- Here we go - keep this file open throughout the workshop, as you will need it again and again
![](./images/extract-parameters-6.png)

## Explore the Architecture

Before diving into the hands-on steps, familiarize yourself with the reference architectures that describe what you will work with today.

1. Open the **SAP Architecture Center** at [architecture.learning.sap.com](https://architecture.learning.sap.com).

2. Search for and explore the following two reference architectures:
   - **Agentic AI & AI Agents on SAP Business AI Platform** — the foundational architecture for SAP's agent ecosystem
   - **Gemini Enterprise Integration with Joule Agents** — describes how Gemini Enterprise connects to SAP agents through the Agent Gateway

3. As you read, look for the components you will encounter in the exercises ahead: the Agent Gateway, Joule Agents out of the Autonomous Enterprise and Gemini Enterprise.

<details>
<summary>Solution — SAP Architecture Center links</summary>

- [Agentic AI & AI Agents on SAP Business AI Platform](https://architecture.learning.sap.com/docs/ref-arch/98efa0)
- [Integrating Joule Agents into Your Ecosystem - Gemini Enterprise Integration with Joule Agents](https://architecture.learning.sap.com/docs/ref-arch/c9a3f8)

</details>

## Summary

You now have a clear picture of the end-to-end architecture and the key components you will work with.

Continue to - [Exercise 11 - Call the Joule Agent via the Agent Gateway](../ex11/README.md)
