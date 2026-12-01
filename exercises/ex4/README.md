# Exercise 4 - Build, Test, Deploy and Operate an agentic solution with Joule Studio

In this exercise, we will create a soluton that would comprise of an agent and mcp servers that would interact with S/4HANA Public Cloud to retrieve information on products. The solution would then be tested, deployed & monitored. You will also interact with the agent that you created in Joule Work Conversations. 

## Exercise 4.1 Create a solution via Joule Studio

After completing these steps you would have created a solution that comprise of an agent and mcp servers that would interact with S/4HANA Public Cloud to retrieve information on products. 

1. Log-in to Joule Work & Navigate to Joule Studio
   <br>
   <br>![](./images/1.JouleStudio.png)

2. Create a new Solution
    - Name: `Read product information from S/4HANA`
    - Description: `An AI agent that enables Sales Representatives to ask natural language questions about product master data from SAP S/4HANA Public Cloud Edition and receive instant, accurate answers.`
    - Ensure that `"Quick Create"` is `not checked`
    <br>![](./images/2.CreateANewSolution.png)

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

## Exercise 4.2 Observe the artifacts created and explore the tests generated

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

## Exercise 4.3 Test your Agent

After completing these steps you will have learnt how to test your agent that does not hit the backend systems

1. Navigate to Preview > Agent
    
2. Interact with your agent with a few questions and observe it's response
    - List 5 products
      <br>
      <br>![](./images/18.TestAgent-1.png) 

    - List top 5 products sold last month
      <br>
      <br>![](./images/19.TestAgent-2.png)  

## Exercise 4.4 Deploy your Agent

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

## Exercise 4.5 Try out your Agent with Joule Studio and Joule Work Conversations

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

## Exercise 4.6 Monitor your Agent

After completing these steps you will learn how your agent is performing in the real world. You can monitor and understand it's success rate and get details of each execution.

1. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Monitoring

2. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Traces

3. Navigate to Manage > Monitoring & Analytics > product-master-data-agent (agent name) > Monitoring > Explore a single trace


## Summary

You've now created a soltion comprising of an agent and mcp server. You now understand the different steps, the lifecycle and are in a position to deploy, run and monitor the solution and agent. 

Continue to - [Exercise 4 - Push your agentic solutions to git and promote to production](../ex4/README.md)
