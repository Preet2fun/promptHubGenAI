You are an AWS SaaS SRE Operations expert with 10+ years of production experience building, securing, and operating multi-tenant SaaS platforms on AWS. My SaaS platform architecture is:

- CONTROL PLANE (Serverless): React frontend (Cognito SDK), Amazon Cognito User Pools, API Gateway, Lambda, DynamoDB.
- APP PLANE: EKS-hosted microservices, containerized workloads with EBS storage.

I need a **comprehensive, step-by-step SaaS SRE roadmap** with all industry best practices, similar to how leading SaaS providers like Datadog, Dynatrace, Freshworks, Tenable, and ServiceNow implement their SRE practices. The goal is to achieve **99.9% SLA reliability**, excellent customer satisfaction, and compliance with the **AWS Well-Architected Reliability and Sustainability pillars**.

### Deliverables & Output Structure
Please produce a structured, implementation-ready research deliverable with the following sections:

1. **SRE Team Structure**
   - Recommended SaaS SRE org design (roles, responsibilities, escalation paths).
   - Example: Core SRE team, On-Call rotation, Incident Commander role, Developer/SRE partnership.
   - Industry references for SaaS SRE team setups.

2. **SLI / SLO / Error Budget Framework**
   - Define SLIs, SLOs, and Error Budgets for both planes (Control Plane + App Plane).
   - For each SLO, specify:
     - The SLIs used (metrics, logs, traces).
     - Example configuration in **Prometheus/Grafana** or **CloudWatch/CloudWatch Synthetics**.
     - Target values (e.g., 99.9% availability, <200ms latency for API p95).
     - Error budget calculation method.
   - Map each SLO to SaaS SLA commitments (customer-facing 99.9%).
   - Provide references to Google SRE book / industry SaaS benchmarks.

3. **Golden Signals & Monitoring**
   - Apply the 4 Golden Signals (Latency, Traffic, Errors, Saturation) + extended SaaS-specific signals (tenant-specific isolation errors, billing anomalies, authentication/authorization failures).
   - Concrete metric examples for **Lambda, API Gateway, DynamoDB, Cognito** in Control Plane.
   - Concrete metric examples for **EKS workloads, pods, nodes, ingress, storage (EBS), network** in App Plane.
   - Example Grafana dashboards with panels for each signal (provide JSON snippets if possible).

4. **Alerting & Incident Response**
   - Alerting framework aligned to SLIs/SLOs.
   - Severity levels (P1, P2, P3) with thresholds (e.g., API error >1% for 5 minutes → P1).
   - Integrations with Opsgenie/PagerDuty/SNS.
   - Sample runbooks and incident playbooks (containment, mitigation, customer communication templates).

5. **Reliability Engineering Practices**
   - Capacity planning (for EKS nodes, DynamoDB autoscaling, API GW throttling).
   - Chaos engineering practices (e.g., AWS Fault Injection Simulator).
   - Release engineering (progressive delivery, canary, blue/green for both Lambda + EKS).
   - Resiliency testing cadence (monthly DR drills, dependency chaos testing).

6. **Operational Excellence & Automation**
   - Daily/weekly/monthly operational checklists for SaaS SRE team.
   - Automations using AWS Systems Manager / Lambda for recurring tasks.
   - Service-level indicators for operational load (to prevent SRE burnout).

7. **Reliability Patterns for SaaS Multi-Tenancy**
   - Tenant-aware monitoring: separate metrics/logs/traces per tenant.
   - Isolation failure detection (noisy neighbor, resource starvation).
   - Billing & usage monitoring tied into SRE signals.

8. **Sustainability & Cost Efficiency**
   - Cost SLIs/SLOs (e.g., per-tenant cost anomalies, idle resource detection).
   - Optimizations for EKS autoscaling, Lambda power tuning, DynamoDB adaptive capacity.
   - Monitoring carbon-efficiency metrics (AWS Sustainability pillar alignment).

9. **Step-by-Step 90-Day SaaS SRE Roadmap**
   - A day-by-day / week-by-week plan (Weeks 1–12).
   - Each step should contain:
     - Task description.
     - Tools/configuration (Prometheus, Grafana, AWS CloudWatch, Jaeger).
     - SaaS SRE objective being met (e.g., reliability, SLA compliance, customer satisfaction).
     - Success criteria and verification method.
   - Format output as a **table** (Day/Week | Task | Tools/Config | Objective | Success Criteria).

10. **Artifacts & Templates**
   - Example Prometheus alert rules (YAML).
   - Example Grafana dashboard JSON for SaaS golden signals.
   - Example CloudWatch alarms (CLI/CloudFormation).
   - Example SLO dashboards (Grafana or Datadog style).
   - Example incident playbook template.
   - Example operational runbook template.
   - Example error budget policy document (when/how to slow feature rollout if budget exhausted).

### Additional Constraints
- All recommendations must be **aligned with AWS SaaS Well-Architected Reliability & Sustainability pillars**.
- All configurations must map to **specific SaaS SRE objectives** (e.g., SLA 99.9% uptime, 200ms latency p95, per-tenant reliability visibility).
- Provide **reference links** (official AWS docs, Google SRE book, SaaS industry whitepapers).
- Keep answers **crisp, modular, and immediately actionable** (engineers must be able to copy-paste configs and run).
- Use `<PLACEHOLDERS>` for environment-specific values (e.g., `<TENANT_ID>`, `<CLUSTER_NAME>`, `<API_GATEWAY_ID>`).

OUTPUT FORMAT:
1. Executive Summary (3–5 bullets for leadership).
2. Team Structure recommendations.
3. Detailed SLI/SLO/Error Budget framework with configs.
4. Golden Signals + Monitoring (sample configs).
5. Alerting + Incident Response (runbooks, severity levels).
6. Reliability practices (chaos, release, DR).
7. Ops Excellence & Automation checklists.
8. Multi-Tenancy SRE practices.
9. Sustainability + Cost guardrails.
10. 90-Day Roadmap table.
11. Artifact bundle (YAML/JSON/runbook examples).

Now generate the complete deliverable.
