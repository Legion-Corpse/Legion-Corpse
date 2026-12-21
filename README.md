# Hi, I'm Abhyuday

<a href="https://github.com/Legion-Corpse"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2F81F7&vCenter=true&width=520&lines=Backend+and+platform+engineering;LLM+systems+in+production;CS+at+Manipal+Institute+of+Technology" alt="Backend and platform engineering, LLM systems in production, GPU and systems programming" /></a>

I'm a computer science student at Manipal Institute of Technology (B.Tech, 2024 to 2028). I like building backend systems and putting LLM features into production, and I spend a lot of my time on infrastructure, GPU code and measuring whether things actually work.

This year I interned at YbrantWorks, where I built the AI chat assistant that runs on their website, and at Mobiloitte, where I worked on role-based access control across a multi-tenant Next.js suite. Before that I built a natural-language analytics tool for subscription and payment data at Paytm.

## What I've worked on

- [LeaseGate](https://github.com/Legion-Corpse/leasegate): A serverless gateway on AWS (Lambda, DynamoDB transactions, API Gateway, CDK) that sits between AI agents and their MCP tools, so a crashed, retrying or stuck agent can't charge a card twice or blow through its budget. Every tool call goes through a Cedar policy check, a step journal that replays finished steps after a crash, an escrow-lease spend cap, a loop breaker and a per-agent rate limit. In fault-injection runs on real AWS it caused 0 duplicate side effects across 7 crash, retry and timeout scenarios, where a naive gateway made 61 duplicate charges, and the gateway adds 28.9 ms at p99.
- [RigorLock](https://github.com/Legion-Corpse/rigorlock): A git ratchet (Python, tree-sitter) that stops coding agents from turning CI green by weakening the checks instead of fixing the code. It compares how strict your tests, types and CI config are at the merge-base against `HEAD`, and blocks a change that loosens them: an exact assertion swapped for a truthy one, a skipped or `.only` test, `strict` turned off in tsconfig, a lowered coverage floor, or a CI step that gained `|| true`. No LLM and no test execution, just git and parsing, and only a human can waive a block. It covers Python and TypeScript test suites today, checked against 12 true-positive and 6 false-positive fixture cases. Pre-alpha, in progress.
- [Warden](https://github.com/WARDEN-CCD/warden): A Kubernetes delivery platform with a verified supply chain (Go, Spring Boot, Argo CD, Sigstore, Kyverno, Azure AKS). Its admission, CI and GitOps controls stopped 14 of 14 scripted supply-chain attacks in test runs, and Prometheus-checked canaries rolled back 10 of 10 faulty releases with no false rollbacks. The design, decision records and threat model are in the hub repo, and the platform, policy, GitOps and infrastructure code is spread across the [WARDEN-CCD](https://github.com/WARDEN-CCD) organisation.
- [Out-of-core RT-core neighbor search](https://github.com/Legion-Corpse/gpu-neighbor-search): A fixed-radius neighbor search in C, CUDA and OptiX that streams point tiles from host memory under a GPU memory budget. We compared four backends over 125 runs, and our plain CUDA grid beat both ray-tracing backends on every workload (487 ms against 2,823 ms for the streamed backend at 4M points). Team of four.
- [LLM cascade routing under query shift](https://github.com/Legion-Corpse/llm-cascade-routing): A research project on how a small-to-large LLM cascade (Qwen2.5, Llama 3) loses accuracy per unit cost when the incoming questions drift, measured over 57,794 questions. We found that retuning the routing threshold on 25 to 250 labels recovers about 90% of the recoverable loss. Team of four.
- [ServeMart](https://github.com/Legion-Corpse/home-services-marketplace): A service marketplace on Oracle with stored procedures, triggers and constraints doing most of the work, behind an Express API and a React front end.
- [Carbon Baseline](https://github.com/Legion-Corpse/carbon-footprint-tracker): A Next.js and Prisma app that estimates a household's carbon footprint, with the calculation logic kept in small tested modules.

## Tools I use most

<img src="https://skillicons.dev/icons?i=java,py,go,ts,c,cpp,spring,fastapi,nextjs,react,pytorch,postgres,redis,kubernetes,docker,aws,azure,githubactions,prometheus,grafana,linux&perline=10" alt="Java, Python, Go, TypeScript, C, C++, Spring Boot, FastAPI, Next.js, React, PyTorch, PostgreSQL, Redis, Kubernetes, Docker, AWS, Azure, GitHub Actions, Prometheus, Grafana, Linux" />

I also use CUDA and OptiX for GPU work, Oracle and SQL for databases, and Argo CD, Sigstore, Kyverno and OpenTofu on the platform side, and Lambda, DynamoDB, CDK and Cedar on AWS.

