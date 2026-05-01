# Inline Agent Node — Implementation

Inline agent nodes embed an autonomous agent inside the flow project. Node type: `uipath.agent.autonomous`. The agent is bound to a local subdirectory via `inputs.source = <projectId>`. The node's BPMN type (`bpmn:ServiceTask`) and `serviceType` (`Orchestrator.StartInlineAgentJob`) come from the definition.

## Prerequisite — Scaffold the Inline Agent

The inline agent directory must exist before the flow node can reference it. Run from the solution directory (or pass an absolute path):

```bash
uip agent init "<FlowProjectDir>" --inline-in-flow --output json
```

This creates `<FlowProjectDir>/<projectId-uuid>/` with:

- `agent.json` — agent definition (model, prompts, schemas)
- `flow-layout.json` — empty `{}`
- `evals/eval-sets/` — empty
- `features/` — empty
- `resources/` — empty (add tool resource files here later)

**Record the returned `ProjectId`** — the flow node's `--source` flag (or `model.source` field for direct-JSON authoring) must match it exactly. The same UUID is also the subdirectory name and the `agent.json.projectId` value.

## Configure `agent.json`

`uip agent init --inline-in-flow` scaffolds `agent.json` with empty `messages[].content` by design — you must populate prompts before `flow validate` passes. Edit `<FlowProjectDir>/<projectId>/agent.json`:

1. Set `settings.model` (e.g., `"anthropic.claude-sonnet-4-6"`, `"gpt-4o-2024-11-20"`)
2. Set `settings.temperature`, `settings.maxTokens`, `settings.maxIterations`
3. Write system prompt in `messages[0].content` (must be non-empty) and rebuild `messages[0].contentTokens`
4. Write user prompt in `messages[1].content` (must be non-empty) and rebuild `messages[1].contentTokens`
5. Configure `inputSchema` and `outputSchema` if the agent needs structured I/O

Use `type: "simpleText"` with `rawString` for `contentTokens`:

```json
"contentTokens": [
  { "type": "simpleText", "rawString": "Your prompt text here" }
]
```

For detailed agent configuration (contentTokens format, model settings, resource files, tool bindings), use the `uipath-agents` skill.

## Registry Validation

Even though `uipath.agent.autonomous` is OOTB, validate it against the registry during Phase 2 to confirm the current product state:

```bash
uip maestro flow registry get uipath.agent.autonomous --output json
```

Confirm:

- Input port: `input`
- Output ports: `success`, `error`
- Artifact ports: `tool`, `context`, `escalation`
- `model.serviceType` — `Orchestrator.StartInlineAgentJob`
- `model.version` — `v2`
- `inputDefinition` — typically empty (prompts live in `agent.json`, not on the node)
- `outputDefinition.output.schema` — contains `content` (string)
- `outputDefinition.error.schema` — contains `code`, `message`, `detail`, `category`, `status`

## Adding / Editing

For step-by-step add, delete, and wiring procedures, see [editing-operations.md](../../editing-operations.md). Use the `--source` flag to bind the node to the inline agent during `node add`.

### Add the node via CLI

```bash
uip maestro flow node add <FlowName>.flow uipath.agent.autonomous \
  --source <PROJECTID_UUID> \
  --label "<LABEL>" \
  --position <X>,<Y> \
  --output json
```

`--source` populates `model.source` with the inline agent's `projectId` (the canonical canvas convention — the manifest declares `model.source: true` to signal this). The command automatically:

- Adds the node to `nodes` with a generated `id`
- Adds the definition to `definitions` (if not already present)
- The definition carries `model.serviceType: "Orchestrator.StartInlineAgentJob"` — propagated to the node's `model` block at write time

**Save the returned node ID** — you need it when wiring edges.

### Wire edges

