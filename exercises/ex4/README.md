# Exercise 04 - Build, Test, Deploy and Operate an agentic solution with Joule Studio

In this exercise, we will create a solution that would comprise of an agent and mcp servers that would interact with SAP S/4HANA Public Cloud to retrieve information on products. The solution would then be tested, deployed & monitored. You will also interact with the agent that you created in Joule Work Conversations.

## Exercise 04.1 Create a solution via Joule Studio

After completing these steps you would have created a solution that comprise of an agent and mcp servers that would interact with a SAP S/4HANA Public Cloud system to retrieve information on products.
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

1. Log-in to [Joule Work](https://747238487.eu10.sapdas.cloud.sap/new/build/) & Navigate to Joule Studio and start to create a new solution.
   <br>
   <br>![](./images/1.JouleStudio.png)

   <br>![](./images/1.JouleStudio1.png)

2. Create a new Solution
    - Name: `Read product information from SAP S/4HANA - AC391473UXX` (*Please make your user unique by appending your assigned number*)
    - Description: `An AI agent that enables Sales Representatives to ask natural language questions about product master data from SAP S/4HANA Public Cloud Edition and receive instant, accurate answers.`
    - Ensure that `"Quick Create"` is `not checked`
    <br>![](./images/2.CreateANewSolution.png)

The Intent step shapes the entire solution that Joule Studio builds for you. A well-defined intent leads to more accurate requirements, better API selections, and a solution that closely matches your actual business needs.
The Intent step consists of AI-driven discovery as well as clarifying questions (disambiguation).

3. Interact with the Joule Studio Web Agent and clarify questions to provide additional context and information to provide enough context for creation of the intent.

   > Note that the below are examples what the Joule Studio Web Agent might ask, there might well be other or additional questions and the questions might have varying choices.

    - Which types of product information should Sales Representatives be able to ask about? **Specify**: `Basic Product Details`
      <br>
      <br>![](./images/3.ClarifyingQuestions-1.png)

    - What is the main pain point that drives this need? **Specify**: `Sales reps waste time switching between SAP screens to find the product`
      <br>
      <br>![](./images/4.ClarifyingQuestions-2.png)
    
    - What does success look like? **Specify**: `Reduce time from to find product info (from 5 mins to under 30 seconds)`

    - Do you have a baseline? **Specify**: `Baseline is 5 mins`

    - What target response time? **Specify**: `Under 30 seconds - within 3 months`

    - Does this look correct? **Specify**: `Confirm`

    - Please review the summary above. Does everything look correct, or would you like to adjust anything before I write the intent document? **Specify**: `Confirm proceed with intent.md`
      <br>
      <br>![](./images/9.ClarifyingQuestions-7.png)

6. Interact with the Joule Studio Agent to create the Product Requirements Document

    - Would you like to proceed to generating the Product Requirements Document (PRD), which will turn this intent into a detailed set of requirements for building the agent? **Specify**: `Yes`
      <br>
      <br>![](./images/10.GeneratePRD.png)

    - Does this PRD plan look correct? Shall I proceed with writing the full document? **Specify**: `Confirm - write PRD`

7. Interact with the Joule Studio Agent to create the Specification that explains how the intent and PRD can be realized 
    - The natural next step is the Specification phase, where the PRD is turned into a detailed, actionable build checklist. Would you like to proceed? **Specify**: `Proceed with Specification`
      <br>
      <br>![](./images/12.CreateSpec.png)

8. Interact with Joule Studio Agent to build the solution based on the Specification, PRD and Intent

    - You can review and adjust the spec files before building. When ready, say "execute specification/specification.md" to start the implementation. **Specify**: `execute specification/specification.md`
      <br>
      <br>![](./images/13.ExecuteSpec.png)

## Exercise 04.2 Observe the artifacts created and explore the tests generated

After completing these steps you will have learnt more about the agent and mcp server created and the generated automated tests

1. Navigate to the Solution Artifacts and Select the agent
    <br>
    <br>![](./images/14.AgentDetails-LLMModel.png) 
    <br>
    <br>![](./images/15.AgentDetails-MCP.png) 

2. Navigate to Solution Artifacts and Select the mcp server
    <br>
    <br>![](./images/16.MCPDetails.png) 

3. Navigate to Testing > Overview
    <br>
    <br>![](./images/17.UnitTests.png) 

4. Navigate to File tree and observe the files created for the solution

## Exercise 04.3 Test your Agent

After completing these steps you will have learnt how to test your agent that does not hit the backend systems

1. Navigate to Preview > Agent
    
2. Interact with your agent with a few questions and observe it's response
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

## Exercise 04.5 Try out your Agent with Joule Studio and Joule Work Conversations

After completing these steps you will learn test your agent as an end user. 

1. Ask the instructor to grant you access to try out your agent

2. Log-off and Log back in with same user `ad161-0XX` and the password that was provided earlier
      <br>
      <br>![](./images/SignOut.png)
      <br>
      <br>![](./images/SignInAgain.png)       

4. Navigate to Manage > Overview and select Agent > 'Try Now'
      <br>
      <br>![](./images/23.TryOut-AfterDeployment.png)  

5. Interact with your agent with a few questions and observe it's response
    - `List 5 products`

    - `List top 5 products sold last month`

3. Navigate to Conversations and interact with you with the following conversations and observe it's response
    
    > Note: you can get the agent name from the Solution > Manage > Overview

    - Use @product-master-data-agent (agent name) to `List 5 products`

    - Use @product-master-data-agent (agent name) to `List top 5 products sold last month`
      <br>
      <br>![](./images/24.AgentName.png)

## Exercise 04.6 Monitor your Agent

After completing these steps you will learn how your agent is performing in the real world. You can monitor and understand it's success rate and get details of each execution.

1. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Monitoring

2. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Traces

3. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Monitoring > Explore a single trace


## Summary

You've now created a soltion comprising of an agent and mcp server. You now understand the different steps, the lifecycle and are in a position to deploy, run and monitor the solution and agent. 

Continue to - [Exercise 05 - Explore and monitor your agent in Joule Studio](../ex5/README.md)
