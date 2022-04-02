### Intro

Github Actions are a way to automate developer workflows for repositories hosted on the platform.

This workshop is intended for developers to learn how to set up a CI/CD pipeline using [Github Actions](https://github.com/features/actions). In the first part, we set up an action to automate a pull request workflow for a React app. In the second part, we will deploy the app to an AWS S3 bucket.

Probably the best way to do the workshop is to fork the [repo](https://github.com/rbarbazz/github-actions-workshop) and create feature branches for every step. That way you can make PRs and actually trigger the workflows you're creating.

### Resources

- The documentation is available [here](https://docs.github.com/en/actions)
- Events that trigger workflows [here](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
- You can test your actions locally by using [act](https://github.com/nektos/act) (requires Docker)

### PR Workflow

We first want to set up a workflow that will run every time a PR is opened and every time the author pushes more commits to the PR. It should run the lining, run the tests and build the app.

<details>
  <summary>Solution 1</summary>

The most straightforward solution:
```yaml
name: On Pull Request Workflow

on:
  pull_request:
    types: [opened, synchronize, reopened] # Target specific PR events

jobs:
  build:
    name: Lint, Test and Build
    runs-on: ubuntu-20.04 # We can also use "ubuntu-latest" for latest LTS version
    steps:
      - name: Checkout
        uses: actions/checkout@v3 # Checkout the code at the current commit
      - name: Install dependencies
        run: npm ci
      - name: Lint
        run: npm run lint
      - name: Test
        run: npm run test
      - name: Build
        run: npm run build
```
</details>

<details>
  <summary>Solution 2</summary>

This solution requires a bit more boilerplate but runs the jobs in parallel (observe the result [here](https://github.com/rbarbazz/github-actions-workshop/pull/1)):
```yaml
name: On Pull Request Workflow

on:
  pull_request:
    types: [opened, synchronize, reopened] # Target specific PR events

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-20.04 # We can also use "ubuntu-latest" for latest LTS version
    steps:
      - name: Checkout
        uses: actions/checkout@v3 # Checkout the code at the current commit
      - name: Install dependencies
        run: npm ci
      - name: Lint
        run: npm run lint

  test:
    name: Test
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Test
        run: npm run test

  build:
    name: Build
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
```

</details>

**Note:** NodeJS is included by default in runners but the following lets us target a specific version:
```yaml
      - name: Setup Node
        uses: actions/setup-node@v2
        with:
          node-version: 16
```

#### Bonus

Let's update the workflow so it also sends a notification on Slack with a link to the PR when the previous jobs have been completed.

<details>
  <summary>Solution</summary>

You will need to first create a Slack app and install it in your workspace. Then provide the channel ID and Slack bot token as secrets. Observe the result of this workflow [here](https://github.com/rbarbazz/github-actions-workshop/pull/2).

```yaml
name: On Pull Request Workflow

on:
  pull_request:
    types: [opened, synchronize, reopened] # Target specific PR events

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-20.04 # We can also use "ubuntu-latest" for latest LTS version
    steps:
      - name: Checkout
        uses: actions/checkout@v3 # Checkout the code at the current commit
      - name: Install dependencies
        run: npm ci
      - name: Lint
        run: npm run lint

  test:
    name: Test
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Test
        run: npm run test

  build:
    name: Build
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build

  notify:
    name: Notify
    runs-on: ubuntu-20.04
    needs: [lint, test, build]
    steps:
      - name: Post to a Slack channel
        id: slack
        uses: slackapi/slack-github-action@v1.18.0
        with:
          channel-id: ${{ secrets.CHANNEL_ID }} # Secrets are defined in the settings of your repository
          slack-message: "New PR event in ${{ github.repository }}\nLink: ${{ github.event.pull_request.html_url }}" # See all available context variables: https://docs.github.com/en/actions/learn-github-actions/contexts
        env:
          SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

</details>

### Deployment Workflow
For this second part, we'll want to create a Github Action that will lint, build, test and then deploy our React app to an S3 bucket when new commits are pushed to the `main` branch (PR or simple `git push`).

First, make sure that you have the [AWS CLI](https://aws.amazon.com/cli/) installed and that your profile is configured.

The following commands will create a bucket and a user with list and write permissions for this bucket:

```shell
# Create an S3 bucket to host our site
aws s3 mb s3://github-actions-workshop
aws s3api put-bucket-acl --bucket github-actions-workshop --acl public-read
aws s3 website s3://github-actions-workshop --index-document index.html

# Create a user to deploy
aws iam create-user --user-name github-actions-workshop

# Create user and permissions
aws iam create-policy --policy-name github-actions-workshop --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ListObjectsInBucket",
            "Effect": "Allow",
            "Action": ["s3:ListBucket"],
            "Resource": ["arn:aws:s3:::github-actions-workshop"]
        },
        {
            "Sid": "AllObjectActions",
            "Effect": "Allow",
            "Action": "s3:*Object*",
            "Resource": ["arn:aws:s3:::github-actions-workshop/*"]
        }
    ]
}' | grep 'Arn' | sed 's/[",]//g' > output.tmp
aws iam attach-user-policy --user-name github-actions-workshop --policy-arn `grep -o 'Arn: .*' output.tmp | sed 's/Arn: //g'`
aws iam create-access-key --user-name github-actions-workshop | grep 'AccessKeyId\|SecretAccessKey' | sed 's/[",]//g' >> output.tmp
```

The output is saved in an `output.tmp` file. You'll need it in the workflow and then to take everything down at the end.
The URL for the deployed site will look something like this: http://github-actions-workshop.s3-website-us-west-2.amazonaws.com/

**Note:** by default Github runners will have the AWS CLI included but `act` will not. You may include the following step to ensure `aws` is installed when you run the action locally:

```yaml
      - name: Install AWS CLI
        run: |
          curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
          unzip awscliv2.zip
          sudo ./aws/install
```

**Note:** in terms of security, the best option is to [configure OIDC](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services) in your AWS and then use [aws-actions/configure-aws-credentials@v1](https://github.com/aws-actions/configure-aws-credentials) with the `role-to-assume` parameter to create short lived credentials for every deployment.

<details>
  <summary>Solution</summary>

The most straightforward solution:
```yaml
name: Deployment Workflow

on:
  push:
    branches:
      - "solution"

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Lint
        run: npm run lint

  test:
    name: Test
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Test
        run: npm run test

  deploy:
    name: Build and Deploy
    runs-on: ubuntu-20.04
    needs: [lint, test]
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Deploy
        run: aws s3 sync build/ s3://github-actions-workshop --acl public-read
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-west-2
```
</details>

#### Bonus

Let's update the workflow so it also sends a notification on Slack every time a new deployment is triggered.

<details>
  <summary>Solution</summary>

The most straightforward solution:
```yaml
name: Deployment Workflow

on:
  push:
    branches:
      - "solution"

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Lint
        run: npm run lint

  test:
    name: Test
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Test
        run: npm run test

  deploy:
    name: Build and Deploy
    runs-on: ubuntu-20.04
    needs: [lint, test]
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Deploy
        run: aws s3 sync build/ s3://github-actions-workshop --acl public-read
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-west-2

  notify:
    name: Notify
    runs-on: ubuntu-20.04
    needs: [deploy]
    if: ${{ always() }}
    steps:
      - name: Post to a Slack channel
        id: slack
        uses: slackapi/slack-github-action@v1.18.0
        with:
          channel-id: ${{ secrets.CHANNEL_ID }}
          slack-message: "Latest deployment status for ${{ github.repository }}: ${{ needs.deploy.result }}"
        env:
          SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```
</details>

The above solution cannot be tested with `act` unfortunately. 
### Final steps

To delete all the previously created AWS resources, run the following:

```shell
# Delete the bucket
aws s3 rb s3://github-actions-workshop --force

# Delete the user and policy
aws iam delete-access-key --access-key-id `grep -o 'AccessKeyId: .*' output.tmp | sed 's/AccessKeyId: //g'` --user-name github-actions-workshop
aws iam detach-user-policy --user-name github-actions-workshop --policy-arn `grep -o 'Arn: .*' output.tmp | sed 's/Arn: //g'`
aws iam delete-user --user-name github-actions-workshop
aws iam delete-policy --policy-arn `grep -o 'Arn: .*' output.tmp | sed 's/Arn: //g'`
rm output.tmp
```