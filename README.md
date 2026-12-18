# IdeaHub infrastructure: CloudFormation + Ansible + ECS Fargate

Infrastructure as code for **IdeaHub (Bright Ideas)**, a Django REST API with a Vue.js front end. One
command provisions the AWS infrastructure with CloudFormation, wires the new server into Ansible, and
Ansible configures the database server. The API runs as a container on ECS Fargate, with its database
credentials read from AWS Secrets Manager at deploy time.

Related repositories: [ideahub-django-api](https://github.com/IzoManuel/ideahub-django-api) (the API)
and [ideahub-vue-consumer](https://github.com/IzoManuel/ideahub-vue-consumer) (the front end).

## Architecture

```mermaid
flowchart LR
    dev["deploy.py (boto3)"] -->|create or update stack| cfn[CloudFormation stack<br/>ideahub-api-stack]
    cfn --> ec2["EC2 instance<br/>MySQL server"]
    cfn --> ecs["ECS cluster<br/>Fargate service"]
    cfn --> logs["CloudWatch Logs<br/>/ecs/ideahub (14 days)"]
    ecr[("ECR image<br/>ideahub-django-api")] --> ecs
    sm[("Secrets Manager<br/>DB user, password, name")] -.->|dynamic references| ecs
    dev -->|writes stack output PublicIP| inv[Ansible inventory]
    inv --> ans["ansible-playbook<br/>mysql role"]
    ans -->|install, secure, create DB and user| ec2
    ecs -->|"Django API :8000"| ec2
```

## What it builds

| Resource | Details |
|---|---|
| EC2 instance | Ubuntu, `t2.micro` by default (`t2.small` / `t2.medium` allowed), existing key pair and security group passed as parameters |
| MySQL server | Installed and configured by Ansible: root password set over the Unix socket, `bright_ideas` database, application user, network binding for the API |
| ECS cluster and service | One Fargate task (0.25 vCPU, 512 MB) running the API image from ECR on port 8000, public IP in the given subnets |
| Task definition | Container environment points `DB_HOST` at the EC2 instance; `DB_USER`, `DB_PASSWORD` and `DB_NAME` come from Secrets Manager (`{{resolve:secretsmanager:…}}`), never from the template |
| Log group | `/ecs/ideahub`, 14-day retention, `awslogs` driver |

## Repository layout

```
cloudformation-ideahub/
  templates/ideahub-api.yml   EC2 + ECS cluster, task definition, service, log group; outputs InstanceId and PublicIP
  scripts/deploy.py           create or update the stack, wait for completion, write the instance IP into the Ansible inventory
  scripts/validate.py         validate the template with the CloudFormation API
  scripts/delete.py           delete a stack: python delete.py <stack-name>
  requirements.txt
ansible-ideahub/
  ansible.cfg                 SSH user, key path, inventory, become, pipelining, free strategy
  inventory/hosts.ini         written by deploy.py
  playbook.yml                Vault-encrypted MySQL credentials, mysql role
  roles/mysql/                tasks, .my.cnf template, restart handler
```

## How deployment works

1. `deploy.py` reads the template, checks whether `ideahub-api-stack` exists, and calls
   `create_stack` or `update_stack` (a "no updates" response is handled), then waits on the matching
   CloudFormation waiter.
2. It reads the stack outputs and writes the instance's public IP into
   `ansible-ideahub/inventory/hosts.ini`, so Ansible always targets the server that was just built.
3. `ansible-playbook playbook.yml --ask-vault-pass` decrypts the MySQL credentials with Ansible Vault
   and runs the `mysql` role: installs MySQL and PyMySQL, starts and enables the service, sets the root
   password, saves it to a root-only `.my.cnf`, creates the `bright_ideas` database and application
   user, opens the bind address and restarts MySQL through a handler.

## Run it

Prerequisites: AWS CLI credentials for the target account, Python 3, Ansible, an EC2 key pair, a
security group, subnets, an ECR image and a Secrets Manager secret with the database fields.

```sh
cd cloudformation-ideahub
python3 -m venv venv && . venv/bin/activate
pip install -r requirements.txt

python3 scripts/validate.py
python3 scripts/deploy.py

cd ../ansible-ideahub
ansible-playbook playbook.yml --ask-vault-pass
```

Tear down with `python3 cloudformation-ideahub/scripts/delete.py ideahub-api-stack`.

Before using it in another account, replace the account-specific values: the default key pair, AMI and
security group in the template and in `deploy.py`, the subnets, the ECR image URI, the task execution
role ARN and the Secrets Manager secret name; set `private_key_file` in `ansible.cfg`; and re-encrypt
the playbook variables with your own Vault password (`ansible-vault encrypt_string`).

## Security notes

- No credentials in the repository: database credentials for the container come from Secrets Manager
  dynamic references, and the Ansible variables are Vault-encrypted.
- The root MySQL password is stored only in `/root/.my.cnf` with mode `0600`.
- MySQL listens on all interfaces so the Fargate task can reach it; access must be limited by the
  security group to the task's subnets.

## Possible next steps

- Move the database to RDS, or keep MySQL private and connect the task through the VPC only.
- Pass subnets, image tag, execution role and secret name as template parameters instead of fixed values.
- Put an Application Load Balancer in front of the Fargate service and output its DNS name.
- Run `validate.py` and `cfn-lint` in CI on every pull request.
