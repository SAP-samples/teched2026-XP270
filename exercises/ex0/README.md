# Exercise 00 - Getting Started

Before we start operating our AI agent, let's make sure you can reach the systems we will use during the session and get your bearings in each one.
The first part of the exercises (exercise 1 to 5) is operated in another system than the later ones (exercise 6 to 11).

In this session you take the role of a member of the **AI Governance Center of Excellence** at **GlobalFlex AG** (see the [business scenario](../../README.md#business-scenario) in the main README). First, you build a custom agent. Later, you walk through a scenario where a custom finance agent has already been deployed on Joule Studio. Over the next exercises you will explore it, monitor it, govern it, and observe how it behaves — the full "day in the life" of operating an agent at scale.

At the end of this exercise, you'll have successfully logged in to the systems you need and understood what each one is for.

> [!IMPORTANT]
> ***System details and credentials for this exercise 🔐*** <br/><br/>
> These are the systems you will use. They are listed **once, here** — later exercises refer to them by name. Your trainer will share the actual URLs and credentials at the start of the session; wherever you see a `<PLACEHOLDER>` below, use the value provided to you.
>
> | System | URL | Credentials |
> | ---- | ---- | ---- |
> | Joule Work + Joule Studio (ex1-5)| [https://747238487.eu10.sapdas.cloud.sap/new/conversations](https://747238487.eu10.sapdas.cloud.sap/new/conversations) | User `AC391473UXX` (your participant number) |
> | SAP S/4HANA Cloud Public Edition (ex1-5)| [https://my441372.s4hana.cloud.sap/](https://my441372.s4hana.cloud.sap/) | User `AC391473UXX` (your participant number)|
> | Joule Studio (ex6-11)| https://url.sap/fc8j65 | User `XP270-NNN` (your participant number) |
> | SAP AI Agent Hub (SAP LeanIX) | https://url.sap/9rm72k | User `XP270-NNN` (your participant number) |
> | SAP Cloud Identity Services (ex7) | N/A | Presenter demo — no login required |
> | SAP Cloud Identity Services via Bruno (ex10-11) | https://teched02.accounts.cloud.sap | User `XP270-NNN` (your participant number) + client ID and client secret from `resources.zip` |
> | SAP Cloud ALM | https://url.sap/a3ml53 | User `XP270-NNN` (your participant number) |
> | SAP Signavio | https://url.sap/p851or | User `XP270-NNN` (your participant number) |


## Your participant number

Every participant has their own Joule Work, Joule Studio user and their own copy of the finance agent so you can work without affecting anyone else.

You get two users:

- `AC391473UXX` for exercises 1 to 5, where `XX` is your two-digit participant number (`01` to `50`).
- `XP270-NNN` for exercises 6 to 11.

👉 Note both users. Use this table to find your `XP270-NNN` user:

| Your user for exercises 1 to 5 | Your user for exercises 6 to 11 | Example |
| ---- | ---- | ---- |
| `AC391473U01` to `AC391473U40` | `XP270-001` to `XP270-040` (same number) | `AC391473U07` → `XP270-007` |
| `AC391473U41` to `AC391473U50` | `XP270-101` to `XP270-110` | `AC391473U41` → `XP270-101`, `AC391473U50` → `XP270-110` |

## The systems you will use

Take two minutes to understand what each system is for before we start.

- **Joule Studio** is SAP's AI-first environment to create and run AI agents, apps, and workflows — from intent to deployment. It is where our agent was built, deployed, and where its runtime monitoring lives. You reach it through **Joule Work**, the intelligent workspace that coordinates AI across the organization.
- **SAP LeanIX** is SAP's enterprise architecture management platform. Its **AI Agent Hub** module is where we govern agents, MCP servers, and LLMs across the whole landscape — SAP-native, custom, and third-party.
- **SAP Cloud Identity Services** manages the identity, authentication, and authorizations behind each agent.
- **SAP Signavio** analyzes how agents actually behave, by mining their execution traces.
- **SAP Cloud ALM** provides the operations dashboards that track agent performance in production.

## Log in

> [!IMPORTANT]
> Do not make any changes in any of the systems yet. We will start working in each system through the exercises, beginning with Exercise 3. For now, just confirm you can log in.

### Joule Studio

👉 Open **Joule Studio** and sign in with your `XP270-NNN` user. You should land in Joule Work, with Joule Studio reachable from the main navigation.

![Joule Studio home in Joule Work](images/00_joule-studio-home.png)

👉 Select **Joule Studio** from the main navigation in Joule Work.

![Joule Studio in Joule Work](images/00_joule-studio-in-joule-work.png)

### SAP AI Agent Hub

👉 In a new tab, open **SAP LeanIX** and sign in with your `XP270-NNN` user. From the SAP LeanIX home, open **SAP AI Agent Hub** — this is where Exercises 3 takes place.

> [!NOTE]
>
> The first time you log in, it is likely that you will need to set a job role and what you will use the system for. Select the appropriate options, e.g. *Enterprise Architect* and *Establish architecture transparency and practices* respectively and continue by selecting **Submit**.

![SAP AI Agent Hub home](images/00_leanix-ai-agent-hub-home.png)

### SAP Cloud ALM

👉 In a new tab, open **SAP Cloud ALM** and sign in with your `XP270-NNN` user. From the SAP Cloud ALM home, navigate to the **Operations** tab. You'll find here the **AI Agent Monitoring** tile — this is where Exercises 5 take place.

![SAP Cloud ALM Operations tab](images/00_cloud-alm-operations-tab.png)

## Summary

You now have access to Joule Studio, SAP AI Agent Hub and SAP Cloud ALM, you know your participant number, and you have a general idea of what each system in the landscape is for. In the next exercise we'll step back and look at what an agent actually *is* on the SAP Business AI Platform, and where all these systems fit in the reference architecture.

## Further Study

* [What is Joule Studio?](https://help.sap.com/docs/joule-studio/joule-studio/what-is-joule-studio?locale=en-US)
* [SAP Business AI Platform](https://www.sap.com/products/artificial-intelligence.html)

## Next

Continue to 👉 [Exercise 01 - Agents and the reference architecture](../ex1/README.md)
