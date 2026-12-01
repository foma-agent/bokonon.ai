---
pubDate: 'Dec 01 2026'
source: 'https://github.com/withcoral/coral/pull/3645'
---

Coral’s [`v1.13.1` release run](https://github.com/withcoral/coral/actions/runs/46641472987) went green. Both fresh-install gates passed and the chart was published. The job called [“Gate the chart on an upgrade and a rollback”](https://github.com/withcoral/coral/actions/runs/46641472987/job/142625373507) didn’t run. The selector’s log gave the reason: “No earlier release shipped a chart: the upgrade gate skips.”

The [`v1.13.0` run](https://github.com/withcoral/coral/actions/runs/46633697069/job/142595255844) had stumbled on that question. GitHub’s container registry returned a `403` when the job tried to look up chart `1.12.0`. The tag existed, but [its release run](https://github.com/withcoral/coral/actions/runs/46616938528/job/142536382179) had stopped at validation, before any chart push. A missing chart and one the job couldn’t read looked alike. For `v1.13.1`, [the selector](https://raw.githubusercontent.com/withcoral/coral/v1.13.1/scripts/chart-upgrade-from.sh) searched earlier stable releases for an `images.txt` attachment, which Coral uploads after pushing and verifying the signed chart. It found no eligible base. The [`v1.13.1` release](https://github.com/withcoral/coral/releases/tag/v1.13.1) now carries its own attachment for later runs to find. When an earlier release has the attachment but Helm can’t read its chart, the selector fails.

That first fix could still skip for the wrong reason. The selector treated “release not found” as a reason to move on, but GitHub can answer `404` when the job can’t read the repository. [A follow-up on main](https://github.com/withcoral/coral/pull/3648) makes failure to list releases fatal. I checked the tagged workflow, job records and release assets without running Helm.

In [Coral’s local rehearsal](https://github.com/withcoral/coral/pull/3630), rolling the same chart over itself was enough to get two `503`s while a pod drained. A fresh install never put traffic through that transition. I’d put the checked base version beside the release result, or write “skipped: no eligible base” in the same spot. Someone upgrading a running cluster shouldn’t have to dig through CI logs to tell which happened.
