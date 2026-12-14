---
name: krkn-config-skill
description: Turn plain-language Kubernetes or OpenShift chaos-test requests into minimal Krkn configuration and scenario YAML, using live upstream templates and read-only cluster discovery when a target context is provided.
---

# Krkn scenario configuration

Use this skill when a user wants a Krkn scenario translated into configuration they can run with Krkn. Treat config generation and scenario execution as separate tasks: producing YAML does not authorize applying workloads or running chaos.

## Use current upstream templates

Never use a local clone as the source for config or scenario template fields. Fetch current files from the public Krkn repository before choosing a scenario type or writing its YAML.

- Use the GitHub Contents API to inspect the relevant directories, for example `https://api.github.com/repos/krkn-chaos/krkn/contents/config?ref=main` and `https://api.github.com/repos/krkn-chaos/krkn/contents/scenarios?ref=main`. Query a nested scenario directory when needed.
- Fetch the selected file contents from the raw endpoint. For the default branch, the form is `https://raw.githubusercontent.com/krkn-chaos/krkn/refs/heads/main/<path>`; use `refs/heads/<branch>` or `refs/tags/<tag>` when the user specifies a ref. Example paths include `config/config_kubernetes.yaml` and `scenarios/kube/pod.yml`.
- Use the same ref for the root config template and scenario template. Do not fill missing fields from memory. If upstream cannot be reached or the selected files do not clarify a required field, tell the user what is missing and ask how they want to proceed.
- Mention the upstream ref and template paths used when presenting the generated files.
- For the run command, consult the current [krknctl documentation](https://krkn-chaos.dev/docs/krknctl/usage/) and the installed `krknctl` CLI, if available. Use `krknctl list available` and `krknctl describe <scenario>` to confirm the supported scenario name and its flags; do not infer these from the standalone Python YAML.

## Reconcile with the runner that will execute the config

Upstream templates describe the *shape* of the configuration, but the code that parses it may differ. When the scenario will be executed from a local Krkn checkout (for example via `run_kraken.py`), reconcile the generated config against that checkout before presenting it as runnable:

- Grep the local `run_kraken.py` for direct dictionary accesses such as `config["elastic"]`; every key found this way must exist in the generated root config even when the upstream template omits it. Add missing required sections with safe disabled defaults (for example `elastic: {enable_elastic: False}`).
- Confirm the scenario-type key under `chaos_scenarios` (for example `pod_disruption_scenarios` vs `pod_scenarios`) exists in the local plugin registry: check the `scenario_plugin_factory` and each plugin's config-key implementation (for example a `get_config_keys()` method) rather than trusting the upstream example key. Adjust the generated config to the key the local registry expects.
- Do not let this reconciliation widen scope: only add or rename keys the local runner requires; keep all scenario values as already decided.
- Report the checkout's version (for example `git describe --always`) next to the upstream ref used for templates so any drift is visible to the user.

When execution will use `krknctl` instead of a local checkout, this reconciliation is not needed; krknctl flags come from its own `describe` output.

When launching a local `run_kraken.py`, use the checkout's virtual environment if one exists (for example `.venv/bin/python`) rather than the system Python, to avoid dependency failures such as missing `pyfiglet`.

## Clarify the scenario before generating files

Translate the user's description into a specific Krkn plugin type and a bounded target. Use answers already present in the conversation; ask only for material details that remain unknown.

Resolve these details as needed for the requested plugin:

- The failure action and intended effect.
- The target cluster and, if relevant, the kubeconfig path and Kubernetes context.
- The target namespace and resource selector, such as pod name, label selector, namespace pattern, node name, or node label selector.
- The number of affected resources and scenario timing, including duration, timeout, recovery wait, and force or parallel options when applicable.
- Whether the user wants an existing workload targeted or a separate example workload to be defined.

Do not guess a broad or ambiguous selector, target the `default` namespace merely because it is a default, or infer that production workloads are safe to disrupt. If a read-only lookup finds multiple plausible targets, show the relevant names and labels and ask the user to choose. Ask concise follow-up questions until the action, target scope, and non-default behavior are clear. Do not generate the final config while a config-critical answer is pending. Use upstream defaults for optional values only when they fit the user's intent, and state which defaults you used.

## Discover cluster context safely

Use cluster discovery only when the user supplied a kubeconfig/context or explicitly asked to use the currently active cluster. Prefer a context named in the request. If a kubeconfig has multiple contexts and the user did not identify one, ask which one to use instead of choosing silently. If no kubeconfig was supplied, check `$KUBECONFIG` only when the user has asked to use the current environment; otherwise ask for the intended cluster context.

Use `kubectl` only for narrow, read-only discovery. Pass the selected kubeconfig and context explicitly. Inspect only the nodes, namespaces, pods, and labels needed to resolve the requested target; use concise columns or JSONPath rather than dumping full objects. Never read or print kubeconfig credentials, Secrets, tokens, certificates, or unrelated workload data. Do not apply manifests, delete or drain resources, or invoke Krkn during discovery.

If the required target cannot be identified from read-only queries, ask the user for its exact namespace/name or selector. Do not broaden the query or target set to force a match.

## Generate minimal, runnable configuration

- Follow the current upstream root config and scenario formats. Configure only the requested scenario type and its selected scenario file unless the user asks to combine scenarios.
- Use the output path the user requested. If none is specified, create a scenario-specific directory under the target Krkn repo's `runs/` directory, for example `runs/pod-disruption/`, and place both `config.yaml` and `scenario.yaml` there. Derive a short, readable slug from the scenario action/type; do not include cluster names or other sensitive context in it. Check for an existing directory before writing. Never overwrite existing run files; choose an unused descriptive suffix or ask the user if the intended path is unclear.
- Keep scenario file paths relative to the Krkn working directory expected by the runner. For the default `runs/<scenario-slug>/` layout, run from the Krkn repo root and reference the scenario as `runs/<scenario-slug>/scenario.yaml` in `config.yaml`. Use the kubeconfig path and context the user selected; do not copy kubeconfig contents into YAML.
- Use a dedicated namespace and unique label selector for an example workload when practical. If the user expects a runnable example but there is no matching workload, ask whether they want a manifest included; do not create it on the cluster.
- Write only the requested files in the requested workspace. Preserve unrelated configs and scenarios.
- Check YAML syntax and that referenced files and paths line up. Do not run a live chaos scenario as a validation step. Always recommend `krknctl` to execute a scenario; do not recommend the standalone Python build (`run_kraken.py`) as the normal run method. Build the exact `krknctl run <scenario-name> --kubeconfig <path> [scenario flags]` command from the current CLI description or docs, and state any needed working directory. If krknctl does not support the requested scenario, tell the user and ask how they want to proceed rather than silently falling back to Python.
- Be clear that `krknctl` runs a published scenario by name with CLI flags and does not consume the standalone `config.yaml` or scenario YAML generated here. Keep the generated YAML as requested config artifacts, and don't claim the krknctl command executes those files.

## Report the result

Summarize the selected plugin, kubeconfig/context (without secrets), target selectors, defaults, and files created. Include the upstream ref and source template paths. Provide the exact krknctl command and any required working directory, while keeping execution separate from config generation. State that krknctl does not consume the generated YAML. If any requirement remains unresolved, ask the next focused question instead of presenting a supposedly final config.
