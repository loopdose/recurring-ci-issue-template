# GitHub issue template for recurring CI checks

Use **Recurring CI check** to plan a repeatable check before writing a new scorer. Describe the inputs, the decision rule and the expected result. The assignee compares a maintained implementation with local code and records the revision evaluated or why the alternative does not fit.

See the [MADR Confirmation example](examples/madr-confirmation.md#confirmation) for a routing release decision and the evidence to record for each queue.

## Create organization-wide defaults

If your organization needs a new community health repository, open [Use this template](https://github.com/loopdose/recurring-ci-issue-template/generate). Choose your organization as owner, name the new repository `.github` and select **Public**. The resulting repository includes this README and [the issue template](.github/ISSUE_TEMPLATE/recurring-ci-check.md) on its default branch.

## Add to an existing .github repository

Copy the [template file](.github/ISSUE_TEMPLATE/recurring-ci-check.md) into `.github/ISSUE_TEMPLATE/recurring-ci-check.md` on a branch of your organization's existing public `.github` repository. A maintainer can review the new file in a pull request. If that path already exists, compare the two files before making a change. Other templates can stay in place.

## Use the record from an existing project

Teams that document review practices in `CONTRIBUTING.md` can include the following paragraph. Adjust the destination folder to match the project.

> Recurring audit decisions go in `audits/`. The [audit record](https://github.com/loopdose/recurring-ci-issue-template/blob/08f4db4567602788a2229a9143f6722a165b052f/.github/ISSUE_TEMPLATE/recurring-ci-check.md) covers expected and actual scores, failed checks and reruns. If you reuse it, keep its [MIT notice](https://github.com/loopdose/recurring-ci-issue-template/blob/08f4db4567602788a2229a9143f6722a165b052f/LICENSE) with the copy.

## Verify the issue chooser

In a different repository owned by the organization, open **Issues → New issue**. Use a repository with Issues enabled and without its own valid issue templates or issue template configuration. Choose **Recurring CI check**. The draft should contain **Decision to reproduce** and **Implementation choice**. Close the draft when the preview is enough.

A repository with local templates or local issue template configuration uses its own chooser. To offer this option there, copy the same file alongside the existing templates. Future changes to the source repository must be reviewed separately by the adopting team. [GitHub's inheritance rules](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)

## License and reuse

This template and its documentation are available under the [MIT License](LICENSE). When copying the Markdown into an existing repository, include the copyright and permission notice from this license with your copy. You can keep it alongside the template or in your existing third-party notices file.
