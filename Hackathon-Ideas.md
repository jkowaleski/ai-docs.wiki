Placeholder for generating hackathon ideas 

Beginner-Friendly (Junior)
  
  - Cost Anomaly Dashboard – Build a CloudWatch/Cost Explorer dashboard that
  alerts on spending spikes using SNS + Lambda. Low barrier, teaches
  observability basics.
  - Automated Tagging Enforcer – Lambda + EventBridge rule that auto-tags
  untagged resources or notifies owners. Practical and immediately useful.
  - Self-Service Sandbox Accounts – Simple Step Functions workflow that
  provisions a time-boxed sandbox account via Organizations/Control Tower APIs.
  
  Intermediate
  
  - Drift Detector & Reporter – Scan CloudFormation/Terraform state for drift,
  generate a Slack/Teams report with remediation suggestions. Could tie into
  your existing Spacelift workflows.
  - AI-Powered Runbook Assistant – RAG app using Bedrock + Knowledge Bases that
  ingests your team's runbooks and answers on-call questions. Useful and
  demo-friendly.
  - Least-Privilege Policy Generator – Analyze CloudTrail logs with Athena,
  generate scoped-down IAM policies for over-permissioned roles. High security
  value.
  - Multi-Account Compliance Scanner – Fan-out Lambda across accounts (via
  StackSets or assume-role) to check Security Hub findings, aggregate into a
  single view.
  
  Advanced (Senior)
  
  - FinOps Optimizer with Bedrock – Ingest CUR data, use a foundation model to
  recommend RI/Savings Plan purchases, right-sizing, and architecture changes
  with projected savings.
  - Chaos Engineering Framework – Build a lightweight Fault Injection Simulator
  wrapper that runs game days on demand—inject failures, measure recovery, score
  resilience.
  - GitOps Promotion Pipeline – Fully automated environment promotion
  (dev→staging→prod) with canary analysis, automatic rollback, and approval
  gates. Could use CodePipeline, Step Functions, or Spacelift.
  - Cross-Account Network Visualizer – Query Transit Gateway, VPC peering, and
  Route 53 across accounts, render an interactive topology map. Useful for large
  orgs.
  
  Team-Composition Tips
  
  - Mix levels per team (1 senior + 2-3 juniors works well)
  - Give teams a shared "starter kit" repo with CDK/Terraform scaffolding so
  they don't burn time on boilerplate
  - Judge on: business impact, demo quality, and code quality—not just
  complexity
  - Time-box to 4-8 hours; anything longer and scope creep kills momentum
  
  Quick Wins for Organizers
  
  - Pre-provision sandbox accounts with Service Control Policies so nobody
  accidentally spins up p4d instances
  - Provide a shared Bedrock model access policy if any teams want to use AI
  - Set up a shared ECR/S3 bucket for artifacts so teams can demo without deploy
  headaches
  
  Want me to flesh out any of these into a more detailed spec or starter repo
  structure?
