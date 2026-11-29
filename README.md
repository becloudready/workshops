# Cloud, Data & AI Workshops — AWS, Databricks Genie, AI Agents, LLMOps

Hands-on lab repos for four stacks: AWS data lakes, Databricks Genie agents, full-stack
AWS, and Snowflake. Each lab is self-contained, with pre-scoped IAM permissions,
step-by-step walkthroughs, and sample data included.

---

## Workshops

| Workshop                                                                         | What you build                                                                                                                                                               | What you will be able to do                                                                                                                           | Stack                                                                        |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`databricks/genie-ai-agents/`](workshops/databricks/genie-ai-agents/) | A governed conversational AI agent on Databricks AI/BI Genie: LLM fundamentals in SQL, Genie space, Knowledge Store curation, benchmarks                                     | Stand up a Genie agent your stakeholders can trust — curate it, benchmark it, and govern it with Unity Catalog. No Python required for the core track | Databricks, AI/BI Genie, Unity Catalog, SQL                                  |
| [`aws-data-lake/`](workshops/aws-data-lake/)                           | End-to-end data lake across 6 labs: raw ingestion, ETL, governance, CDC, and analytics                                                                                       | Design and operate the full AWS data engineering stack, from raw S3 files to a governed query layer in Athena and Redshift                            | S3, Glue, Athena, Lake Formation, Redshift, DMS, OpenSearch                  |
| [`fullstack-aws/`](workshops/fullstack-aws/)                           | Full-stack app on AWS across 7 chapters and 4 deployable projects: React, FastAPI, MongoDB, Terraform, and CI/CD                                                             | Ship a production-ready app on AWS end-to-end, including infrastructure and automated deployment                                                      | React, FastAPI, Lambda, S3, DynamoDB, API Gateway, Terraform, GitHub Actions |
| [`llmops/`](workshops/llmops/)                                         | Deploy, observe, and route production LLM workloads on a GPU instance: vLLM serving, Prometheus/Grafana dashboards, and LiteLLM gateway with virtual keys and spend tracking | Run LLM inference in-house with full observability and cost controls, without depending on managed APIs                                               | vLLM, LiteLLM, Prometheus, Grafana, DCGM, Docker, Ansible                    |
| [`text-to-sql-finetune/`](workshops/text-to-sql-finetune/)                | Fine-tune a small open model to write SQL with LoRA on an H100 GPU slice, and score it before and after on 50 held-out questions | Fine-tune an open model on your own question-to-SQL examples, measure the gain, and take the adapter home | PyTorch, Hugging Face (trl, peft), LoRA, JupyterLab, labagent |

Each workshop's README carries the full lab-by-lab breakdown. Related open source: [db-agent](https://github.com/db-agent/db-agent) — text-to-SQL AI agent with cross-platform memory, S3 Vectors, and knowledge files (AAAI-25 workshop project).

---

## About

[BeCloudReady](https://becloudready.com?utm_source=github&utm_medium=repo&utm_campaign=workshops&utm_content=root-readme) is a Databricks Registered Partner that builds and delivers cloud workshops for engineering teams. We run community workshops at [TorontoAI](https://toronto-ai.org?utm_source=github&utm_medium=repo&utm_campaign=workshops&utm_content=root-readme) (10K+ members).

|                             |                                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Cloud Workshops**         | Per-student AWS / Azure / GCP / Databricks sandboxes, region-locked, namespace-scoped, teardown-clean        |
| **AI & GPU Labs**           | H100 / A100 cohorts on neo-cloud (Lambda Labs, Shadeform, RunPod): 30-70% cheaper than hyperscaler on-demand |
| **Sales Demo Environments** | Reproducible demo stacks for SE teams and partner programs                                                   |

**Need a workshop for your team?**
→ [becloudready.com/workshops](https://becloudready.com/workshops?utm_source=github&utm_medium=repo&utm_campaign=workshops&utm_content=root-readme) · [Book a call](https://calendly.com/kchandank/30-mins-meeting?utm_source=github&utm_medium=repo&utm_campaign=workshops&utm_content=root-readme)

---

## Contributing

Found a bug or a gap in a published lab? Issues and PRs are welcome. Have a lab that fits one of the tracks above? Reach out before opening a PR. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the resource-tagging standard every lab must follow.

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
