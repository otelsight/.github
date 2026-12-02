<h1><img src="https://otelsight.io/assets/brand/otelsight-tile-64.png" alt="" width="40" height="40" align="top"> otelsight</h1>

Unit tests for OpenTelemetry Collector pipeline configs, with the cost of every change on the pull request.

otelsight replays real telemetry through your OpenTelemetry Collector pipelines in CI and posts
the result on the pull request: which records are dropped, which attributes disappear, and what
it does to the bill.

- **Docs:** [otelsight.io](https://otelsight.io)
- **Install:** `brew install otelsight/tap/otelsight`, a container image, `.deb`/`.rpm` packages
  or `go install`: [all options](https://otelsight.io/install/)
- **CI:** a GitHub Action and a GitLab CI include, one comment per pull or merge request
