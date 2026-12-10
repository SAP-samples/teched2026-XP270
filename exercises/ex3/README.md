# Exercise 03 - Monitor Solutions and Agents with Joule Studio

In this exercise, we will monitor deployed solutions and step into agent monitoring and traces all within **Joule Studio**.
Each solution consists of one or multiple solution artifacts that can be, for example, configured separately.
Here you find details on the solution artifacts of an agent: [Agents Solution Artifacts](https://help.sap.com/docs/joule-studio/joule-studio/agents-c79f605f44aa4cab8f1259478adf91bb)

As a developer, you use observability primarily in two situations: to validate that a change did not introduce a regression, and to investigate the root cause of a specific failure. Day-to-day production health monitoring and handling user support requests are typically the responsibility of different teams, for example, operations. When the operations team encounters a failing run they cannot resolve, they share the trace ID with you, the developer. You then use the Traces view to investigate.

> [!IMPORTANT]
> ***System details and credentials for this exercise 🔐*** <br/><br/>
> The table below shows the system you will use in this exercise. Refer to [Exercise 00](../ex0/README.md) for the full credentials list.
>
> | System | URL | Credentials |
> | ---- | ---- | ---- |
> | Joule Work + Joule Studio | [https://747238487.eu10.sapdas.cloud.sap/new/conversations](https://747238487.eu10.sapdas.cloud.sap/new/conversations) | User `AC391473UXX` (your participant number) |

## Exercise 03.1 Solution Status

After completing these steps you will learn how to understand if the solution and comprising agent is running, deployment history and if invocations have been successful.

Use Joule Studio's built-in observability to track asset performance, inspect individual runs, and investigate failures.

1. Using a browser (preferably Google Chrome) launch Joule Work: [https://747238487.eu10.sapdas.cloud.sap/new/conversations](https://747238487.eu10.sapdas.cloud.sap/new/conversations) with AC391473UXX and the provided password

2. Select Joule Work > Joule Studio > Sentiment Agent
   <br>
   <br>![](./images/1.SelectSentimentAgent.png)

3. Switch from Develop to Manage and explore the status of the solution, completed runs & failures
    <br>
    <br>![](./images/2.SwitchToManage.png)
    <br>
    <br>![](./images/3.ObserveCurrentStatusAndMonitoring.png)

4. Try out the agent by clicking on 'Try Now' 
    <br>
    <br>![](./images/4.SelectTryOutAndMonitor.png)


5. Interact with the agent with the following prompt `The latest application update causes the system to crash every time I open the reports tab. This bug is severely disrupting our daily workflow.`
      <br>
      <br>![](./images/5a.InteractWithSentimentAgent.png)
      <br>
      <br>![](./images/5b.SentimentResponse.png)


6. Select Deployment History to understand the past deployments and their status 
    <br>
    <br>![](./images/6.DeploymentHistory.png)

## Exercise 03.2 Agent Monitoring

After completing these steps you will learn how to monitor agents and get into details of a single invocation.
This tab is available for custom agents. The metrics shown differ by asset type.
For custom agents, you can view two summary cards that show aggregated performance for the selected period:

| Card | What It Shows |
|-------|-----|
| Error Rate | Percentage of traces that resulted in an error over the selected period |
| Avg. Latency |  Average end-to-end trace duration in seconds |


You can review three time-series charts that show day-by-day trends:
- **Trace Count**:
    You can see the total number of traces over time, split into Successful and Error series. If error count rises while total volume stays flat, the cause is likely a configuration or model change rather than increased traffic. If both rise together, the agent may be hitting a resource or rate limit under load.

- **Trace Error Rate**:
    You can see the percentage of traces that errored, plotted daily. A spike that recovers within a day typically indicates a transient external dependency issue. A sustained rise that started on a specific day is a strong signal that a deployment or prompt change introduced a regression. Correlate the chart against your deployment history.

- **Trace Latency**
    You can see end-to-end trace duration shown as three percentile lines: P50 (median), P90, and P99. When P50 and P90 are close together and stable, the agent is performing consistently. A widening gap between P50 and P99 means a minority of runs are taking significantly longer. This pattern often points to a slow tool call, a failing API that retries, or a model inference timeout on long inputs.

As a developer, check this view immediately after deploying a change. Set the time range to cover a period before and after the deployment, and verify that error rate and latency have not changed meaningfully. If you made a prompt change, also check whether latency shifted. A longer prompt increases inference time.

1. Navigate into the deployed agent - feedback-classifier-agent > Monitoring and learn about aggregated information around the agent
    <br>
    <br>![](./images/7.AgentMonitoring.png)

2. Navigate into the deployed agent - feedback-classifier-agent > **Traces** to learn about the individual invocations. Select **Traces** to list individual agent invocations and drill into the details of a specific run. 
    <br>
    <br>![](./images/8.AgentTraces.png)

3. Navigate into the deployed agent - feedback-classifier-agent > **Traces** > Specific Trace to learn more about a single agent invocation
    <br>
    <br>![](./images/9.AgentTraceDetails.png)

## 03.3 Solution Status and Agent Monitoring of Solution 'Read products from S/4HANA'

1. Select Joule Work > Joule Studio > Read products from S/4HANA
    <br>
    <br>![](./images/10.SolutionReadProductsFromS4.png)

2. Observe the solution status, agent status, try it out and monitor the agent 'product-information-agent'
    <br>
    <br>![](./images/11.MonitorProductionInformationAgent.png)


## Summary

You now understand how to check the current status of the solution and its artifacts. You know how to test out the solution and monitor a solution.

Continue to - [Exercise 04 - Build, Test, Deploy and Operate an agentic solution with Joule Studio](../ex4/README.md)
