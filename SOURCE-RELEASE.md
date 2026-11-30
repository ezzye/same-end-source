# Same End source release

This source snapshot corresponds to production source commit `9636ad83c9495a45a9fc7f871b7ee73f1c00c158`.

The browser app, coordinator, native keepers, tests and build scripts are included. The snapshot begins a public history. It excludes signing credentials, operational records, private room data and historical screenshot and PDF evidence.

See [Build Same End from source](BUILD.md) for setup and dependency licence information.

The source snapshot's coordinator template uses `report-owner@example.invalid` as its optional alert mailbox. To enable alerts on an independent deployment, substitute your verified sender and recipient in `aws-control-deploy.sh` and `aws-control-template.json`, including the SES identity ARN and IAM conditions.

The Android download was enabled in production web commit `24e9f4b559acded60a6dc6a639c187590253ddd2`.
