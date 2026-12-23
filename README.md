# novapay-cloud-devops-portfolio
# NovaPay: AI-Agent-Driven Cloud Account Audit & Cost Mapping on AWS

**Role:** Cloud & DevOps Engineer ¬∑ **Type:** hands-on engagement based on a real fintech scenario

A payments platform deployed in my own AWS account. I audited what really exists in the account, what is managed
as code and what it costs, directing a team of AI agents (Claude Code) with read-only access.

![Solution architecture](architecture.png)

## The problem
The engineering lead's rule: "If it isn't in code, it doesn't exist." The question: what is really in this account,
what is in code, and what does it cost? The serverless core was deployed by a CloudFormation stack; a legacy EC2
payouts server, its security group and its disks were created by hand in the console.

## What I did (directing AI agents)
- Set up a team of role agents in Claude Code, each defined as a file in `.claude/agents/`, with a read-only
  `cloud-engineer` agent and its own limited IAM identity. The GitHub token was scoped to one repository and never printed.
- Had the agent list every resource tagged `project=novapay` and compare it with the resources of the CloudFormation
  stack, to separate infrastructure as code from resources created by hand (drift outside the stack).
- Had it draw the account map, price every resource with AWS public prices (us-east-1) and write the inventory with a monthly total.
- Reviewed every plan before approving it, checked the evidence myself, and decided the order of fixes.

## Results
- **Inventory:** 68 resources: **64 deployed by the CloudFormation stack** and **4 created by hand with no code**
  (the legacy server, its security group, its 8 GB root disk and a 30 GB data disk).
- **Cost:** about **$4.42 a month**, of which **$2.40 (more than half)** is a 30 GB disk attached to nothing.
- **3 risks proven with evidence**, each with a recommendation:
  1. A **public S3 receipts bucket** (Block Public Access off, a bucket policy open to anyone): all 413 customer
     receipts readable by anyone with a link. Confirmed with an unauthenticated request that returned `200 OK`.
  2. **None of NovaPay in code the team owns:** the core lives in another team's stack, and the legacy server is in
     no code at all, with SSH (22) and an admin port (8081) open to the internet and unencrypted disks.
  3. A **forgotten 30 GB EBS disk**, attached to nothing and billed every month.
- **Decision:** close the public receipts bucket first, then bring all of NovaPay (the hand-made resources included)
  into our own Terraform, then remove the unused disk after confirming its data isn't needed. All changes go through
  reviewed code, not by hand.

## The account map
Green = in the CloudFormation stack ¬∑ Orange = created by hand

![Account map: in the stack (green) vs created by hand (orange)](account-map.png)

## Evidence
Account IDs, resource IDs and URLs are blurred in these screenshots.

| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![plan](evidence/01-plan-and-go.png) |
| The repo with the agents and CLAUDE.md | ![repo](evidence/02-agents-and-claude-md.png) |
| The inventory with the cost per month and the total | ![inventory](evidence/04-inventory-costs.png) |
| The risks and my decision | ![decision](evidence/06-surprises-and-decision.png) |

## How it works
1. NovaPay runs in an AWS account, deployed by one CloudFormation stack, plus resources created by hand.
2. The agent works with its own limited, read-only IAM identity.
3. The `cloud-engineer` agent lists the account and compares it with the stack; I review its plan and approve.
4. I review the map, the inventory and the risks, decide what gets fixed first, and commit it all.

## What I learned
- **Directing AI agents:** an agent's claim isn't evidence until I check it myself. I had the agent plan first and
  waited for my OK, then verified its findings, for example by opening a receipt link with no login to confirm the
  bucket really was public.
- **Infrastructure as code vs by hand:** what's in code can be found, reviewed, repeated and rolled back; what's made
  by hand is invisible. The 64 stack resources were easy to list, but the 4 hand-made ones only showed up through
  tags, and no one could explain the open ports or the unattached disk.
- **Cost and risk:** small costs add up quietly. A forgotten 30 GB disk costs only $2.40 a month, but that's over
  half of NovaPay's ~$4.42 bill, for data nobody is using. Risk works the same way: one public bucket exposed all
  413 customer receipts.

## Next
Module 2: bring everything, the legacy server included, into my own Terraform.

## Stack
AWS (CloudFormation, S3, IAM, CloudFront, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, EBS) ¬∑
Claude Code ¬∑ AI agents ¬∑ Mermaid ¬∑ Git/GitHub

---
Fabian Brown ¬∑ https://www.linkedin.com/in/fabianbrowncloudnet/

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).

