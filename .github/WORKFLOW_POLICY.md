# Workflow policy

Central automation is governed by [HereLiesAz/workflows policy](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_POLICY.md). Ordinary CI runs locally so testing is independent of controller availability.

## Rules

- New workflow implementations are submitted to the central workflows repository first.
- A new workflow must be generalized so another repository can use the same implementation through inputs/profile data.
- Repository names, package/application IDs, release names, branch names, paths, and service-specific settings must not be hard-coded when they can be inputs.
- Existing central/repository secrets must be reused whenever they satisfy the requirement.
- If a genuinely new secret is required, the submission must state:
  - the exact GitHub secret name;
  - what system/API it authenticates to;
  - what operation the workflow needs it for.
- A missing required secret must fail explicitly with its name and purpose.
- Target repositories keep controller-managed hand-off trackers, local CI and explicitly admitted local workflows, not copied central implementations or dispatch proxies. The signed Worker routes admitted work; reviewed CodeQL may use the dedicated secondary executor. Releases stay primary; never copy controller secrets to the secondary. Inspect origin outcome badges and Worker progress rather than polling or scheduling reporting workflows.

See `.github/workflow-request.yml` for the current menu and request shape.
