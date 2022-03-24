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

**Note**: NodeJS is included by default in runners but the following lets us target a specific version:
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