```bash
# List nodes to get IDs
uip maestro flow node list <FlowName>.flow --output json

# Sequence input (upstream -> agent)
uip maestro flow edge add <FlowName>.flow <upstreamNodeId> <agentNodeId> \
  --source-port output --target-port input --output json

# Sequence output (agent success -> downstream)
uip maestro flow edge add <FlowName>.flow <agentNodeId> <nextNodeId> \
  --source-port success --target-port input --output json
```

Artifact ports (`tool`, `context`, `escalation`) connect to inline resource nodes rather than to sequence nodes — see the `uipath-agents` skill for the resource file format.

## JSON Structure

The inline-agent node carries `inputs`, `outputs`, `display`, AND a `model` block. The `model.source` is the canonical location for the agent's `projectId` UUID — that's where the canvas writes it and where the validator hydrates from. Leave `inputs` empty when authoring directly; the canvas/validator hydrates `inputs.systemPrompt`/`userPrompt` from `agent.json.messages[]` on load.

```json
{
  "id": "classifyIntent",
  "type": "uipath.agent.autonomous",
  "typeVersion": "1.0.0",
  "display": { "label": "Classify Intent" },
  "inputs": {},
  "outputs": {
    "output": {
      "type": "object",
      "description": "The return value of the agent",
      "source": "=result.response",
      "var": "output"
    },
    "error": {
      "type": "object",
      "description": "Error information if the agent fails",
      "source": "=result.Error",
      "var": "error"
    }
  },
  "model": {
    "source": "<projectId-uuid>",
    "type": "bpmn:ServiceTask",
    "serviceType": "Orchestrator.StartInlineAgentJob",
    "version": "v2",
    "context": [
      { "name": "_label", "type": "string", "value": "Classify Intent" },
      { "name": "name", "type": "string", "value": "Classify Intent" },
      { "name": "entryPoint", "type": "string", "value": "" }
    ]
  }
}
```

Notes:

- `model.source` — the inline agent's `projectId` UUID; must match the subdirectory name and `agent.json.projectId`. The validator hydrates prompts from the colocated `<projectId>/agent.json` at validate time. Putting the UUID at `inputs.source` instead leaves hydration short-circuited and surfaces as `[REQUIRED_FIELD] systemPrompt is required`.
- `inputs` stays empty in the source `.flow`. The canvas writes mirrored prompt fields to `inputs.systemPrompt` / `inputs.userPrompt` as a storage-backed mirror of `agent.json.messages[]` — the runtime reads `agent.json`, not the node `inputs`. For direct authoring, leave `inputs` empty and ensure `agent.json` carries the real prompts.
- `model` block carries the BPMN type, serviceType, version, and per-instance context templates from the definition. Unlike resource nodes (rpa, agentic-process, etc.), inline agents do not use process-style bindings (`resourceKey`, `folderPath`).

## Accessing Output

The agent's response is available downstream:

```javascript
// In a Script node after the agent
const response = $vars.classifyIntent.output.content;
return { classification: response };
```

- `$vars.{nodeId}.output.content` — the agent's text response
- `$vars.{nodeId}.error` — error details if the agent fails

## Tool / Context / Escalation Resources

Create resource files inside `<FlowProjectDir>/<projectId>/resources/<ResourceName>/resource.json`. Format is identical to standalone agent resources — see the `uipath-agents` skill for the `$resourceType`, `type`, and schema structure.

## Validate

Validate the inline agent definition, then the flow:

```bash
uip agent validate "<FlowProjectDir>/<projectId>" --inline-in-flow --output json
uip maestro flow validate <FlowName>.flow --output json
```

The agent validate step checks `agent.json`, `contentTokens`, schemas, and resource files. The flow validate step checks the node wiring and definitions. Both must pass before publishing.

## Directory Structure

```
<FlowProject>/
├── <FlowName>.flow
├── project.uiproj
├── <projectId-uuid>/               # Inline agent (folder name = projectId)
│   ├── agent.json                   # Agent definition
│   ├── flow-layout.json             # Empty: {}
│   ├── evals/
│   │   └── eval-sets/               # Empty
│   ├── features/                    # Empty
│   └── resources/                   # Tool resources (optional)
│       └── <ResourceName>/
│           └── resource.json
└── ...
```

