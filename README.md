# HereLiesAz Repository Starter

General-purpose starter for new HereLiesAz repositories.

This template deliberately contains **no executable GitHub Actions implementation**. Repository automation is selected from the central `HereLiesAz/workflows` catalog.

## Start here

1. Rename/update the repository metadata and this README.
2. Choose automation in `.github/workflow-request.yml`.
3. Reuse existing central workflows and secrets whenever possible.
4. If a capability is missing, submit a generalized workflow to `HereLiesAz/workflows`; do not create a one-off local implementation other than target CI.
5. Keep `version.properties` as the canonical project version state unless the repository has an established compatible version contract.

For framework-specific projects, prefer one of the dedicated templates:

- `HereLiesAz/android-app-template`
- `HereLiesAz/compose-multiplatform-template`
- `HereLiesAz/react-app-template`
- `HereLiesAz/gradle-library-template`

## Workflows

`.github/workflow-request.yml` records desired automation, not active bindings. Submit new non-CI implementations for [central review and onboarding](https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md). Ordinary CI runs in this repository; when adding CI, use the optional `HereLiesAz/workflows/.github/actions/ci-report@main` report step with `id-token: write`. The Worker routes admitted central workflows directly; reviewed CodeQL alone may overflow to the secondary executor. Releases and credentials stay primary. Do not add dispatch proxies or copy central secrets.

Read [workflow outcomes](.github/workflows/README.md) and [live progress](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions); use badge JSON for the exact execution and attempt, not the hand-off tracker. After cloning, verify the badge URL uses the new repository ID. Central archives follow the origin; local CI logs remain in native Actions.
