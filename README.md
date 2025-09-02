# Template for Prefect deployments with GitHub Actions workflows and one-click agent deployment

The goal of this repository template is to make it easy for you to get started with Prefect. 

Ideally, you should be able to:

1. Clone this repository, or create your own repository from this template
2. Configure GitHub Actions secrets (AWS credentials and [Prefect Cloud v2](https://app.prefect.cloud/) API key)
3. Start the GitHub Actions workflow defined in [this YAML file](.github/workflows/ecs_prefect_agent.yml) 


## Note about ``containerDefinitions``

If setting a `task_definition`, `containerDefinitions`.name must be `prefect`. 
Otherwise, the new registered task definition will contain two separate containerDefinitions items and runs will fail.


## Note about S3 bucket

In this tutorial, I'm using a private bucket named ``prefect-orion``. You need to create your own bucket and add your bucket name to the required GitHub Actions workflow fields. 

## Note about the agent

When you start a Prefect agent on AWS ECS Fargate, allocate as much [CPU and memory](https://docs.aws.amazon.com/AmazonECS/latest/userguide/fargate-task-defs.html#fargate-tasks-size) as needed for your workloads. Your agent needs enough resources to appropriately provision infrastructure for your flow runs and to monitor its execution. Otherwise, your flow runs may [get stuck](https://github.com/PrefectHQ/prefect-aws/issues/156#issuecomment-1320748748) in a `Pending` state.