## Debug

| Error | Cause | Fix |
| --- | --- | --- |
| `inputs.source` UUID does not match any subdirectory | Wrong `--source` value, or folder renamed | Set `--source` to the exact UUID of the inline agent directory; rename folder back to the UUID if renamed |
| Flow runs a different agent than expected | `inputs.source` points to a stale/leftover inline agent dir | Check subdirectory names — only one inline agent dir should correspond to each agent node |
| `Orchestrator.StartAgentJob` error at runtime | Wrong definition (published-agent definition attached to inline-agent node) | Replace the `definitions[]` entry with the one from `uip maestro flow registry get uipath.agent.autonomous --output json` — it carries `model.serviceType: "Orchestrator.StartInlineAgentJob"`. See [Replace a definition entry](#replace-a-definition-entry) for the exact mechanic |
| Prompts authored on `inputs.systemPrompt` / `inputs.userPrompt` get clobbered on next save | Those fields are a canvas-side mirror of `agent.json.messages[]` — `inputsToStorage` rewrites `agent.json` from the node, then `storageToInputs` rewrites the node from `agent.json` on next load | Author prompts in `agent.json.messages[]`; leave `inputs` empty for direct authoring |
| `flow validate` returns `[REQUIRED_FIELD] "systemPrompt" is required` and `[REQUIRED_FIELD] "userPrompt" is required` on an inline-agent node | Validator's hydration step short-circuited — typically because the `projectId` UUID is at `inputs.source` instead of `model.source` (canvas convention), or the `<projectId>/` directory is missing, or `agent.json.messages[]` has empty `content` | Verify `model.source = <projectId-uuid>` (NOT `inputs.source`); verify `<FlowDir>/<projectId>/agent.json` exists; verify `agent.json.messages[]` has non-empty `content` for both `system` and `user` roles. The validator will hydrate prompts from `agent.json` and pass once the canonical shape is in place. **Do not** insert placeholder strings into `inputs.systemPrompt`/`userPrompt` — they round-trip into `agent.json` via the storage bridge and corrupt the agent definition |
| `inputs.agentProjectId` unrecognized | Wrong field name | Use `inputs.source` — `agentProjectId` is not valid for inline agents |
| Inline agent rejected by `uip agent validate` | `entry-points.json` or `project.uiproj` present inside the inline agent dir | Delete those files — they belong only to standalone agent projects |
| Folder name is human-readable instead of UUID | Folder renamed after scaffolding | Rename to the original `projectId` UUID — the folder name must match `inputs.source` and `agent.json.projectId` |
| Agent runs but returns empty `output.content` | Missing or malformed `contentTokens` in `agent.json` | Rebuild `messages[].contentTokens` using `{ "type": "simpleText", "rawString": "..." }` entries; see `uipath-agents` for detail |

## Repair Recipes

Direct JSON repairs for scenarios that don't have a CLI shortcut (`uip maestro flow node update` does not exist — see [editing-operations-cli.md](../../editing-operations-cli.md) line 158). Recipes use the `python3` heredoc pattern from [editing-operations-json.md — Edit Tooling](../../editing-operations-json.md#edit-tooling); copy verbatim and substitute `<FILE>.flow`.

### Replace a definition entry

Use when the `definitions[]` entry for a node type is wrong, stale, or hand-written. The fix is always: re-fetch from the registry, splice into `definitions[]` matching on `nodeType`.

```bash
uip maestro flow registry get uipath.agent.autonomous --output json > /tmp/registry_response.json
python3 - <<'PY'
import json
new_def = json.load(open("/tmp/registry_response.json"))["Data"]["Node"]
flow = json.load(open("<FILE>.flow"))
for i, d in enumerate(flow["definitions"]):
    if d.get("nodeType") == "uipath.agent.autonomous":
        flow["definitions"][i] = new_def
        break
json.dump(flow, open("<FILE>.flow", "w"), indent=2)
PY
uip maestro flow validate <FILE>.flow --output json
```

Same pattern works for any node type — substitute the `nodeType` string in both the `registry get` command and the loop guard.

### Resolve a `[REQUIRED_FIELD] systemPrompt is required` validator error

The validator hydrates prompts from `<FlowDir>/<projectId>/agent.json` at validate time. When this error fires, hydration short-circuited. Check in order:

1. **UUID source key** — the `projectId` must be at `model.source`, not `inputs.source`:

    ```bash
    python3 - <<'PY'
    import json
    flow = json.load(open("<FILE>.flow"))
    for node in flow["nodes"]:
        if node.get("type") == "uipath.agent.autonomous":
            print("inputs.source:", node.get("inputs", {}).get("source"))
            print("model.source: ", node.get("model", {}).get("source"))
    PY
    ```

    If UUID is at `inputs.source`, move it to `model.source`:

    ```bash
    python3 - <<'PY'
    import json
    flow = json.load(open("<FILE>.flow"))
    for node in flow["nodes"]:
        if node.get("type") == "uipath.agent.autonomous":
            inputs = node.get("inputs") or {}
            uuid = inputs.pop("source", None)
            if uuid:
                node.setdefault("model", {})["source"] = uuid
    json.dump(flow, open("<FILE>.flow", "w"), indent=2)
    PY
    ```

2. **Subdirectory** — confirm `<FlowDir>/<projectId>/` exists and contains `agent.json`. If not, re-run `uip agent init "<FlowDir>" --inline-in-flow --output json`.

3. **Prompts in `agent.json`** — `agent init --inline-in-flow` scaffolds `agent.json` with empty `messages[].content` by design. Edit `messages[0].content` (system) and `messages[1].content` (user) to real prompts before validate. Rebuild `messages[].contentTokens` to match — `[{ "type": "simpleText", "rawString": "<your prompt text>" }]` per message. Validation passes once both `content` strings are non-empty.

> **Do not** patch `inputs.systemPrompt` / `inputs.userPrompt` on the node. The storage bridge writes node `inputs` back into `agent.json.messages[]` on every canvas save — placeholders inserted on the node corrupt the agent definition on the next round-trip.

## What NOT to Do

- **Do not put the `projectId` UUID at `inputs.source`** — the canonical canvas convention is `model.source`. The validator's prompt hydration step looks at `model.source` first; UUID at `inputs.source` leaves hydration short-circuited and produces a misleading `[REQUIRED_FIELD] systemPrompt is required` error. Match the manifest's `model.source: true` declaration.
- **Do not author prompts on `inputs.systemPrompt` / `inputs.userPrompt`** — those fields are a canvas-side mirror of `agent.json.messages[]`. The storage bridge (`inputsToStorage` / `storageToInputs`) round-trips between the two; whatever you write on the node will overwrite `agent.json.messages[]` on next save, then be overwritten by `agent.json` on next load. Author prompts in `agent.json.messages[]` only.
- **Do not use `inputs.agentProjectId` or `model.agentProjectId`** — use `inputs.source`.
- **Do not put a `model` block on the instance** — `serviceType`, BPMN type, and context live in the definition only (copied from the registry). A published-agent node's definition uses `Orchestrator.StartAgentJob`; an inline-agent node must use the `uipath.agent.autonomous` definition with `Orchestrator.StartInlineAgentJob`.
- **Do not create `entry-points.json` or `project.uiproj` inside the inline agent directory** — those belong only to standalone agent projects.
- **Do not name the inline agent folder with a human-readable name** — the folder name must be the `projectId` UUID.
- **Do not create `bindings_v2.json` entries for inline agent nodes** — inline agents do not use process-style bindings (no `resourceKey`, no `folderPath`).
