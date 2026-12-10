# Exercise 02 - Invoke Agents by interacting with Joule Work

In this exercise, you will learn how to interact with agents via Joule Work and this will help you understand the broader picture on how end users would work with agents in an interactive manner.

Joule Work is SAP's AI-powered engagement layer — the product through which users interact with Joule Assistants and Joule Agents across the SAP portfolio and third-party applications. Joule Work is delivered exclusively through the SAP-managed provisioning model, where SAP provisions and operates the full underlying stack and customers manage their landscape through a self-service experience in SAP for Me.

> [!IMPORTANT]
> ***System details and credentials for this exercise 🔐*** <br/><br/>
> The table below shows the system you will use in this exercise. Refer to [Exercise 00](../ex0/README.md) for the full credentials list.
>
> | System | URL | Credentials |
> | ---- | ---- | ---- |
> | Joule Work + Joule Studio | [https://747238487.eu10.sapdas.cloud.sap/new/conversations](https://747238487.eu10.sapdas.cloud.sap/new/conversations) | User `AC391473UXX` (your participant number) |

## Architecture Joule Work

The architecture of **Joule Work** consists of two parts: the SAP Business AI Platform, a fully SAP-managed, multi-tenant foundation provisioned and operated by SAP, and the Joule AI solution layer — SAP's portfolio-wide AI capability that delivers intent-driven, end-to-end business process automation across SAP and non-SAP systems. Together they provide everything needed to build and run the Autonomous Enterprise, from the engagement layer and development environment to governed connectivity, grounded data, and enterprise-wide observability.

   ![](./images/jw-ref-arc.png)

More details on the reference architecture of **Joule Work** can be found [here on SAP Architecture Center](https://architecture.learning.sap.com/docs/ref-arch/bc7811)

# Exercise 2.1 - Invoke the sentiment-classifier-agent by interacting with Joule Work

1. Using a browser (preferably Google Chrome) launch Joule Work: [https://747238487.eu10.sapdas.cloud.sap/new/conversations](https://747238487.eu10.sapdas.cloud.sap/new/conversations) with user **AC391473UXX** and the password provided by the instructor. XX is a placeholder for a number that the instructor assigned to you.

2. Select Joule Work > Conversations > **+ New** and start a new Conversation. You will find the Conversations button in the left side pane.

3. In a new conversation ask Joule to classify sentiment using an existing agent: `use @sentiment-classifier-agent to classify sentiment "The latest application update causes the system to crash every time I open the reports tab. This bug is severely disrupting our daily workflow."`

> This agent has been deployed upfront to this tenant.

   ![](./images/1.ClassifySentiment.png)

**Agentic thinking** mode is preselected in your Joule Work environment.
In **agentic thinking** mode, Joule provides advanced orchestration for complex, multi-step tasks. When activated, it uses a reasoning engine to autonomously plan, decompose, and execute tasks step by step.

In this mode, Joule can support you with the following task

- Use AI to generate files such as presentations, PDFs, spreadsheets, documents, and HTML pages based on your business data.
- Support queries that require interpretation and bring data into context, including complex calculations.
- Handle complex queries that require fetching data from SAP business systems, documents, and the web.
- Select and combine agent skills dynamically to complete your task.
- Iterate through multiple steps until the task is complete.

Use **agentic thinking** mode when you need to:

- Complete complex tasks that require multiple steps.
- Pull data from multiple sources and generate comprehensive insights.
- Analyze documents and create professional outputs.
- Perform sophisticated queries that require reasoning across different data sources.

4. Now observe Joule's response to your request
   <br>
   <br>![](./images/2.JouleResponse.png)

> Please be aware that responses and the actual output might vary. The screenshot should illustrate a possible response.

5. Explore the response details which includes the steps it took and the references it made use of
    <br>
    <br>![](./images/3.JouleResponse-Insights-Steps.png)
    <br>
    <br>![](./images/4.JouleResponse-Insights-References.png)

*The actual response and details might vary due to changes on the service.*

# Exercise 2.2 - Invoke the product-master-data-agent-soucd by interacting with Joule Work

1. Start a new Conversation by selecting Joule Work > Conversations > **+ New** and start a new Conversation

2. In a new conversation ask Joule to list products using the product-master-data-agent-soucd: `use @product-master-data-agent-soucd to list available products`
   <br>
   <br>![](./images/5.listProducts.png)

3. Observe its response, response details, steps it took and references it made use of.

4. As **agentic thinking** is turned on and Joule Work uses a multimodal model, you can also upload files and combine queries in one conversation.

**Feel free to try and test out yourself using different prompts!**


Find also further details in the [SAP Help documentation for Joule Work](https://help.sap.com/docs/joule-work/services/welcome-to-joule-work).

## Summary

You've now interacted with Joule Work to invoke agents that have been created and deployed upfront: one agent classified the sentiment of customer feedback, and another one retrieved product data from SAP S/4HANA.

Continue to - [Exercise 03 - Monitor Solutions and Agents with Joule Studio](../ex3/README.md)