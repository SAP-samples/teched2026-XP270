# Exercise 04 - Build, Test, Deploy and Operate an agentic solution with Joule Studio

In this exercise, we will create a solution that would consist of an agent and MCP servers that would interact with SAP S/4HANA Cloud Public Edition to retrieve information on products. The solution would then be tested, deployed & monitored. You will also interact with the agent that you created in Joule Work Conversations.

> [!IMPORTANT]
> ***System details and credentials for this exercise 🔐*** <br/><br/>
> The table below shows the system you will use in this exercise. Refer to [Exercise 00](../ex0/README.md) for the full credentials list.
>
> | System | URL | Credentials |
> | ---- | ---- | ---- |
> | Joule Work + Joule Studio | [https://747238487.eu10.sapdas.cloud.sap/new/conversations](https://747238487.eu10.sapdas.cloud.sap/new/conversations) | User `AC391473UXX` (your participant number) |

## Exercise 04.1 Create a solution via Joule Studio

After completing these steps you would have created a solution that consists of an agent and MCP servers that would interact with an SAP S/4HANA Cloud Public Edition system to retrieve information on products.
Generate production-ready agentic solutions based on an approved specification.
Joule Studio helps you create the solution that best meets your requirements.
In this exercise you will create a custom Joule agent as solution.
Agents are AI-powered assistants built in Joule Studio that understand natural language, access SAP data, and execute tasks. They function as intelligent digital assistants that answer questions, perform operations, and provide insights through conversation.

**What Are Agents**

An agent ...

- Understands natural language: You can ask questions or give commands in plain language.
- Accesses SAP systems: Connects to SAP S/4HANA and other systems through MCP (Model Context Protocol) tools via Agent Gateway.
- Uses tools: Performs specific actions (query data, analyze trends, generate insights).
- Makes decisions: Determines which APIs to call based on context.

Communicates with other agents: Discovers and invokes other agents via the A2A (Agent-to-Agent) protocol.

To create an effective agent, you should define a clear intent statement by describing the specific analysis or tasks that the agent should perform, the exact SAP data it requires for access, and the business challenge you are aiming to solve.

1. Log in to [Joule Work](https://747238487.eu10.sapdas.cloud.sap/new/build/) & Navigate to Joule Studio and start to create a new solution.
   <br>
   <br>![](./images/1.JouleStudio.png)

   <br>![](./images/1.JouleStudio1.png)

2. Create a new Solution
    - Name: `Read product information from SAP S/4HANA - AC391473UXX` (*Please make your user unique by appending your assigned number*)
    - Description: `An AI agent that enables Sales Representatives to ask natural language questions about product master data from SAP S/4HANA Cloud Public Edition and receive instant, accurate answers.`
    - Ensure that `"Quick Create"` is `not checked`
    <br>![](./images/2.CreateANewSolution.png)

The Intent step shapes the entire solution that Joule Studio builds for you. A well-defined intent leads to more accurate requirements, better API selections, and a solution that closely matches your actual business needs.
The Intent step consists of AI-driven discovery as well as clarifying questions (disambiguation).

3. Interact with the Joule Studio Agent and clarify questions to provide additional context and information to provide enough context for creation of the intent.

**AI-Driven Discovery**

Joule Studio initiates an AI-driven discovery process:
 
- Reference Business Architecture Mapping via SAP Knowledge Graph: Maps the business challenge to SAP's process hierarchy.
- SAP LeanIX Query: Discovers your SAP landscape (business capabilities, applications, interfaces, IT components, and ongoing initiatives).
- Fit-Gap Analysis and API Discovery via SAP Knowledge Graph: Identifies relevant SAP APIs and evaluates standard assets versus custom development needs.
- SAP Domain Models Consultation: Applies SAP-opinionated architecture patterns and best practices.

**Clarifying Questions (Disambiguation)**

Joule Studio captures and validates your business problem through clarifying questions. These questions help define the solution scope and validate the AI's assumptions about your business challenge.

These questions help Joule Studio understand your specific requirements before it begins building. The questions can appear as multiple-choice check boxes or free-text questions. Select or enter the answers that best match your business context, then select Submit Answer. The goal is to give Joule Studio enough context to propose a good solution. While you answer questions, Joule Studio performs the following AI-driven discovery in the background:

- Discovering your landscape context
- Mapping to SAP's business architecture
- Identifying relevant APIs from the SAP Knowledge Graph
- Performing a fit-gap analysis to determine what requires custom development
- Joule Studio presents the business goals in the chat and asks you to confirm or edit them.
- When discovery is complete, the results appear in the Intent Analysis Summary in the chat.


> Note that the below are examples what the Joule Studio Agent might ask, there might well be other or additional questions and the questions might have varying choices.

  - Which types of product information should Sales Representatives be able to ask about? **Specify**: `Basic Product Details`
      <br>
      <br>![](./images/3.ClarifyingQuestions-1.png)

    - What is the main pain point that drives this need? **Specify**: `Sales reps waste time switching between SAP screens to find the product`
      <br>
      <br>![](./images/4.ClarifyingQuestions-2.png)
    
    - What does success look like? **Specify**: `Reduce time to find product info (from 5 mins to under 30 seconds)`
      <br>
      <br>![](./images/4.ClarifyingQuestions-2.png)

    - Do you have a baseline? **Specify**: `Baseline is 5 mins`

    - What target response time? **Specify**: `Under 30 seconds - within 3 months`

    - Does this look correct? **Specify**: `Confirm`

    - Please review the summary above. Does everything look correct, or would you like to adjust anything before I write the intent document? **Specify**: `Confirm proceed with intent.md`
      <br>
      <br>![](./images/9.ClarifyingQuestions-7.png)

Details on the Intent Refinement with AI-Driven Discovery can be found [here](https://help.sap.com/docs/joule-studio/joule-studio/intent-refinement-with-ai-driven-discovery).

6. Interact with the Joule Studio Agent to create the Product Requirements Document
  
The Requirements step produces a **Product Requirements Document** (PRD) based on validated intent analysis.
A clear set of requirements ensures that the generated solution addresses your actual business needs. This is your opportunity to verify scope, personas, and success criteria before Joule Studio begins technical design.

The Requirements page displays the generated PRD as a structured document with the following:
- Header metadata: Title, Date, Owner, and Solution Category (for example, AI Agent).
- Expandable sections: Each PRD section is collapsible so you can focus on the part you are reviewing.
- Click to edit: A control at the top of the page lets you open the PRD for editing, so you can refine sections directly.

At the end you will get a **product-requirements-document.md** as artifact of this stage. The single output artifact of this step. Contains the complete requirements specification.

  - Would you like to proceed to generating the Product Requirements Document (PRD), which will turn this intent into a detailed set of requirements for building the agent? **Generate Requirements**
      <br>
      <br>![](./images/10.GeneratePRD.png)
      <br>
      <br>![](./images/10.GeneratePRD1.png)

    - Does this PRD plan look correct? Shall I proceed with writing the full document? **Specify**: `Confirm - write PRD`

7. Interact with the Joule Studio Agent to create the Specification that explains how the intent and PRD can be realized 
    - The natural next step is the Specification phase, where the PRD is turned into a detailed, actionable build checklist. Would you like to proceed? **Specify**: `Proceed with Specification`
      <br>
      <br>![](./images/12.CreateSpec.png)

8. Interact with the Joule Studio Agent to build the solution based on the Specification, PRD and Intent

    - You can review and adjust the spec files before building. When ready, say "execute specification/specification.md" to start the implementation. **Specify**: `execute specification/specification.md`
      <br>
      <br>![](./images/13.ExecuteSpec.png)

The **Specification** step translates requirements into an implementation blueprint. While the PRD is the preferred input, the specification can also be generated directly from the intent analysis.

The specification defines exactly how your solution will be built. Reviewing it helps you catch architectural mismatches early, before code generation begins.

The Specification page displays a per-asset specification, with one panel per asset in your solution. For each asset, the page shows a list of expandable steps that cover the work needed to implement that asset. The steps and their content vary by solution type.
A step number next to each asset (for example, equipment-replacement-agent · 10 steps) indicates how many implementation steps the AI generated.
To advance from the Requirements step to the Specification step, type Build specification for this project in the Joule chat.

The specification is generated as a folder structure containing multiple files:

- A master specification (specification.md) covering the solution as a whole
- Guidelines files that the AI follows during code generation: guidelines.md and guidelines-<type>.md (such as guidelines-agent.md).
- A per-asset folder for each asset, containing:
    - The asset's own specification.md with a step-by-step task list
    - An mcp-specs/ directory with JSON schemas for each MCP tool the asset uses
    - An api-specs/ directory (optional): Downloaded OData/REST API spec files used during code generation

Building and assembling the solution with its artifacts might take some time. So maybe get yourself a coffee!


## Exercise 04.2 Observe the artifacts created and explore the tests generated

After completing these steps you will have learned more about the agent and MCP server created and the generated automated tests.
The Testing step validates the solution before production deployment.
Testing ensures your solution works as expected before it reaches production users. Catching issues here avoids disruptions to your business processes later.
Joule Studio runs automated tests against the generated code and reports the results on the Testing page; you can also interact with the running agent on the Solution page to confirm it behaves as expected.
Joule Studio automatically creates tests when it generates a solution. These tests check that tool invocations, response formatting, and error handling all work as expected.
Test results appear in the Testing panel with pass/fail status and run logs. The three categories (Structure / Server / Agent) match what the test runner validates.
If a test fails, use the Joule chat to ask the AI coding agent to fix failing tests, add tests, or adjust agent behavior. Then re-run Test Solution to confirm the fix.
Further details on the **Testing** in Joule Studio can be found [here](https://help.sap.com/docs/joule-studio/joule-studio/testing).

1. Navigate to the Solution Artifacts and Select the agent
    <br>
    <br>![](./images/14.AgentDetails-LLMModel.png) 
    <br>
    <br>![](./images/15.AgentDetails-MCP.png) 

2. Navigate to Solution Artifacts and Select the MCP server
    <br>
    <br>![](./images/16.MCPDetails.png) 

3. Navigate to Testing > Overview
    <br>
    <br>![](./images/17.UnitTests.png) 

4. Navigate to File tree and observe the files created for the solution

## Exercise 04.3 Test your Agent

After completing these steps you will have learned how to test your agent without calling the backend systems

1. Navigate to Preview > Agent
    
2. Interact with your agent with a few questions and observe its response
    - List 5 products
      <br>
      <br>![](./images/18.TestAgent-1.png) 

    - List top 5 products sold last month
      <br>
      <br>![](./images/19.TestAgent-2.png)  

## Exercise 04.4 Deploy your Agent

After completing these steps you will learn how to deploy and understand the status of your solution and artifacts within the solution

1. Interact with the Joule Studio Agent to deploy the solution	
    - When you're ready to deploy, just say "deploy". **Specify**: `deploy`
      <br>
      <br>![](./images/20.DeploySolution.png)  

2. Navigate to Manage > Overview to understand the status of the solution and agent and wait for the deployment to complete
      <br>
      <br>![](./images/21.SolutionStatus.png)  

3. Navigate to Manage > Deployment History to understand the state of the current and past deployments
      <br>
      <br>![](./images/22.DeploymentHistory.png)  

**Deployment might take some time, so you can proceed with the next exercises!**

## Exercise 04.5 Try out your Agent with Joule Studio and Joule Work Conversations

After completing these steps you will learn how to test your agent as an end user. 

1. Ask the instructor to grant you access to try out your agent

2. Log off and log back in with the same user `AC391473UXX` and the password that was provided earlier
      <br>
      <br>![](./images/SignOut.png)
      <br>
      <br>![](./images/SignInAgain.png)       

4. Navigate to Manage > Overview and select Agent > 'Try Now'
      <br>
      <br>![](./images/23.TryOut-AfterDeployment.png)  

5. Interact with your agent with a few questions and observe its response
    - `List 5 products`

    - `List top 5 products sold last month`

3. Navigate to Conversations and interact with your agent using the following prompts and observe its response
    
    > Note: you can get the agent name from the Solution > Manage > Overview

    - Use @product-master-data-agent (agent name) to `List 5 products`

    - Use @product-master-data-agent (agent name) to `List top 5 products sold last month`
      <br>
      <br>![](./images/24.AgentName.png)

## Exercise 04.6 Monitor your Agent

After completing these steps you will learn how your agent is performing in the real world. You can monitor and understand its success rate and get details of each execution.

1. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Monitoring

2. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Traces

3. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Monitoring > Explore a single trace


## Summary

You've now created a solution consisting of an agent and MCP servers. You now understand the different steps for building an agent using Joule Studio, the lifecycle and are in a position to deploy, run and monitor the solution and agent.

## Developing with Joule Studio CLI

As an alternative to develop agents using Joule Studio Web UI, you can also leverage local pro code tooling for the tasks.
As a professional developer, you can build Joule Studio solutions from your local and preferred IDE instead of the web UI. You gain full control over your code, file structure, and CI/CD integration while following the same intent-based development process.

The Pro-Code setup and Pro-Code workflow is described in detail [here](https://help.sap.com/docs/joule-studio/joule-studio/pro-code-setup).
A hands-on exercise in order to explore the pro-code flow is available as GitHub repo [AD263 — Build a Supplier Disruption Response Agent on SAP S/4HANA](https://github.com/SAP-samples/teched2026-AD263)

Continue to - [Exercise 05 - Explore and monitor your agent in Joule Studio](../ex5/README.md)
