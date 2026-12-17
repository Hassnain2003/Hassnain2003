[![Hassnain Abbas — AI and Backend Engineer](./banner.svg)](https://hassnain-portfolioz.vercel.app/)

<p align="center">
  <a href="https://hassnain-portfolioz.vercel.app/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://hassnain-portfolioz.vercel.app/Hassnain-Abbas-Resume.pdf"><strong>Résumé</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/hassnainzaidi/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:abbashussnain818@gmail.com"><strong>Email</strong></a>
</p>

I build AI agents and backend services in Python. My favorite part comes after the demo works, when I get to test what happens if a message arrives twice, a pod crashes or a model falls behind.

Based in **Islamabad, Pakistan** · Available for full-time roles from **January 4, 2027**.

## Selected work

### [AgentDine](https://agentdine.tech) · What if two customers order the last burger?

I co-built a restaurant platform that takes WhatsApp orders in English, Urdu and Roman Urdu. LangGraph routes each message to an AI waiter. PostgreSQL row locks keep two orders from reserving the same stock.

We tested webhook handling with **100 signed events and 100 duplicates**. All **697 backend tests** passed locally, including the concurrency tests.

[Public preview](https://agentdine.tech) · [Order flow](https://hassnain-portfolioz.vercel.app/projects/agentdine)

### [kube-triage](https://github.com/Hassnain2003/kube-triage) · Can a read-only agent diagnose an outage?

I built a Kubernetes agent that gathers evidence through an MCP server. RBAC blocks changes to the cluster and access to secrets. The agent got **29 of 30 diagnoses** right across six injected faults. One crash-loop report failed schema validation.

[Results](https://github.com/Hassnain2003/kube-triage/blob/main/docs/results.md) · [See the missed run](https://hassnain-portfolioz.vercel.app/projects/kube-triage/replay/crashloop_bad_config/1)

### [LLM gateway](https://github.com/Hassnain2003/openai-llm-gateway) · What happens when inference falls behind?

My OpenAI-compatible FastAPI gateway limits traffic per key and cancels requests when clients disconnect. In a k6 overload test, the queue stayed within its **four-request limit**. All **8,393 excess requests** received HTTP 503 with `Retry-After`.

[Benchmarks](https://github.com/Hassnain2003/openai-llm-gateway#measured-results) · [Architecture](https://hassnain-portfolioz.vercel.app/projects/llm-gateway)

### [VSS](https://github.com/Hassnain2003/vss-resilient-platform) · What happens when a container fails?

I set up the virtual machines and Docker Swarm cluster for this team project and integrated the services. When a backend container fails, Swarm replaces it and Nginx refreshes its list of replicas.

[System design](https://github.com/Hassnain2003/vss-resilient-platform/blob/main/docs/ARCHITECTURE.md) · [Run the demo](https://github.com/Hassnain2003/vss-resilient-platform/blob/main/docs/DEMO.md)

## Beyond the repos

At **Delta Plus**, I digitized workflows across 12 departments in three weeks. The company reported a 70% reduction in document retrieval time. At **Codroon**, I built authentication and role-based access endpoints and integrated APIs across 10+ modules.

I'm finishing my IT degree at Bahria University Islamabad. If your team works on agents, inference or backend reliability, [I'd love to hear from you](mailto:abbashussnain818@gmail.com).
