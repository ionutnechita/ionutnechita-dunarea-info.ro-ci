# ionutnechita-dunarea-info.ro-ci

Jenkins pipelines for the dunarea-info.ro servers. Each pipeline is a
declarative `Jenkinsfile` that runs the same steps on every node through a
matrix with one cell per node.

| Pipeline | File | Trigger |
|----------|------|---------|
| Testing connectivity | `testing-connectivity/Jenkinsfile` | manual |
| Update Linux distribution | `update-linux-distribution/Jenkinsfile` | cron `H */11 * * *` and manual |

Neither pipeline takes build parameters. The node list (`dns1`, `dns2`,
`vpn1`, `jenkins1`) is the `NODE` axis at the top of each file; edit it
there to add or remove a server.

## Pipelines

### Testing connectivity

Checks that every node is online and reaches the internet. For each node it
checks out this repository, runs `ping -c 4 google.ro` and cleans the
workspace. The build fails if any node cannot ping and is aborted after 15
minutes, for example when a node is offline and no agent picks up its cell.

### Update Linux distribution

Runs `dnf update -y` on every node and reports to a Telegram chat. For each
node it:

1. sends an "update in progress" message,
2. runs `dnf update -y`, prints the output to the build log and sends up to
   3800 characters of it as a second message,
3. sends a success message, or a failure message with a link to the build
   when dnf exits with an error, and marks that cell as failed,
4. cleans the workspace.

A Telegram problem is logged but never fails the build. A message that
cannot be sent within 30 seconds is given up, not retried. The build is
aborted after 2 hours and does not run concurrently with itself.

The trigger `H */11 * * *` starts a build at a fixed minute of the hours 0,
11 and 22, so the gaps are 11, 11 and 2 hours. Use `H H/12 * * *` if two
evenly spaced runs a day are intended.

## Jenkins requirements

Agents:

- Four agents that match the labels or node names `dns1`, `dns2`, `vpn1`
  and `jenkins1`.
- `ping` on every agent; `dnf` and `curl` on every agent for the update
  pipeline (RHEL-family distributions).
- The agent user must be allowed to run `dnf update` directly. The pipeline
  does not call `sudo`, so in practice the agent runs as root.
- Outbound HTTPS access to `api.telegram.org` from the agents.

Plugins:

- Pipeline with Declarative Pipeline 1.5 or newer (for `matrix`)
- Git (for `checkout scm`)
- Credentials Binding (for `withCredentials`)
- Workspace Cleanup (for `cleanWs`)

Credentials, both of kind *Secret text*, for the update pipeline:

| ID | Content |
|----|---------|
| `telegram-bot-access-token` | Token of the Telegram bot, as issued by BotFather |
| `telegram-bot-access-chatid` | ID of the user or group chat that receives the messages (not another bot) |

Jobs: create one Pipeline job per file with *Pipeline script from SCM*,
this repository as the SCM and the path of the `Jenkinsfile` as script
path. The cron trigger is registered after the first run of the update job.

## Checking changes

There is no Jenkins instance attached to this repository. A change can be
syntax-checked against any Jenkins that has the plugins above with the
declarative linter:

```sh
curl -s -X POST -F "jenkinsfile=<update-linux-distribution/Jenkinsfile" \
    "$JENKINS_URL/pipeline-model-converter/validate"
```

The linter checks the pipeline structure and Groovy syntax only; it does not
run any step.
