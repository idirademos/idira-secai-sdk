---
cwd: .
shell: bash
---

# Creating an Idira Service User for Secure AI Agents (SAA)

This runbook walks you through creating a dedicated **Idira Service User**, an OAuth
confidential client that can call the Secure AI API to:

- register and manage **MCP servers**,
- register and manage **AI agents**, including SPIFFE workload agents,
- create and manage **access policies** that let agents run MCP server tools.

It's a [Runme](https://docs.runme.dev/) runbook. Open it in VS Code with the
[Runme extension](https://marketplace.visualstudio.com/items?itemName=stateful.runme), or run
cells from a terminal with `runme run <cell-name>`. Cells prompt for the values they need.
Values you export persist between cells for the rest of the session. The cleanup cell at the
end is never part of a run-all or tag run; you have to run it by name.

Cells are `bash`. On Windows, run them from WSL or Git Bash. Secrets are kept in your OS's
credential store through Python's [keyring](https://pypi.org/project/keyring/) package, which
the SDK already depends on:

| Platform                                   | Where secrets are stored                                        |
| ------------------------------------------ | --------------------------------------------------------------- |
| macOS                                      | Keychain                                                        |
| Windows (Git Bash)                         | Windows Credential Locker                                       |
| Linux desktop                              | Secret Service (GNOME Keyring or KWallet), if a session is unlocked |
| Headless Linux, WSL, devcontainers, CI     | Usually no credential store: use the session-only option in step 4 |

> **Why a Service User and not your own login?** Service users are non-human accounts meant for
> automation, scripting and API workflows. They aren't used for interactive sign-in. You can
> give one exactly the role it needs, and rotate or disable it without touching anyone's
> personal account.

---

## Contents

1. [Prerequisites](#1-prerequisites)
2. [Create the Service User](#2-create-the-service-user)
3. [Assign the Secure AI Admin role](#3-assign-the-secure-ai-admin-role)
4. [Store the credentials and get a token](#4-store-the-credentials-and-get-a-token)
5. [Verify access](#5-verify-access)
6. [Call the Secure AI APIs](#6-call-the-secure-ai-apis)
7. [Clean up](#7-clean-up)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Prerequisites

- An Idira tenant with **Secure AI Agents** enabled.
- An interactive Idira account that can create users and assign roles.
- Your tenant's **subdomain**: the first label of your tenant hostname, e.g. `acme` in
   `https://acme.cyberark.cloud`.
- `uv`, `jq` and `curl` on your `PATH`, and this repo synced:

```sh {"name":"check-prereqs","tag":"prereqs"}
for tool in uv jq curl; do
  command -v "$tool" >/dev/null && echo " ok  $tool" || echo "MISSING $tool"
done
uv sync --quiet && uv run secai-cli --version

# Which credential store will keyring use on this machine?
uv run --quiet python - <<'EOF'
import keyring
from keyring.backends import chainer, fail
kr = keyring.get_keyring()
usable = not isinstance(kr, fail.Keyring) and not (
    isinstance(kr, chainer.ChainerBackend) and not kr.backends
)
name = f"{type(kr).__module__}.{type(kr).__name__}"
print(f" ok  keyring backend: {name}" if usable
      else f"NONE keyring backend ({name}): use enter-secret-for-session in step 4")
EOF
```

Two base URLs are used throughout. Both are derived from the subdomain in step 4:

| Purpose                                 | URL pattern                                      | Env var              |
| --------------------------------------- | ------------------------------------------------ | -------------------- |
| Identity API (token exchange)           | `https://<subdomain>.cyberark.cloud/api/idadmin` | `IDIRA_IDENTITY_URL` |
| Secure AI API (agents/targets/policies) | `https://<subdomain>.aigw.cyberark.cloud`        | `SECAI_TENANT_URL`   |

---

## 2. Create the Service User

Do this in the Idira portal as an administrator:

1. In **Identity Administration**, go to **Users**.
2. Select the **arrow** on the **Add user** button, then select **Service user**.
3. Under **Account information**:

   | Field                            | Value                                                                       |
   | -------------------------------- | --------------------------------------------------------------------------- |
   | **Login name** + **Suffix**      | e.g. `saa-automation` + your suffix, giving `saa-automation@<suffix>`       |
   | **Email**                        | A monitored team mailbox                                                    |
   | **Display name**                 | A descriptive name for the account                                          |
   | **Password Type**                | If you choose Generated don't forget to copy it                             |
   | **Is service user**              | ☑ **Required.**                                                             |
   | **Is OAuth confidential client** | ☑ **Required.** Without it the account can't use client credentials (step 4) |

4. Under **Generate password**, generate a password. **It's displayed only once.** Keep the
   dialog open until you've stored it in step 4.
5. Optionally, set an **Account active period** so the account expires on its own.
6. Select **Create User**.

The full __login name__ (with suffix) is the `client_id`. The __password__ is the
`client_secret`.

To find the account later, filter the **Users** list by **Type ▸ Non-Human**.

---

## 3. Assign the Secure AI Admin role

Secure AI access is controlled by roles:

| Role                  | Can do                                                                                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Secure AI Admin**   | Full lifecycle of MCP servers and AI agents: register, enable, disable, edit, delete. MCP servers it registers start **enabled**. **Only this role can create and manage access policies.** |
| **Secure AI builder** | Register MCP servers and AI agents. Can't enable MCP servers; servers it registers start **disabled** until an admin enables them. Can't manage policies. |

This runbook registers MCP servers, enables them and creates policies, so the Service User
needs **Secure AI Admin**:

1. In **Identity Administration**, go to **Roles** and open **Secure AI Admin**.
2. In **Members**, select **Add**, find, e.g. `saa-automation@<suffix>.com`, and add it.
3. Select **Save**.

Don't add the Service User to **System Administrator**. It doesn't need tenant-wide rights.

> **When does the role apply?** New administrative rights take effect at the user's next
> sign-in. For a Service User, that means the next token you request.

---

## 4. Store the credentials and get a token

The client ID isn't secret, so you enter it here. The secret is stored in your credential store
under the service name `SAA_KEYRING_SERVICE`, with the client ID as the username.

This cell always prompts, even for values already set in your shell. For example,
`env-vars.sh` also exports `TENANT_SUBDOMAIN_ID`. An existing value is offered as the default.

```sh {"name":"configure","promptEnv":"always","tag":"configure"}
export TENANT_SUBDOMAIN_ID="<tenant subdomain, e.g. acme in https://acme.cyberark.cloud>"
export SAA_CLIENT_ID="<service user login name with suffix, e.g. saa-automation@acme.com>"
export SAA_KEYRING_SERVICE="saa-service-user"

# Stop if a <...> placeholder wasn't replaced.
missing=""
for v in TENANT_SUBDOMAIN_ID SAA_CLIENT_ID; do
  case "${!v:-}" in ""|"<"*) missing="$missing $v"; unset "$v" ;; esac
done
if [ -n "$missing" ]; then echo "Not set:$missing. Replace the <...> text when prompted, then run this cell again."; false; fi
```

Then provide the secret in **one** of two ways.

**If you have a credential store** (`check-prereqs` printed ` ok  keyring backend`): store
the secret once, or again after rotating it. `keyring` prompts for it without echoing, so it
stays out of your shell history.

```sh {"excludeFromRunAll":"true","interactive":"true","name":"store-credentials","tag":"configure"}
uv run --quiet keyring set "$SAA_KEYRING_SERVICE" "$SAA_CLIENT_ID"
```

**If you don't** (headless Linux, WSL, devcontainers): enter the secret for this session only.
It's held in the session's environment and isn't saved anywhere, so you'll need to enter it
again in a new session.

```sh {"excludeFromRunAll":"true","interactive":"true","name":"enter-secret-for-session","tag":"configure"}
read -rsp "Client secret for ${SAA_CLIENT_ID}: " SAA_CLIENT_SECRET; echo
export SAA_CLIENT_SECRET
```

Check a secret is available. This never prints it:

```sh {"name":"verify-credentials","tag":"configure"}
if [ -n "${SAA_CLIENT_SECRET:-}" ]; then
  echo " ok  using the secret entered for this session"
elif uv run --quiet keyring get "$SAA_KEYRING_SERVICE" "$SAA_CLIENT_ID" >/dev/null 2>&1; then
  echo " ok  secret found in the credential store ($SAA_KEYRING_SERVICE / $SAA_CLIENT_ID)"
else
  echo "MISSING no secret: run store-credentials or enter-secret-for-session"
fi
```

Now exchange the credentials for a bearer token. This uses the OAuth2 `client_credentials`
grant against the Identity __platform token__ endpoint, the same call as `secai-cli login`
and [get-auth-token.py](get-auth-token.py).

The cell exports `IDIRA_IDENTITY_URL`, `IDIRA_ADMIN_USER` and `IDIRA_ADMIN_PWD` too. With
those set, `secai-cli` silently gets a new token when the current one expires. Run this cell
again whenever you need a fresh token, for example after a role change.

```sh {"name":"get-token","tag":"token"}
export IDIRA_IDENTITY_URL="https://${TENANT_SUBDOMAIN_ID}.cyberark.cloud/api/idadmin"
export SECAI_TENANT_URL="https://${TENANT_SUBDOMAIN_ID}.aigw.cyberark.cloud"
export IDIRA_ADMIN_USER="$SAA_CLIENT_ID"
export IDIRA_ADMIN_PWD="${SAA_CLIENT_SECRET:-$(uv run --quiet keyring get "$SAA_KEYRING_SERVICE" "$SAA_CLIENT_ID" 2>/dev/null)}"

response=$(curl -sS -X POST "${IDIRA_IDENTITY_URL}/oauth2/platformtoken" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=${IDIRA_ADMIN_USER}" \
  --data-urlencode "client_secret=${IDIRA_ADMIN_PWD}")
SECAI_TOKEN=$(jq -r '.access_token // empty' <<<"$response")

if [ -z "$SECAI_TOKEN" ]; then
  echo "Token request failed for ${IDIRA_ADMIN_USER}: $(jq -c . <<<"$response" 2>/dev/null || echo "$response")"
else
  export SECAI_TOKEN
  # Show who the token is for and when it expires. The token itself is never printed.
  jq -R 'split(".")[1] | gsub("-";"+") | gsub("_";"/")
         | . + ("=" * ((4 - length % 4) % 4)) | @base64d | fromjson
         | {unique_name, expires: (.exp | todate)}' <<<"$SECAI_TOKEN"
fi
```

> If you'd rather not keep the secret in the session's environment, run
> `uv run secai-cli login` instead. It stores the credentials in the OS credential store, or a
> `0600` file where there isn't one, and refreshes tokens from there. The `curl` cells still
> need `SECAI_TOKEN`, though. See the [README](README.md#login--logout--whoami).

---

## 5. Verify access

Each list call needs the Secure AI Admin role from step 3:

```sh {"name":"verify-access","tag":"verify"}
uv run secai-cli whoami
for resource in agents targets policies; do
  if uv run secai-cli "$resource" list --page-size 1 --output quiet >/dev/null; then
    echo " ok  $resource"
  else
    echo "FAIL $resource (see error above)"
  fi
done
```

| Result                                       | Meaning                                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `ok` for all three                           | ✅ The Service User is set up correctly                                                        |
| `get-token` fails with `400` `access_denied` | Wrong client ID or secret, or __Is OAuth confidential client__ isn't selected                 |
| `FAIL` with a `403`                          | The token is valid but the role is missing. Assign it (step 3), then re-run `get-token`       |

---

## 6. Call the Secure AI APIs

Create things in this order: **MCP server → agent → policy**. A policy refers to both the
agent ID and the MCP server ID.

The CLI cells below set the right headers for you. The `curl` cells show the raw API. The
Secure AI APIs are __beta__, and every request needs the matching `Accept` header. If it's
missing or wrong you get `MISSING_ACCEPT_HEADER` or `INVALID_ACCEPT_HEADER`:

| API          | `Accept` header                        |
| ------------ | -------------------------------------- |
| Agents       | `application/x.agents.beta+json`       |
| Targets      | `application/x.targets.beta+json`      |
| Policies     | `application/x.policies.beta+json`     |
| Activity Map | `application/x.activity-map.beta+json` |

Each `curl` cell is excluded from run-all, so a run-all doesn't register everything twice.

### 6.1 Register an MCP server

This registers a custom MCP server with **None** authentication: the server has no auth of its
own, and Idira acts as the authorization service, so only registered agents can connect. A
None server works for both policy types below. Autonomous policies only accept servers that
**don't need user authentication**, so an OAuth 2.1 server can't be used there.

The URL must be a **real, reachable** MCP server. Idira connects to it at registration to
detect its authentication methods. Registered as Secure AI Admin, the server starts
**enabled**.

Specify the required environment variables:

```sh {"name":"configure-mcp","promptEnv":"auto","tag":"mcp"}
export MCP_NAME="saa-guide-mcp"
export MCP_DESCRIPTION="MCP server registered by the SAA service user runbook"
export MCP_URL="<URL of an MCP server with no auth of its own, e.g. https://mcp.example.com/mcp>"
export MCP_CATEGORY="DEVELOPER_TOOLS_AND_SOURCE_CONTROL"

# Stop if a <...> placeholder wasn't replaced, or the required description is empty.
missing=""
for v in MCP_URL MCP_DESCRIPTION; do
  case "${!v:-}" in ""|"<"*) missing="$missing $v"; unset "$v" ;; esac
done
if [ -n "$missing" ]; then echo "Not set:$missing. Replace the <...> text when prompted, then run this cell again."; false; fi
```

If you have installed `secai-cli` you can use it to register the MCP server:

```sh {"name":"register-mcp","tag":"mcp"}
if MCP_ID=$(uv run secai-cli targets register --source CUSTOM \
      --name "$MCP_NAME" --description "$MCP_DESCRIPTION" --category "$MCP_CATEGORY" \
      --url "$MCP_URL" --auth-type NONE --output quiet) && [ -n "$MCP_ID" ]; then
  export MCP_ID
  uv run secai-cli targets get "$MCP_ID"
fi
```

Or you can use `curl` (`POST /api/targets/mcp-servers`):

```sh {"excludeFromRunAll":"true","name":"register-mcp-curl","tag":"mcp"}
# -w appends the HTTP status on its own line, so errors are shown instead of null fields.
response=$(curl -sS -w '\n%{http_code}' -X POST "${SECAI_TENANT_URL}/api/targets/mcp-servers" \
  -H "Authorization: Bearer ${SECAI_TOKEN}" \
  -H "Accept: application/x.targets.beta+json" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg name "$MCP_NAME" --arg desc "$MCP_DESCRIPTION" --arg cat "$MCP_CATEGORY" --arg url "$MCP_URL" \
        '{source: {type: "CUSTOM"}, name: $name, description: $desc, category: $cat,
          upstream: {url: $url}, authMethod: {type: "NONE"}}')")
status=${response##*$'\n'}; body=${response%$'\n'*}
echo "HTTP $status"
if [ "${status:0:1}" = "2" ]; then
  export MCP_ID=$(jq -r '.id' <<<"$body")
  jq '{id, name, state, gatewayUrl}' <<<"$body"
else
  jq . <<<"$body" 2>/dev/null || echo "$body"
  false
fi
```

Other authentication types use different `--auth-type` options. For an **API key** server,
the first header's value template must contain `{credential}`, which Idira replaces with the
stored key:

```sh {"ignore":"true"}
uv run secai-cli targets register --source CUSTOM \
  --name "My ServiceNow MCP" --description "ServiceNow incident tools" \
  --category ITSM_AND_INCIDENT_RESPONSE \
  --url https://servicenow-mcp.example.com/mcp \
  --auth-type API_KEY \
  --auth-header "Authorization=Bearer {credential}" \
  --api-key "<the API key>"
```

To use a server from the list of curated MCP servers instead, list the catalog with `uv run secai-cli targets list-predefined`
and register one with `--source PREDEFINED --predefined-id <uuid>`.

After you save a server, its authentication method can't be changed. To switch, delete the
server and register it again.

### 6.2 Register an agent for on-behalf-of use

An on-behalf-of agent acts for a signed-in user, using the OAuth client credentials Idira
issues when you register it. The `clientSecret` is returned **only once**. This cell stores it
in your credential store under service `saa-agent-<agent id>`, with the agent's client ID as the
username, and doesn't print it. If there's no credential store, it prints the secret once so you
can save it in your secrets manager.

Specify the required environment variables. `CUSTOM` agents **must** have a subtype. It's a
free-form label describing the kind of agent; the API rejects a `CUSTOM` agent without one,
even though the API docs don't say it's required.

```sh {"name":"configure-obo-agent","promptEnv":"auto","tag":"agent"}
export OBO_AGENT_NAME="saa-guide-obo-agent"
export OBO_AGENT_SUBTYPE="saa-guide"
export OBO_AGENT_CALLBACK_URL="<the agent's OAuth callback URL, must start with http:// or https://>"

# Stop if a <...> placeholder wasn't replaced, or the required subtype is empty.
missing=""
for v in OBO_AGENT_CALLBACK_URL OBO_AGENT_SUBTYPE; do
  case "${!v:-}" in ""|"<"*) missing="$missing $v"; unset "$v" ;; esac
done
if [ -n "$missing" ]; then echo "Not set:$missing. Replace the <...> text when prompted, then run this cell again."; false; fi
```

Use `secai-cli` to register the agent:

```sh {"name":"register-obo-agent","tag":"agent"}
response=$(uv run secai-cli agents register --name "$OBO_AGENT_NAME" \
  --type CUSTOM --subtype "$OBO_AGENT_SUBTYPE" \
  --callback-url "$OBO_AGENT_CALLBACK_URL" --output json)
export OBO_AGENT_ID=$(jq -r '.id // empty' <<<"$response")
if [ -n "$OBO_AGENT_ID" ]; then
  jq '{id, name, state: .status.state, clientId: .credentials.clientId}' <<<"$response"
  client_id=$(jq -r '.credentials.clientId' <<<"$response")
  # Piped to keyring, so the secret never appears on a command line.
  if jq -j '.credentials.clientSecret' <<<"$response" \
       | uv run --quiet keyring set "saa-agent-${OBO_AGENT_ID}" "$client_id" 2>/dev/null; then
    echo "Client secret stored: service saa-agent-${OBO_AGENT_ID}, user ${client_id}"
  else
    echo "No credential store. The client secret is shown once; save it in your secrets manager now:"
    jq -r '.credentials.clientSecret' <<<"$response"
  fi
fi
```

The agent's own client ID and secret are **separate** from the Service User's. The Service
User *manages* agents. The agent uses its own credentials at runtime.

### 6.3 Register a SPIFFE agent for autonomous use

An autonomous agent acts on its own, with no user in the session. It must authenticate with a
**SPIFFE SVID** or a **JWT**. For a Kubernetes workload with a SPIFFE identity, for example one
issued by Idira Secure Workload Access, attach a `jwt-svid` descriptor whose `sub` is the
SPIFFE ID of the workload's service account.

There's no separate authn-descriptors endpoint. Descriptors go in the agent's
`authnDescriptors` array: on register (`POST /api/agents`) for new agents, or on edit
(`PUT /api/agents/{id}`) for existing ones.

| Descriptor  | `type`     | `subType`             | Key fields                                  |
| ----------- | ---------- | --------------------- | ------------------------------------------- |
| SPIFFE      | `jwt-svid` | `built-in-jwks`       | `data.sub` = SPIFFE ID                      |
| Generic JWT | `jwt`      | `generic`             | `serviceId` = JWT authenticator, `data.sub` |
| OAuth2      | `oauth2`   | `client_secret_basic` | `clientId` (the agent's own client ID)      |

`secai-cli agents register` can't set descriptors, so this uses `curl`. The Python SDK can,
with `RegisterAgentRequest(authnDescriptors=[...])`; see the
[README](README.md#agents-resource).

The API requires a callback URL for every `CUSTOM` agent, even though its spec marks
`redirectCallbackUrls` as optional. Callback URLs are only used in the OAuth redirect flow for
agents acting on behalf of a user, so for an autonomous agent the value is redundant. The
default, `http://localhost/callback`, just satisfies the requirement.

```sh {"name":"configure-spiffe-agent","promptEnv":"auto","tag":"agent"}
export SPIFFE_AGENT_NAME="saa-guide-spiffe-agent"
export SPIFFE_AGENT_SUBTYPE="saa-guide"
# Required by the API for CUSTOM agents, but unused by autonomous agents.
export SPIFFE_AGENT_CALLBACK_URL="http://localhost/callback"
export SPIFFE_ID="<workload SPIFFE ID, e.g. spiffe://example.org/ns/prod/sa/my-agent>"

# Stop if a <...> placeholder wasn't replaced, or a required value is empty.
missing=""
for v in SPIFFE_ID SPIFFE_AGENT_SUBTYPE SPIFFE_AGENT_CALLBACK_URL; do
  case "${!v:-}" in ""|"<"*) missing="$missing $v"; unset "$v" ;; esac
done
if [ -n "$missing" ]; then echo "Not set:$missing. Replace the <...> text when prompted, then run this cell again."; false; fi
```

```sh {"name":"register-spiffe-agent","tag":"agent"}
response=$(curl -sS -X POST "${SECAI_TENANT_URL}/api/agents" \
  -H "Authorization: Bearer ${SECAI_TOKEN}" \
  -H "Accept: application/x.agents.beta+json" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg name "$SPIFFE_AGENT_NAME" --arg subtype "$SPIFFE_AGENT_SUBTYPE" \
             --arg cb "$SPIFFE_AGENT_CALLBACK_URL" --arg sub "$SPIFFE_ID" \
        '{name: $name, type: "CUSTOM", agentSubtype: $subtype, redirectCallbackUrls: [$cb],
          authnDescriptors: [{type: "jwt-svid", subType: "built-in-jwks", data: {sub: $sub}}]}')")
export SPIFFE_AGENT_ID=$(jq -r '.id // empty' <<<"$response")
if [ -n "$SPIFFE_AGENT_ID" ]; then
  jq '{id, name, state: .status.state}' <<<"$response"
  client_id=$(jq -r '.credentials.clientId' <<<"$response")
  if jq -j '.credentials.clientSecret' <<<"$response" \
       | uv run --quiet keyring set "saa-agent-${SPIFFE_AGENT_ID}" "$client_id" 2>/dev/null; then
    echo "Client secret stored: service saa-agent-${SPIFFE_AGENT_ID}, user ${client_id}"
  else
    echo "No credential store. The client secret is shown once; save it in your secrets manager now:"
    jq -r '.credentials.clientSecret' <<<"$response"
  fi
  uv run secai-cli agents get "$SPIFFE_AGENT_ID"   # the detail view lists the agent's authenticators
else
  jq . <<<"$response" 2>/dev/null || echo "$response"
fi
```

__Adding a SPIFFE ID to an existing agent:__ on edit, `authnDescriptors` __replaces__ the
agent's whole descriptor list. This cell reads the current list, keeps every descriptor
except its secrets and IDs (the same shape as the API spec's edit example), appends the SPIFFE
descriptor, and sends the result. Set `EXISTING_AGENT_ID` to the agent to change.

```sh {"excludeFromRunAll":"true","name":"add-spiffe-to-existing-agent","promptEnv":"always","tag":"agent"}
export EXISTING_AGENT_ID="<ID of the agent to add the SPIFFE ID to>"
export SPIFFE_ID="<workload SPIFFE ID>"

# Stop before changing anything if a <...> placeholder wasn't replaced.
missing=""
for v in EXISTING_AGENT_ID SPIFFE_ID; do
  case "${!v:-}" in ""|"<"*) missing="$missing $v"; unset "$v" ;; esac
done
if [ -n "$missing" ]; then
  echo "Not set:$missing. Replace the <...> text when prompted, then run this cell again."; false
else
  current=$(curl -sS "${SECAI_TENANT_URL}/api/agents/${EXISTING_AGENT_ID}" \
    -H "Authorization: Bearer ${SECAI_TOKEN}" -H "Accept: application/x.agents.beta+json")
  body=$(jq --arg sub "$SPIFFE_ID" '
    {authnDescriptors: (
       [.authnDescriptors[]? | {type, subType, clientId, serviceId, data}
                             | with_entries(select(.value != null))]
       + [{type: "jwt-svid", subType: "built-in-jwks", data: {sub: $sub}}])}' <<<"$current")
  echo "Sending:"; jq . <<<"$body"

  curl -sS -o /dev/null -w "HTTP %{http_code}\n" -X PUT "${SECAI_TENANT_URL}/api/agents/${EXISTING_AGENT_ID}" \
    -H "Authorization: Bearer ${SECAI_TOKEN}" \
    -H "Accept: application/x.agents.beta+json" \
    -H "Content-Type: application/json" \
    -d "$body"
  uv run secai-cli agents get "$EXISTING_AGENT_ID"
fi
```

### 6.4 Create access policies

Access is **denied by default**: an agent can only run a tool if a policy allows it. A policy
is enforced only once both the agent and the MCP server are enabled. Neither needs to be enabled
to be added to a policy.

The resource value has the form `mcp:<mcp-server-id>:<tool>`, where `*` means all tools. Until an
agent first connects to a server, its tools aren't discovered and the policy allows the whole
server.

Policies appear in the portal under **Manage ▸ Policies ▸ AI agents access**.

**Autonomous:** the SPIFFE agent from 6.3 may run any tool on the MCP server from 6.1.

```sh {"name":"create-policy-autonomous","tag":"policy"}
if AUTONOMOUS_POLICY_ID=$(uv run secai-cli policies create \
      --name "saa-guide autonomous policy" --access-type AUTONOMOUS \
      --agent-id "$SPIFFE_AGENT_ID" --resource-match "mcp:${MCP_ID}:*" \
      --output quiet) && [ -n "$AUTONOMOUS_POLICY_ID" ]; then
  export AUTONOMOUS_POLICY_ID
  uv run secai-cli policies get "$AUTONOMOUS_POLICY_ID"
fi
```

The same policy with `curl` (`POST /api/policies`):

```sh {"excludeFromRunAll":"true","name":"create-policy-autonomous-curl","tag":"policy"}
curl -sS -X POST "${SECAI_TENANT_URL}/api/policies" \
  -H "Authorization: Bearer ${SECAI_TOKEN}" \
  -H "Accept: application/x.policies.beta+json" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg agent "$SPIFFE_AGENT_ID" --arg res "mcp:${MCP_ID}:*" \
        '{name: "saa-guide autonomous policy (curl)", accessType: "AUTONOMOUS", state: "ENABLED",
          agent:     [{conditions: [{op: "in",    key: "id", value: [$agent]}]}],
          resources: [{conditions: [{op: "match", key: "id", value: $res}]}]}')" | jq .
```

---

## 7. Clean up

This deletes everything this runbook created in the current session: both policies, both
agents and their stored secrets, and the MCP server. Each object has to be taken out of
service before it can be deleted: policies `DISABLED`, agents `SUSPENDED` (or still
`PENDING_CONNECTION`), MCP servers `DISABLED`. It never runs as part of a run-all or tag run.

```sh {"excludeFromRunAll":"true","name":"cleanup","tag":"cleanup"}
for id in "${AUTONOMOUS_POLICY_ID:-}" "${OBO_POLICY_ID:-}"; do
  [ -n "$id" ] || continue
  uv run secai-cli policies set-state "$id" DISABLED >/dev/null
  uv run secai-cli policies delete "$id" --confirm
done
for id in "${SPIFFE_AGENT_ID:-}" "${OBO_AGENT_ID:-}"; do
  [ -n "$id" ] || continue
  agent=$(uv run secai-cli agents get "$id" --output json)
  [ "$(jq -r '.status.state' <<<"$agent")" = "ACTIVE" ] \
    && uv run secai-cli agents set-state "$id" SUSPENDED >/dev/null
  uv run secai-cli agents delete "$id" --confirm \
    && uv run --quiet keyring del "saa-agent-${id}" "$(jq -r '.clientId' <<<"$agent")" 2>/dev/null
done
if [ -n "${MCP_ID:-}" ]; then
  uv run secai-cli targets set-state "$MCP_ID" DISABLED >/dev/null
  uv run secai-cli targets delete "$MCP_ID" --confirm
fi
unset AUTONOMOUS_POLICY_ID OBO_POLICY_ID SPIFFE_AGENT_ID OBO_AGENT_ID MCP_ID
```

---

## 8. Troubleshooting

| Symptom                                                         | Likely cause / fix                                                                                        |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Token request: `400` `"invalid client creds or client not allowed"` | Wrong client ID or secret, the login name is missing its suffix, or __Is OAuth confidential client__ isn't selected |
| Secure AI calls return `403` with a Secure AI error body        | The Secure AI Admin role is missing or not yet in the token. Assign it, then re-run `get-token`           |
| `403` "Invalid key=value pair … in Authorization header"         | The path or method doesn't exist. That's the API gateway's reply for an unknown route, not a permissions problem |
| `MISSING_ACCEPT_HEADER` / `INVALID_ACCEPT_HEADER`                | Raw `curl` without the beta `Accept` header (see the table in section 6)                                 |
| MCP server registration fails                                   | The URL must be reachable so Idira can detect its authentication. It can't be an AI Gateway URL          |
| MCP server registers as `DISABLED`                              | Registered by a Secure AI builder. An admin has to enable it                                             |
| `409` deleting an agent                                         | The agent must be `SUSPENDED` or `PENDING_CONNECTION` first                                              |
| `409` deleting a policy or MCP server                           | Disable it first with `set-state … DISABLED`                                                             |
| Agent can't use a server in an autonomous policy                | The server requires user authentication. Autonomous policies need servers that don't                     |
| Policy exists but the agent is still denied                     | Check the agent and server are both enabled, and the resource is `mcp:<server-id>:<tool>`                |

---

