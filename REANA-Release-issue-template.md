Prepare 0.8.X release PRs.

Test integration on many examples before merging and pushing images:
- [ ] Kubernetes

Test HTCondor/Slurm compute backends again:
- [ ] HTCondor (`reana-dev run-example -c DEMO -b htcondorcern --submit-only`)
- [ ] Slurm (`reana-dev run-example -c DEMO -b slurmcern --submit-only`)

Shared components:
- [ ] pytest-reana
- [ ] reana-commons
- [ ] reana-db

Cluster components:
- [ ] reana-job-controller
  - [ ] :whale: [reanahub/reana-job-controller](FIXME)
  - [ ] :whale: [reanahub/reana-job-controller-htcondorcern-slurmcern](FIXME)
- [ ] reana-message-broker
  - [ ] :whale: [reanahub/reana-message-broker](FIXME)
- [ ] reana-server
  - [ ] :whale: [reanahub/reana-server](FIXME)
- [ ] reana-ui
  - [ ] :whale: [reanahub/reana-ui](FIXME)
- [ ] reana-workflow-controller
  - [ ] :whale: [reanahub/reana-workflow-controller](FIXME)
- [ ] reana-workflow-engine-cwl
  - [ ] :whale: [reanahub/reana-workflow-engine-cwl](FIXME)
- [ ] reana-workflow-engine-serial
  - [ ] :whale: [reanahub/reana-workflow-engine-serial](FIXME)
- [ ] reana-workflow-engine-snakemake
  - [ ] :whale: [reanahub/reana-workflow-engine-snakemake](FIXME)
- [ ] reana-workflow-engine-yadage
  - [ ] :whale: [reanahub/reana-workflow-engine-yadage](FIXME)

Client components:
- [ ] reana-client

Helm chart:
- [ ] reana
- [ ] test researcher-oriented helm installation method.

Docs:
- [ ] www.reana.io update (`next` branch)
- [ ] docs.reana.io update (`next` branch)
- [ ] Blog posts:
  - [ ] Release 0.8.X