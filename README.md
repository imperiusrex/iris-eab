# IRIS EAB

# What is IRIS EAB?

**IRIS EAB** is envisioned as a multi‑step cybersecurity AI agent that uses **Elastic Agent Builder** to automate and accelerate core security operations challenges (threat detection, log analysis, anomaly detection, and incident response) by integrating natural‑language interaction, autonomous agent reasoning, and Elasticsearch‑powered tools. 

**Threat detection** improves as **IRIS EAB** uses Agent Builder’s **Tools** to query indices such as endpoint telemetry, network flow logs, and **SIEM** alerts. Tools encapsulate reusable Elasticsearch queries.  For example, searching for rare process executions, suspicious authentication patterns, or known IOC matches.  IRIS EAB’s Agents orchestrate these tools into multi-step detection routines: pivoting from an alert to related hosts, correlating user activity, or enriching events with threat intelligence. Through **Agent Chat**, analysts can ask natural‑language questions and **IRIS EAB** translates that into tool calls that surface relevant detections.

For **log analysis**, **IRIS EAB** uses **Tools** to filter, aggregate, and summarize large volumes of logs across applications, cloud infrastructure, and endpoints. Agents apply custom instructions to interpret analyst intent (such as identifying failed login spikes or summarizing error patterns) and return structured insights. **Agent Chat** enables iterative exploration: analysts can refine queries conversationally (“Group by Linux hosts/users and sort by volume”), turning complex Elasticsearch operations into intuitive dialogue.

For **incident response**, **IRIS EAB** serves as a workflow engine. Agents can execute multi-step playbooks: retrieving alert details, identifying affected assets, checking for persistence mechanisms, and summarizing impact. **Tools** provide the data access layer, while **Agent Chat** allows analysts to guide or override steps in real time. **IRIS EAB** will also generate incident timelines, draft response summaries, and recommend next actions based on observed patterns and best practices.

**IRIS EAB** will function as an intelligent, autonomous cybersecurity co‑analyst by leveraging Elastic Agent Builder’s **Agent Chat**, **Agents**, and **Tools** to accelerate threat detection, deepen analysis, and streamline response across the entire SOC workflow.


