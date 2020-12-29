In some cases, such as in the [PDS Registry App](https://github.com/NASA-PDS/pds-registry-app), it's handy to have one Roundup trigger another (see [issue #20](https://github.com/NASA-PDS/roundup-action/issues/20)). This is best done with what's termed "workflow dispatch", that is, a workflow that triggers another workflow¹. This page describes how to do just that.


## ⚙️ Configuration

In the source repository's `unstable-cicd.yaml` or `stable-cicd.yaml` file, add a new step to trigger the workflow in the target repository using the [Workflow Dispatch Action](https://github.com/benc-uk/workflow-dispatch). For example, the `stable-cicd.yaml` below contains a _new_ step that starts a workflow in another repository in the `NASA-PDS` organization called `spice-target-app`:

```yaml
jobs:
    stable-assembly:
        name: 🐴 Stable Assembly
        runs-on: ubuntu-latest
        steps:
            -
                name: 💳 Checkout
                uses: actions/checkout@v2
                with:
                    lfs: true
                    fetch-depth: 0
            -
                name: 🤠 Roundup
                uses: NASA-PDS/roundup-action@master
                with:
                    assembly: stable
                env:
                    ossrh_username: ${{secrets.OSSRH_USERNAME}}
                    ossrh_password: ${{secrets.OSSRH_PASSWORD}}
                    CODE_SIGNING_KEY: ${{secrets.CODE_SIGNING_KEY}}
                    ADMIN_GITHUB_TOKEN: ${{secrets.ADMIN_GITHUB_TOKEN}}
            # 🆕 The step below fires the "🐴 Stable Assembly" workflow in the NASA-PDS repository "spice-target-app":
            -
                name: 🔫 Trigger the Roundup in NASA-PDS's repository «spice-target-app»
                uses: benc-uk/workflow-dispatch@v1
                with:
                    workflow: 🐴 Stable Assembly
                    repo: NASA-PDS/spice-target-app
                    token: $${{secrets.ADMIN_GITHUB_TOKEN}}
```

Note that you specify the _name_ of the workflow, not the YAML filename, including any special characters². In addition, the `token` in the workflow dispatch step must have the `write` scope on the target repository. This is the case for the `ADMIN_GITHUB_TOKEN` in the `NASA-PDS` organization.

That's all there is to it!


## 📜 Notes

¹[Workflow dispatch is different from repository dispatch](https://docs.github.com/en/free-pro-team@latest/actions/reference/events-that-trigger-workflows#manual-events). This document uses workflow dispatch; for an alternative approach, see the [Repository Dispatch Action(https://github.com/peter-evans/repository-dispatch). Repository Dispatch requires modification to the target repository's workflows to accept new named events, though.

²If you're not sure how to type emoji on your system, copy and paste workflow names directly from the YAML files³.

³Hint for macOS users: ⌃⌘Space.
