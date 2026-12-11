---
title: Troubleshoot connector configuration and permission failures in Azure Logic Apps
description: Troubleshoot connector configuration and permission failures in Azure Logic Apps. Diagnose connection references, targets, and artifacts, then follow the repair steps.
ms.service: azure-logic-apps
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.topic: troubleshooting
ms.date: 12/11/2026
ai-usage: ai-assisted
---

# Troubleshoot connector configuration and permission failures in Azure Logic Apps

## Summary

Connector configuration and permission failures in Azure Logic Apps occur when a deployment points to the wrong connection or target, uses configuration that the selected operation doesn't support, or omits required parameters and integration artifacts. Use this guide to separate those problems from connector-specific permission failures and from general identity or network failures, and to find the right repair.

Use this guide for Consumption workflows and Windows-based Standard logic apps that use SQL, Service Bus, SAP, Office 365 Outlook, Event Grid, or X12 operations. The Standard commands target the production site, not a deployment slot or a hybrid deployment.

## Symptoms

- An action or trigger fails after deployment to a different environment, but worked before deployment.
- Validation reports `InvalidTemplate`, an undefined connection reference, or a missing workflow parameter.
- SQL reports an incorrect database, missing object, or `SELECT permission denied` or `EXECUTE permission denied`.
- Service Bus reports a missing messaging entity or that `Listen` or `Send` claims are required.
- An SAP operation identifies a missing RFC authorization, schema, or destination setting.
- An Office 365 Outlook operation fails with `ErrorSendAsDenied`, or the connection reports an OAuth error such as `invalid_grant`.
- An Event Grid trigger fails while creating its event subscription.
- An X12 operation can't find the named agreement or schema.

Error wording varies by connector version. Retain the complete error code, message, operation name, and UTC timestamp rather than diagnosing from an HTTP status alone.

## Prerequisites

- **Permissions required:** Reader on the logic app and referenced API connections for resource inspection. Reading Standard workflow files, workflow history, or app-setting names can require additional `Microsoft.Web` actions; use an approved custom role or an existing authorized operator. Reading Consumption run history requires the corresponding workflow history read actions. Reader on the target resource is separate from permission to perform connector operations against it.
- **Repair permissions:** An approved deployment identity with write access to every resource in the repair template. Deploying a Standard ZIP requires site deployment permission. Only [Correct Event Grid subscription permissions](#correct-event-grid-subscription-permissions) requires permission to create role assignments, such as Role Based Access Control Administrator at the event source scope.
- **Tools:** Azure CLI 2.x and Bash with `jq`. Use Bash in Azure Cloud Shell. Sign in before running the commands. Core CLI command syntax was checked with Azure CLI 2.94.1; no Logic Apps extension is required.
- **Before changing configuration:** Have the approved release's ARM JSON template and its environment-specific parameter file. For Standard, also have the complete approved application ZIP. A repair can restore a last-known-working release or deploy a reviewed correction. Don't use another environment's parameters, export masked secrets as deployment values, or assume a ZIP includes Azure app settings.
- **Know the intended target:** Record the expected SQL server/database/object, Service Bus namespace/entity, SAP system/client/destination, mailbox, Event Grid event source, or X12 agreement/identities from your deployment record. A resource's existence doesn't prove that it is the intended resource.

| Variable | Description | Example |
|---|---|---|
| `$SUBSCRIPTION` | Subscription containing the logic app | Subscription GUID |
| `$RG` | Resource group containing the logic app | `rg-integrations-prod` |
| `$RESOURCE_NAME` | Consumption resource name or Standard site name | `orders-prod` |
| `$TIER` | Hosting model, entered exactly as shown | `consumption` or `standard` |
| `$WORKFLOW_NAME` | Workflow folder name within a Standard site; not needed for Consumption | `ProcessOrders` |
| `$EVIDENCE_PATH` | Relative path to one failed action or trigger history, or `validation` | `runs/08500000000000000000000000000CU00/actions/Get_rows` |
| `$VERIFY_PATH` | Relative path to a new, post-repair action or trigger history | `runs/08500000000000000000000000001CU00/actions/Get_rows` |
| `$CONNECTION_KEY` | Connection alias referenced by the failed operation, not necessarily the Azure connection resource name | `sql` |
| `$CONNECTION_KIND` | Standard connection collection to inspect | `managed` or `builtin` |
| `$TARGET_ID` | Full ARM ID of the intended database, messaging entity, or Event Grid event source | Copy from that resource's JSON view |
| `$EVENT_SUBSCRIPTION_NAME` | Event Grid subscription name selected by the trigger | `orders-created` |
| `$INTEGRATION_ACCOUNT_ID` | Full ARM ID of the integration account actually selected by the workflow or connection | Copy from the deployed configuration |
| `$ARTIFACT_KIND` | Integration account collection containing the named missing artifact | `agreements`, `schemas`, `maps`, or `partners` |
| `$ARTIFACT_NAME` | Exact artifact resource name named in the error or deployment | `PartnerA-X12` |
| `$APPSETTING_NAME` | Standard app-setting name referenced by an expression | `SqlServerName` |
| `$TEMPLATE_FILE` | Local path to the approved, resource-group-scoped ARM JSON repair template | `/home/user/repair/main.json` |
| `$PARAMETERS_FILE` | Local path to that release's production ARM deployment parameter file | `/home/user/repair/prod.parameters.json` |
| `$ZIP_FILE` | Standard only: complete approved application ZIP, not a single workflow | `/home/user/repair/logicapp.zip` |
| `$PRINCIPAL_ID` | Object ID of the identity in the Event Grid connector's authorization error; not automatically the logic app identity | Object GUID |
| `$PRINCIPAL_TYPE` | Type of that identity | `User` or `ServicePrincipal` |

> [!TIP]
> Each script prompts for required values and caches them for the Bash session. To change a cached value, use Bash `unset` followed by its variable name, and rerun the block. Each block derives its own resource paths.

> [!IMPORTANT]
> Run outputs and workflow files can contain business data or credentials. Inspect them privately. Don't paste raw files, signed input/output links, connection strings, tokens, or app-setting values into a support request. An AI agent must obtain explicit approval before every marked write operation; reaching a resolution isn't approval.

---

## Diagnostic steps

> **These steps are read-only. They don't make any changes to your environment.**

Read-only history inspection doesn't send email, consume a Service Bus message, or execute a SQL statement. Don't select **Resubmit**, **Run trigger**, or a connector test that performs business operations while collecting evidence.

### Inspect the deployed workflow

**What this check does:** The deployed hosting model, workflow definition, connection aliases, parameter names, and workflow health. This check shows the configuration in Azure, not an unverified local project.

#### Run this command

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
fi

(
  case "$TIER" in
    consumption)
      WORKFLOW_ID="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME"
      URL="$WORKFLOW_ID?api-version=2016-06-01"
      ;;
    standard)
      SITE_ID="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME"
      URL="$SITE_ID/workflows/$WORKFLOW_NAME?api-version=2024-11-01"
      ;;
    *) printf 'Enter consumption or standard; clear TIER and rerun.\n'; exit 1 ;;
  esac
  DOC=$(az rest --method get --url "$URL" \
    --subscription "$SUBSCRIPTION" --output json) || exit 1
  printf '%s\n' "$DOC" | jq '
    {
      id, kind,
      state: (.properties.state // .properties.flowState),
      health: .properties.health,
      integrationAccount: .properties.integrationAccount,
      definition: (.properties.definition //
        .properties.files["workflow.json"].definition),
      workflowParameterNames: ((.properties.parameters // {}) | keys),
      fileNames: ((.properties.files // {}) | keys),
      consumptionConnections: .properties.parameters["$connections"].value,
      standardManagedAliases:
        ((.properties.files["connections.json"].managedApiConnections // {}) | keys),
      standardBuiltInAliases:
        ((.properties.files["connections.json"].serviceProviderConnections // {}) | keys)
    }'
)
```

#### Interpret the result

Record the failing operation's JSON name, `type`, and connection expression. In Consumption, a managed operation typically references a key in `$connections`. In Standard, a managed operation uses `inputs.host.connection.referenceName`; a service-provider operation uses `inputs.serviceProviderConfiguration.connectionName`. Nested actions can appear inside scopes, conditions, and loops.

| If you see... | Meaning | Next step |
|---|---|---|
| A definition, including the failing action or trigger | You can inspect the workflow | [Inspect the failed operation](#inspect-the-failed-operation) |
| An explicit missing parameter or reference, or JSON validation error in `health.error` | The runtime rejected the configuration; a run might not exist | [Inspect the failed operation](#inspect-the-failed-operation), using `validation` |
| `Disabled` or `Suspended`, without a configuration error | State alone doesn't identify a connector fault | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't enable the workflow as a diagnostic |
| `ResourceNotFound` or HTTP 404 | The selected resource or workflow couldn't be retrieved | Compare the subscription, resource group, model, and workflow name with the portal. Correct cached values and rerun. If they match, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Management-plane `AuthorizationFailed` or HTTP 403 | Your inspection identity lacks access; this isn't evidence about the connector identity | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Empty definition, unavailable files, runtime unavailable, or another error | There isn't sufficient configuration evidence | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Invalid hosting-model message | The input wasn't recognized | Clear `$TIER`, enter one of the two supported values, and rerun |

---

### Inspect the failed operation

**What this checks:** The error from the exact failed action, failed trigger poll, or validation attempt. An action-level 403 and an Azure CLI inspection 403 are different signals.

#### Run this command

In the workflow's **Run history**, open the failed run and action. Use the run identifier and the action's JSON name to enter a path such as `runs/08500000000000000000000000000CU00/actions/Get_rows`. For a failed poll in **Trigger history**, enter `triggers/When_a_message_is_received/histories/08500000000000000000000000000CU00`. Use actual identifiers, not these illustrative values. Use `validation` if the workflow can't save or load.

For Standard stateless workflows without retained history, use the validation branch to inspect control-plane evidence, but don't treat an empty result as success.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
[ -z "$EVIDENCE_PATH" ] && read -rp "Relative action/trigger history path, or validation: " EVIDENCE_PATH
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
fi

(
  case "$TIER" in
    consumption)
      RESOURCE_ID="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME"
      RUNTIME_ID="$RESOURCE_ID"
      API_VERSION="2016-06-01"
      ;;
    standard)
      RESOURCE_ID="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME"
      RUNTIME_ID="$RESOURCE_ID/hostruntime/runtime/webhooks/workflow/api/management/workflows/$WORKFLOW_NAME"
      API_VERSION="2024-11-01"
      ;;
    *) printf 'Invalid hosting model. Clear TIER and rerun.\n'; exit 1 ;;
  esac
  if [ "$EVIDENCE_PATH" = "validation" ]; then
    az monitor activity-log list --resource-id "$RESOURCE_ID" \
      --offset 24h --max-events 100 --subscription "$SUBSCRIPTION" \
      --query "[?status.value=='Failed'].{time:eventTimestamp,operation:operationName.value,correlation:correlationId,details:properties}" \
      --output json
  else
    case "$EVIDENCE_PATH" in
      runs/*/actions/*|triggers/*/histories/*) ;;
      *) printf 'Use an action history path, trigger history path, or validation.\n'; exit 1 ;;
    esac
    RECORD=$(az rest --method get \
      --url "$RUNTIME_ID/$EVIDENCE_PATH?api-version=$API_VERSION" \
      --subscription "$SUBSCRIPTION" --output json) || exit 1
    printf '%s\n' "$RECORD" | jq '{
      name, status: .properties.status, code: .properties.code,
      startTime: .properties.startTime, error: .properties.error,
      correlation: .properties.correlation,
      hasInputsLink: (.properties.inputsLink.uri != null),
      hasOutputsLink: (.properties.outputsLink.uri != null)
    }'
    for LINK_NAME in inputsLink outputsLink; do
      CONTENT_URL=$(printf '%s\n' "$RECORD" |
        jq -r --arg link "$LINK_NAME" '.properties[$link].uri // empty')
      if [ -n "$CONTENT_URL" ]; then
        printf '\nPrivate inspection of %s; do not share raw content:\n' "$LINK_NAME"
        az rest --method get --url "$CONTENT_URL" \
          --skip-authorization-header --subscription "$SUBSCRIPTION" \
          --output json || printf 'Content unavailable; retain the record error above.\n'
      fi
    done
  fi
)
```

#### Interpret the result

The content URLs returned by Azure are signed links. The script doesn't print them and doesn't attach your Azure access token when fetching their content. Don't substitute a URL supplied by an untrusted message.

For validation failures older than 24 hours, use the timestamp and error from the original deployment. The Activity Log doesn't contain all connector data-plane failures.

If a deployment or save was rejected, [Inspect the deployed workflow](#inspect-the-deployed-workflow) can show the **previous** valid revision. Don't combine the rejected revision's error with an unrelated alias or target from the previous revision. If you can't match the error to the inspected configuration, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) with the rejected deployment's error and release identifier.

| If you see... | Meaning | Next step |
|---|---|---|
| A missing reference, wrong target, missing parameter, unsupported operation, permission error, 401/403, or timeout in the operation output | You have operation-level evidence, but must check its binding before classifying it | [Verify connection references](#verify-connection-references) |
| An explicit validation error and no run | Configuration failed before execution | [Verify connection references](#verify-connection-references), using the alias from the definition if one exists |
| Secure inputs/outputs, expired content links, or empty Activity Log output | Details aren't available; no cause has been proved | [Verify connection references](#verify-connection-references); if subsequent checks don't prove a cause, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| The inspected operation is `Succeeded` or `Skipped` | This record doesn't prove the reported failure | Clear `$EVIDENCE_PATH` and inspect the failing record; if none is available, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| History GET returns 404 | The path is wrong, history expired, or this workflow doesn't retain it | Correct the path once; otherwise [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| History GET returns authorization failure, runtime unavailable, or another unexpected error | Evidence collection is blocked | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Invalid path or hosting-model message | Input validation stopped the script | Clear the indicated cached input and rerun |

---

### Verify connection references

**What this check does:** Checks whether the failed operation's exact alias exists. For managed connectors, it checks whether you can read the referenced API connection. `Connected` doesn't prove access to every database object or mailbox.

#### Run this command

Use the alias from the failing operation, not an alias from a different successful action. If [Inspect the deployed workflow](#inspect-the-deployed-workflow) shows a missing ordinary workflow parameter and no connector alias, go directly to [Correct parameters and target settings](#correct-parameters-and-target-settings). For an integration operation with no connection reference, go to [Check integration artifacts](#check-integration-artifacts).

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
[ -z "$CONNECTION_KEY" ] && read -rp "Exact alias used by the failing operation: " CONNECTION_KEY
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
  [ -z "$CONNECTION_KIND" ] && read -rp "Connection kind (managed or builtin): " CONNECTION_KIND
fi

(
  case "$TIER" in
    consumption)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME?api-version=2016-06-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      ENTRY=$(printf '%s\n' "$DOC" | jq -c --arg key "$CONNECTION_KEY" \
        '.properties.parameters["$connections"].value[$key] // null')
      CONNECTION_ID=$(printf '%s\n' "$ENTRY" | jq -r '.connectionId // empty')
      printf '%s\n' "$ENTRY" | jq '{connectionId,connectionName,apiId:.id}'
      ;;
    standard)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME/workflows/$WORKFLOW_NAME?api-version=2024-11-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      case "$CONNECTION_KIND" in
        managed) COLLECTION="managedApiConnections" ;;
        builtin) COLLECTION="serviceProviderConnections" ;;
        *) printf 'Invalid connection kind. Clear CONNECTION_KIND and rerun.\n'; exit 1 ;;
      esac
      ENTRY=$(printf '%s\n' "$DOC" | jq -c --arg key "$CONNECTION_KEY" --arg collection "$COLLECTION" \
        '.properties.files["connections.json"][$collection][$key] // null')
      CONNECTION_ID=$(printf '%s\n' "$ENTRY" | jq -r '.connection.id // empty')
      printf '%s\n' "$ENTRY" | jq '{
        apiId:.api.id, connectionId:.connection.id,
        serviceProviderId:.serviceProvider.id,
        authenticationType:.authentication.type,
        parameterNames:((.parameterValues // {}) | keys)
      }'
      ;;
    *) printf 'Invalid hosting model. Clear TIER and rerun.\n'; exit 1 ;;
  esac
  if [ "$ENTRY" = "null" ]; then
    printf 'MISSING_REFERENCE\n'
  elif [ "$TIER" = "standard" ] && [ "$CONNECTION_KIND" = "builtin" ]; then
    printf 'BUILTIN_REFERENCE_PRESENT: no Microsoft.Web/connections resource is required.\n'
  elif [ -z "$CONNECTION_ID" ]; then
    printf 'MISSING_CONNECTION_ID\n'
  elif [[ "$CONNECTION_ID" == @* ]]; then
    printf 'EXPRESSION_REQUIRES_RESOLUTION: %s\n' "$CONNECTION_ID"
  else
    az rest --method get --url "$CONNECTION_ID?api-version=2016-06-01" \
      --subscription "$SUBSCRIPTION" \
      --query "{id:id,location:location,kind:kind,apiId:properties.api.id,statuses:properties.statuses,parameterSet:properties.parameterValueSet.name,nonSecretParameters:properties.nonSecretParameterValues}" \
      --output json
  fi
)
```

#### Interpret the result

Compare the returned API ID with the connector that the operation actually uses. For example, a SQL managed operation must reference the intended SQL API connection, not a similarly named Service Bus connection. Resource group or subscription differences alone aren't proof of an invalid cross-resource reference.

| If you see... | Meaning | Next step |
|---|---|---|
| `MISSING_REFERENCE` after verifying the exact operation alias and collection | The operation references an absent entry | [Repair connection references](#repair-connection-references) |
| `MISSING_CONNECTION_ID`, or the alias points to a different connector API than the operation | The managed binding is incomplete or mismatched | [Repair connection references](#repair-connection-references) |
| API connection GET returns 404, and its ID differs from the intended existing ID in the deployment record | The deployed reference points to the wrong or absent connection | [Repair connection references](#repair-connection-references) |
| API connection GET returns 404 but you can't establish the intended connection ID | The connection might be absent or inaccessible | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't create a guessed replacement |
| API connection GET returns 403 | Read access is missing; nonexistence isn't proved | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| An expression beginning with `@` | The ID must be resolved from parameters or app settings before judging existence | [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| A managed binding for the correct API, including `Connected`, `Error`, or empty statuses | Binding inspection alone doesn't classify target, operation, or permissions | [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| `BUILTIN_REFERENCE_PRESENT` | Standard built-in connections aren't separate API connection resources | [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| Another retrieval or parsing error, or connection files unavailable | The binding couldn't be established | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Invalid connection-kind or hosting-model message | Input validation stopped inspection | Correct the indicated cached input and rerun |

---

### Verify parameters and target settings

**What this checks:** Whether deployed expressions resolve and the actual operation targets the resource you intended. A wrong endpoint can also produce a 401, 403, 404, or timeout.

#### Run this command

Compare the **resolved inputs from [Inspect the failed operation](#inspect-the-failed-operation)** with your intended-target record. The first command shows deployed workflow parameters, available Standard parameter files, and app-setting names. The following commands inspect connection-level target fields or a selected nonsecret app setting when the operation inputs don't contain the target.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
fi

(
  case "$TIER" in
    consumption)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME?api-version=2016-06-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      printf '%s\n' "$DOC" | jq '{
        declaredParameters:.properties.definition.parameters,
        deployedParameters:(.properties.parameters // {} |
          with_entries(if ((.value.type // "" | ascii_downcase) |
            startswith("secure")) then .value.value="[redacted]" else . end))
      }'
      ;;
    standard)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME/workflows/$WORKFLOW_NAME?api-version=2024-11-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      printf '%s\n' "$DOC" | jq '{
        parameterFile:.properties.files["parameters.json"],
        hasParameterFile:((.properties.files // {}) | has("parameters.json"))
      }'
      az webapp config appsettings list --name "$RESOURCE_NAME" \
        --resource-group "$RG" --subscription "$SUBSCRIPTION" \
        --query "[].name" --output json || exit 1
      ;;
    *) printf 'Invalid hosting model. Clear TIER and rerun.\n'; exit 1 ;;
  esac
)
```

#### Interpret the result

The Standard workflow GET doesn't guarantee to include `parameters.json`. Its absence from this response alone doesn't prove the deployed file is missing. In that case, use resolved run inputs or the runtime's explicit missing-parameter error, not an assumption about the API response.

| If you see... | Meaning | Next step |
|---|---|---|
| An explicitly missing parameter, or a referenced app-setting name absent from the returned list | Required deployment configuration is missing | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| Parameter values are available and resolve the target | You can compare the actual target with intent | Apply the target comparison and routing tables below |
| Parameter file absent from this response, or target resides on the connection | This response alone doesn't expose the target | Inspect the connection-level fields below, or the selected nonsecret app setting |
| 403, parsing error, or other retrieval failure | Target configuration remains unverified | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

**Connection-level target fields — Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
[ -z "$CONNECTION_KEY" ] && read -rp "Exact alias used by the failing operation: " CONNECTION_KEY
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
  [ -z "$CONNECTION_KIND" ] && read -rp "Connection kind (managed or builtin): " CONNECTION_KIND
fi

(
  case "$TIER" in
    consumption)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME?api-version=2016-06-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      CONNECTION_ID=$(printf '%s\n' "$DOC" | jq -r --arg key "$CONNECTION_KEY" \
        '.properties.parameters["$connections"].value[$key].connectionId // empty')
      ;;
    standard)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME/workflows/$WORKFLOW_NAME?api-version=2024-11-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      case "$CONNECTION_KIND" in
        builtin)
          printf '%s\n' "$DOC" | jq --arg key "$CONNECTION_KEY" '
            .properties.files["connections.json"].serviceProviderConnections[$key].parameterValues |
            {server, database, fullyQualifiedNamespace, namespaceEndpoint,
             applicationServer, messageServer, systemNumber, systemId, client}'
          printf 'Null fields are not proof of missing configuration; a connection string or expression can hold the target.\n'
          exit 0
          ;;
        managed)
          CONNECTION_ID=$(printf '%s\n' "$DOC" | jq -r --arg key "$CONNECTION_KEY" \
            '.properties.files["connections.json"].managedApiConnections[$key].connection.id // empty')
          ;;
        *) printf 'Invalid connection kind. Clear CONNECTION_KIND and rerun.\n'; exit 1 ;;
      esac
      ;;
    *) printf 'Invalid hosting model. Clear TIER and rerun.\n'; exit 1 ;;
  esac
  if [ -z "$CONNECTION_ID" ] || [[ "$CONNECTION_ID" == @* ]]; then
    printf 'CONNECTION_ID_UNRESOLVED: use the resolved ID from the deployed parameter or app setting.\n'
    exit 1
  fi
  CONNECTION_DOC=$(az rest --method get \
    --url "$CONNECTION_ID?api-version=2016-06-01" \
    --subscription "$SUBSCRIPTION" --output json) || exit 1
  printf '%s\n' "$CONNECTION_DOC" | jq '
    .properties |
    {nonSecretParameters:.nonSecretParameterValues,
     selectedTargets:{
       server:(.parameterValues.server // .parameterValueSet.values.server.value),
       database:(.parameterValues.database // .parameterValueSet.values.database.value),
       namespaceEndpoint:(.parameterValues.namespaceEndpoint // .parameterValueSet.values.namespaceEndpoint.value),
       integrationAccountId:(.parameterValues.integrationAccountId // .parameterValueSet.values.integrationAccountId.value)
     }}'
)
```

| If you see... | Meaning | Next step |
|---|---|---|
| Returned nonsecret target differs from the intended target | The connection is misconfigured | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| Returned target matches, and [Inspect the failed operation](#inspect-the-failed-operation) resolved the remaining operation inputs | Target comparison is possible | Apply the connector comparison and routing tables below |
| `CONNECTION_ID_UNRESOLVED`, `@appsetting(...)`, or null target fields | The API doesn't expose a resolved target here | For a nonsecret Standard setting, use the next command; otherwise [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) if [Inspect the failed operation](#inspect-the-failed-operation) didn't expose the target |
| Missing alias, wrong collection, retrieval failure, or invalid-input message | This command hasn't established the target | Correct a known cached-input mistake and repeat [Verify connection references](#verify-connection-references); otherwise [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

**Standard only, when the target is in a nonsecret app setting — Azure CLI:**

Enter only a setting known to contain a nonsecret resource ID, server name, database name, or namespace. **Don't enter a password, token, connection string, or Key Vault secret setting.** If the target is inside a secret connection string, use the backend administrator's verified nonsecret target record and the resolved operation evidence; if they can't establish the actual target, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures).

```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Standard site resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Standard site name: " RESOURCE_NAME
[ -z "$APPSETTING_NAME" ] && read -rp "NONSECRET target app-setting name from the expression: " APPSETTING_NAME

(
  SETTINGS=$(az webapp config appsettings list --name "$RESOURCE_NAME" \
    --resource-group "$RG" --subscription "$SUBSCRIPTION" --output json) || exit 1
  printf '%s\n' "$SETTINGS" | jq --arg key "$APPSETTING_NAME" \
    '[.[] | select(.name == $key) | {name,value}]'
)
```

| If you see... | Meaning | Next step |
|---|---|---|
| Empty array, with a successful Azure CLI response | The referenced setting is absent | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| Nonsecret value differs from the intended target | The expression resolves to incorrect environment configuration | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| Nonsecret value matches the intended target | This setting is correct | Apply the target comparison and routing tables below |
| Secret/Key Vault reference, unresolved expression, failed CLI request, or parsing error | This output doesn't establish the actual target | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); an empty/error response isn't proof of absence |

Use these exact comparisons:

| Connector | Values to compare with the deployment record |
|---|---|
| SQL | Resolved server, database, schema, and table/procedure; whether the operation uses the connection defaults or explicit server/database inputs |
| Service Bus | Namespace endpoint and exact queue or topic/subscription path; session-enabled versus non-session operation |
| SAP | Application server or message server, system number/system ID, client, gateway, and registered program ID when applicable |
| Office 365 Outlook | Connection account, target mailbox, and whether the operation is for a personal or shared mailbox; a mailbox isn't an Azure ARM resource |
| Event Grid | Full event source scope, resource type/name, event types, subject filters, and event subscription name |
| X12 | Selected integration account, agreement name or sender/receiver qualifier-value pairs, and schema name/version |

| If you see... | Meaning | Next step |
|---|---|---|
| Explicit undefined parameter/app-setting error, or a referenced app-setting name is absent from the returned list | Required deployment configuration is missing | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| A resolved target differs from the intended target | The request is going to the wrong resource or entity | [Correct parameters and target settings](#correct-parameters-and-target-settings), even if the operation returned a permission or timeout error |
| A literal wrong connection ID was identified after resolving an expression | The binding points to the wrong connection | [Repair connection references](#repair-connection-references) |
| Resolved targets match; [Inspect the failed operation](#inspect-the-failed-operation) identifies a missing schema, map, partner, agreement, or SAP client library | Artifact evidence needs checking | [Check integration artifacts](#check-integration-artifacts) |
| Resolved targets match and there is no artifact error | Check operation/authentication compatibility next | [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) |
| A value is unavailable, masked, or an expression still can't be resolved | You can't distinguish a wrong target from another cause | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't change permissions or firewall rules |
| App-setting inspection returns 403 or another command fails | Configuration inspection is incomplete | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

---

### Check operation and authentication compatibility

**What this check does:** The selected operation and authentication mode against the reference for that exact managed or built-in connector. An authentication mode supported by an action isn't automatically supported by every trigger.

#### Run this command

For managed connections, the API metadata exposes available connection parameter sets. For built-in connections, inspect the deployed service-provider operation and use the built-in reference in the following table. This command deliberately doesn't retrieve secret parameter values.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
[ -z "$CONNECTION_KEY" ] && read -rp "Exact alias used by the failing operation: " CONNECTION_KEY
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
  [ -z "$CONNECTION_KIND" ] && read -rp "Connection kind (managed or builtin): " CONNECTION_KIND
fi

(
  case "$TIER" in
    consumption)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME?api-version=2016-06-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      API_ID=$(printf '%s\n' "$DOC" | jq -r --arg key "$CONNECTION_KEY" \
        '.properties.parameters["$connections"].value[$key].id // empty')
      ;;
    standard)
      URL="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME/workflows/$WORKFLOW_NAME?api-version=2024-11-01"
      DOC=$(az rest --method get --url "$URL" --subscription "$SUBSCRIPTION" --output json) || exit 1
      case "$CONNECTION_KIND" in
        managed)
          API_ID=$(printf '%s\n' "$DOC" | jq -r --arg key "$CONNECTION_KEY" \
            '.properties.files["connections.json"].managedApiConnections[$key].api.id // empty')
          ;;
        builtin)
          printf '%s\n' "$DOC" | jq --arg key "$CONNECTION_KEY" \
            '.properties.files["workflow.json"].definition |
            .. | objects | select(.inputs.serviceProviderConfiguration.connectionName? == $key) |
            {type,configuration:.inputs.serviceProviderConfiguration}'
          printf 'Use the built-in operation reference, not managed API metadata.\n'
          exit 0
          ;;
        *) printf 'Invalid connection kind. Clear CONNECTION_KIND and rerun.\n'; exit 1 ;;
      esac
      ;;
    *) printf 'Invalid hosting model. Clear TIER and rerun.\n'; exit 1 ;;
  esac
  if [ -z "$API_ID" ] || [[ "$API_ID" == @* ]]; then
    printf 'API_ID_UNRESOLVED: resolve the deployed expression before continuing.\n'
    exit 1
  fi
  az rest --method get --url "$API_ID?api-version=2016-06-01" \
    --subscription "$SUBSCRIPTION" \
    --query "{id:id,connectionParameterSets:properties.connectionParameterSets,connectionParameters:properties.connectionParameters,capabilities:properties.capabilities}" \
    --output json
)
```

#### Interpret the result

Use the operation's required parameters, authentication restrictions, and known limitations in the applicable reference. API metadata isn't a trigger compatibility test.

| Connector | Managed reference | Standard built-in reference |
|---|---|---|
| SQL | [SQL Server](/connectors/sql/) | [SQL](/azure/logic-apps/connectors/built-in/reference/sql/) |
| Service Bus | [Service Bus](/connectors/servicebus/) | [Service Bus](/azure/logic-apps/connectors/built-in/reference/servicebus/) |
| SAP | [SAP](/connectors/sap/) | [SAP](/azure/logic-apps/connectors/built-in/reference/sap/) |
| Office 365 Outlook | [Office 365 Outlook](/connectors/office365/) | Not interchangeable with a built-in mail operation |
| Event Grid | [Azure Event Grid](/connectors/azureeventgrid/) | Don't substitute a publishing action's authentication options for this managed subscription trigger |
| X12 | [X12](/connectors/x12/) | [X12 operations and prerequisites](/azure/logic-apps/logic-apps-enterprise-integration-x12) |

| If you see... | Meaning | Next step |
|---|---|---|
| The deployed authentication mode or operation is explicitly excluded by that connector's reference, or [Inspect the failed operation](#inspect-the-failed-operation) explicitly rejects it as unsupported | This operation/configuration combination isn't supported | [Correct unsupported operation configuration](#correct-unsupported-operation-configuration) |
| A required operation input is missing, has the wrong type, or the Service Bus operation's session requirement doesn't match the entity | The selected operation's configuration is invalid | [Correct unsupported operation configuration](#correct-unsupported-operation-configuration) |
| The selected combination is supported and required inputs are present | Check the actual target and permission evidence | [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) |
| `API_ID_UNRESOLVED` | Metadata lookup can't classify an expression | [Verify parameters and target settings](#verify-parameters-and-target-settings); if it remains unresolved, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Missing parameter-set metadata, no matching built-in operation, ambiguous support documentation, 403/404, or another lookup failure | Compatibility hasn't been proved or disproved | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't switch authentication speculatively |
| Invalid input message | The block didn't inspect the intended connection | Correct the indicated cached value and rerun |

---

### Check integration artifacts

**What this check does:** It checks whether the exact integration account artifact named in the error exists in the account that the workflow or connection actually uses.

#### Run this command

For Consumption, [Inspect the deployed workflow](#inspect-the-deployed-workflow) shows a workflow-linked integration account when one is used. Managed X12 connections and Standard built-in operations can select the account differently. Use the deployed connection or operation configuration, not an account with a similar name.

Run this command only for an integration account-backed artifact. A Standard local schema or map, or SAP client library, isn't an integration account resource.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$INTEGRATION_ACCOUNT_ID" ] && read -rp "Full ID of the selected integration account: " INTEGRATION_ACCOUNT_ID
[ -z "$ARTIFACT_KIND" ] && read -rp "Artifact collection (agreements, schemas, maps, or partners): " ARTIFACT_KIND
[ -z "$ARTIFACT_NAME" ] && read -rp "Exact artifact resource name: " ARTIFACT_NAME

(
  case "$ARTIFACT_KIND" in
    agreements|schemas|maps|partners) ;;
    *) printf 'Invalid artifact collection. Clear ARTIFACT_KIND and rerun.\n'; exit 1 ;;
  esac
  ENCODED_NAME=$(printf '%s' "$ARTIFACT_NAME" | jq -sRr @uri)
  az rest --method get \
    --url "$INTEGRATION_ACCOUNT_ID/$ARTIFACT_KIND/$ENCODED_NAME?api-version=2016-06-01" \
    --subscription "$SUBSCRIPTION" \
    --query "{id:id,name:name,type:type,changedTime:properties.changedTime}" \
    --output json
)
```

#### Interpret the result

An agreement's existence doesn't prove that its sender and receiver identities and schema references match the current message. Compare those values from the approved deployment with the resolved operation inputs and the error from [Inspect the failed operation](#inspect-the-failed-operation).

| If you see... | Meaning | Next step |
|---|---|---|
| 404 for the exact artifact, with the selected account and name verified | The named artifact isn't available at that ID | [Restore missing artifacts and SAP libraries](#restore-missing-artifacts-and-sap-libraries) |
| The account is different from the intended account, or an identity or schema reference differs from the approved configuration | Selection or configuration, not artifact absence, is wrong | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| The artifact exists and identities and references match | Missing-resource hypothesis isn't supported | [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) |
| The runtime explicitly names a missing Standard local artifact or missing SAP library | ARM account inspection doesn't apply to that artifact | [Restore missing artifacts and SAP libraries](#restore-missing-artifacts-and-sap-libraries); don't create a duplicate in an unrelated integration account |
| 403, unknown account, unverified identity matching, or any other failure | Absence hasn't been established | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Invalid artifact-collection message | The command wasn't run | Clear `$ARTIFACT_KIND`, enter a supported collection, and rerun |

---

### Check target resources and backend permissions

**What this check does:** For Azure-hosted targets, it checks whether the exact intended resource exists and whether an Event Grid subscription is provisioned. When combined with [Inspect the failed operation](#inspect-the-failed-operation), this check helps you distinguish a wrong entity from an explicitly denied operation.

#### Run this command

For Azure SQL, use the database's full ARM ID. For Service Bus, use the queue or topic subscription's full ARM ID, not only the namespace. For Event Grid, use the event source scope selected by the trigger. These resources can be in another subscription. The full ID determines the resource you're reading.

For on-premises SQL, SAP, Outlook, or an X12 message-processing failure, don't invent an ARM target ID. Use the backend-specific error evidence in the interpretation table.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$TARGET_ID" ] && read -rp "Full ARM ID of the intended target or event source: " TARGET_ID

(
  if [[ "$TARGET_ID" =~ ^/subscriptions/[^/]+$ ]]; then
    az rest --method get --url "$TARGET_ID?api-version=2022-12-01" \
      --subscription "$SUBSCRIPTION" \
      --query "{id:id,state:state,displayName:displayName}" --output json
  elif [[ "$TARGET_ID" =~ ^/subscriptions/[^/]+/resourceGroups/[^/]+$ ]]; then
    az rest --method get --url "$TARGET_ID?api-version=2021-04-01" \
      --subscription "$SUBSCRIPTION" \
      --query "{id:id,location:location,provisioningState:properties.provisioningState}" \
      --output json
  else
    az resource show --ids "$TARGET_ID" \
      --subscription "$SUBSCRIPTION" \
      --query "{id:id,type:type,location:location,status:properties.status,requiresSession:properties.requiresSession,provisioningState:properties.provisioningState}" \
      --output json
  fi
)
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| SQL database or Service Bus entity exists at the intended ID | Control-plane existence is confirmed, not data-plane access | Apply the backend-error table below |
| `requiresSession` conflicts with the selected Service Bus operation | The operation/entity combination is incorrect | [Correct unsupported operation configuration](#correct-unsupported-operation-configuration) |
| Event source exists | Check subscription provisioning next | Run the Event Grid command below |
| 404 and the resolved operation target differs from the intended ID | The operation is misaddressed | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| 404 for the confirmed intended target, or no target provisioned in the deployment record | The target itself is unavailable; don't silently create an empty database or queue | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| 403 or another inspection error | You didn't establish existence or connector permissions | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

**Event Grid only — Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$TARGET_ID" ] && read -rp "Full ARM ID of the event source: " TARGET_ID
[ -z "$EVENT_SUBSCRIPTION_NAME" ] && read -rp "Event subscription name selected by the trigger: " EVENT_SUBSCRIPTION_NAME

az eventgrid event-subscription show \
  --source-resource-id "$TARGET_ID" --name "$EVENT_SUBSCRIPTION_NAME" \
  --subscription "$SUBSCRIPTION" \
  --query "{id:id,provisioningState:provisioningState,filter:filter,eventDeliverySchema:eventDeliverySchema,destinationType:destination.endpointType}" \
  --output json
```

#### Interpret the result

| If you see... | Meaning | Next step |
|---|---|---|
| `Succeeded` and filters match the intended event types and subjects | A subscription exists; this doesn't prove delivery | Apply the backend-error table below |
| Subscription exists but configured source, filters, or schema differ from the approved trigger configuration | Trigger configuration differs from intent | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| 404 or failed provisioning, and [Inspect the failed operation](#inspect-the-failed-operation) explicitly names denied `Microsoft.EventGrid/eventSubscriptions/write` at this same source | Subscription creation was denied | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| 404 or failed provisioning without that explicit denial | Subscription absence alone doesn't identify a permission fault | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures), retaining the trigger error |
| 403 or another inspection error | The CLI identity couldn't inspect the subscription | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

Apply the following table **only after the binding, target, required parameters, and operation compatibility are checked**. If multiple errors exist, repair the earliest failed prerequisite first, then inspect a new run.

| If you see... | Meaning | Next step |
|---|---|---|
| SQL explicitly denies `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `EXECUTE`, or change-tracking access on the intended database object | The connection authenticated but lacks an operation-specific database permission | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| Service Bus explicitly says the selected SAS policy lacks `Listen` or `Send` for the intended entity | The credential's rights don't cover this operation | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| SAP explicitly identifies a denied RFC authorization or function for the intended SAP user, system, or client | SAP backend authorization must be corrected | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| Outlook reports `ErrorSendAsDenied` on the intended mailbox and operation | Mailbox delegation doesn't allow the requested sender operation | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| Event Grid explicitly denies event-subscription creation at the verified event source | The connector identity can't create the required subscription | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| `invalid_grant`, expired or revoked OAuth credentials, disabled identity, or a generic 401 or 403 without a specific backend privilege | This is an authorization or identity investigation, not a proved configuration defect | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| DNS, TLS, firewall denial, connection refusal, or timeout against the verified target, without an earlier configuration defect | This is a connectivity investigation; a timeout alone doesn't prove a firewall fault | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| SQL object or Service Bus entity not found despite verified target inputs; X12 content or schema mismatch; SAP runtime error without explicit configuration evidence; or any other result | This guide didn't prove a safe repair | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| New operation succeeds and the expected business result is present | The reported failure isn't reproduced | Stop; retain the successful run identifier |

---

## Decision map

| Diagnostic result | Next action |
|---|---|
| Invalid cached hosting model, path, connection kind, or artifact collection | Clear the indicated cached input, enter a supported value, and rerun the same block |
| [Inspect the deployed workflow](#inspect-the-deployed-workflow) retrieves a definition containing the failing operation | [Inspect the failed operation](#inspect-the-failed-operation) |
| [Inspect the deployed workflow](#inspect-the-deployed-workflow) shows a missing parameter or reference or JSON validation error and no run exists | [Inspect the failed operation](#inspect-the-failed-operation), entering `validation` |
| [Inspect the deployed workflow](#inspect-the-deployed-workflow) returns 404 for the selected resource or workflow | Compare selection with the portal, correct cached inputs, and repeat [Inspect the deployed workflow](#inspect-the-deployed-workflow); if selection matches, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| [Inspect the deployed workflow](#inspect-the-deployed-workflow) shows Disabled or Suspended without a configuration error, an empty definition, unavailable files or runtime, authorization failure, or another error | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't enable the workflow as a diagnostic |
| [Inspect the failed operation](#inspect-the-failed-operation) retrieves operation-level error evidence or an explicit validation error | [Verify connection references](#verify-connection-references); for validation, use the definition's alias if present |
| [Inspect the failed operation](#inspect-the-failed-operation) has secure or unavailable content, expired links, or empty Activity Log output | Continue to [Verify connection references](#verify-connection-references); use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) only if subsequent checks don't prove a cause |
| [Inspect the failed operation](#inspect-the-failed-operation) error belongs to a rejected revision that can't be matched to the inspected configuration | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures), retaining the rejected release's error and identifier |
| [Inspect the failed operation](#inspect-the-failed-operation) inspects a Succeeded or Skipped operation | Clear `$EVIDENCE_PATH` and repeat [Inspect the failed operation](#inspect-the-failed-operation) for the failing record; if none is available, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| [Inspect the failed operation](#inspect-the-failed-operation) history GET returns 404 | Correct the path once and repeat [Inspect the failed operation](#inspect-the-failed-operation); otherwise [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| [Inspect the failed operation](#inspect-the-failed-operation) history GET returns authorization failure, runtime unavailable, or another unexpected error | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| Before [Verify connection references](#verify-connection-references), [Inspect the deployed workflow](#inspect-the-deployed-workflow) proves a missing ordinary workflow parameter and there is no connector alias | [Correct parameters and target settings](#correct-parameters-and-target-settings); don't prompt for an invented alias |
| Before [Verify connection references](#verify-connection-references), the integration operation has no connection reference | [Check integration artifacts](#check-integration-artifacts) |
| [Verify connection references](#verify-connection-references) proves a missing or mismatched alias, missing connection ID, wrong connector API, or a connection 404 whose ID differs from the intended existing ID | [Repair connection references](#repair-connection-references) |
| [Verify connection references](#verify-connection-references) returns an expression, a managed binding for the correct API regardless of status, or `BUILTIN_REFERENCE_PRESENT` | [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| [Verify connection references](#verify-connection-references) connection GET returns 404 without a verified intended ID, 403, unavailable files, or another retrieval or parsing error | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't create a guessed replacement |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) first command exposes parameters that resolve the target | Apply the connector comparison and final routing tables in [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) response omits `parameters.json`, or the target resides on the connection rather than in operation inputs | Run the connection-level target block or, for a known nonsecret Standard setting, the app-setting block in [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) connection-level block returns a matching target and [Inspect the failed operation](#inspect-the-failed-operation) resolves the remaining inputs | Apply the connector comparison and final routing tables in [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) connection-level block returns `CONNECTION_ID_UNRESOLVED`, `@appsetting(...)`, or null target fields | Inspect the referenced nonsecret Standard setting with the next block in [Verify parameters and target settings](#verify-parameters-and-target-settings) when applicable; otherwise use [Inspect the failed operation](#inspect-the-failed-operation)'s resolved target evidence or [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) if unavailable |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) connection-level block exposes a known cached alias or collection input mistake | Correct that cached input and return to [Verify connection references](#verify-connection-references); don't merely rerun the target block |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) reports missing alias or wrong collection without a known input mistake, retrieval or parsing failure, or an invalid input that can't be corrected | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) proves a missing deployment parameter or app setting, an empty selected-setting array after a successful request, or a wrong resolved target | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) selected nonsecret setting matches the intended value | Apply the connector comparison and final routing tables in [Verify parameters and target settings](#verify-parameters-and-target-settings) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) proves a wrong resolved API connection ID | [Repair connection references](#repair-connection-references) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) confirms target and identifies an artifact error | [Check integration artifacts](#check-integration-artifacts) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) confirms target without artifact error | [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) |
| [Verify parameters and target settings](#verify-parameters-and-target-settings) target remains unavailable or masked, is a secret or Key Vault reference, or can't be resolved after applicable supplementary checks | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't change permissions or firewall rules |
| [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) explicitly establishes unsupported authentication or operation, a missing or wrongly typed required input, or a Service Bus session-operation mismatch | [Correct unsupported operation configuration](#correct-unsupported-operation-configuration) |
| [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) confirms supported configuration | [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) |
| [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) returns `API_ID_UNRESOLVED` | Return to [Verify parameters and target settings](#verify-parameters-and-target-settings) to resolve the expression; if it remains unresolved, [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) metadata is missing, no built-in operation matches, support documentation is ambiguous, or lookup fails with 403, 404, or another error | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't switch authentication speculatively |
| [Check integration artifacts](#check-integration-artifacts) verifies missing artifact or runtime explicitly names missing local artifact or library | [Restore missing artifacts and SAP libraries](#restore-missing-artifacts-and-sap-libraries) |
| [Check integration artifacts](#check-integration-artifacts) artifact exists and references match | [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) |
| [Check integration artifacts](#check-integration-artifacts) account, identity, or schema reference differs from the approved configuration | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| [Check integration artifacts](#check-integration-artifacts) returns 403, the account or identity matching is unverified, or another lookup failure occurs | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); absence hasn't been established |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) confirms a Service Bus session-operation mismatch | [Correct unsupported operation configuration](#correct-unsupported-operation-configuration) |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) confirms the intended SQL database or Service Bus entity exists, with no session mismatch | Classify the exact backend error using the final table in [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) concerns on-premises SQL, SAP, Outlook, or X12 rather than an ARM target | Use the backend-specific error table in [Check target resources and backend permissions](#check-target-resources-and-backend-permissions); don't invent an ARM ID |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) confirms the Event Grid event source exists | Run the Event Grid event-subscription GET in [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) before backend-error classification |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) target GET returns 404 and the resolved operation target differs from the intended ID | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) intended target returns 404, no target was provisioned, or target inspection fails with 403 or another error | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't create an empty replacement |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) Event Grid subscription is Succeeded and intended filters match | Classify the exact backend error using the final table in [Check target resources and backend permissions](#check-target-resources-and-backend-permissions); existence doesn't prove delivery |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) Event Grid subscription has the wrong source, filters, or schema | [Correct parameters and target settings](#correct-parameters-and-target-settings) |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) Event Grid subscription returns 404 or failed provisioning and [Inspect the failed operation](#inspect-the-failed-operation) explicitly denies `Microsoft.EventGrid/eventSubscriptions/write` at that verified source | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) Event Grid subscription returns 404 or failed provisioning without that denial, 403, or another inspection error | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures), retaining the trigger error |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) backend evidence explicitly denies a SQL object privilege, Service Bus SAS Listen or Send, SAP RFC authorization, Outlook Send As, or Event Grid subscription creation at the verified target | [Grant the required backend permissions](#grant-the-required-backend-permissions) |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) shows a generic authentication error or verified-target connectivity symptom | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures), using the corresponding specialist guidance |
| [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) shows SQL object or Service Bus entity not found despite verified inputs, X12 content or schema mismatch, or SAP runtime error without configuration evidence | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| New operation succeeds and expected result is confirmed | Stop and retain evidence |
| All diagnostics pass but the issue persists, or any unlisted error occurs | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

---

## Repair connection references

**Root cause:** The operation references an absent alias, an incomplete managed connection entry, or a connection for the wrong connector API. An existing, healthy connection elsewhere doesn't fix the deployed binding.

### Select the correct connection binding

**Select the repair that restores the exact binding proved wrong in [Verify connection references](#verify-connection-references).**

Use your approved deployment source or last-known-working release. Check these exact locations before deploying:

| Hosting model and connection | Required repair in the approved release |
|---|---|
| Consumption managed | The operation's connection expression selects a key present in `properties.parameters.$connections.value`. That entry's `connectionId` names the intended API connection, `connectionName` matches its name, and `id` names its connector API. |
| Standard managed | The operation's `referenceName` selects an entry in `connections.json` → `managedApiConnections`. The entry's `connection.id`, `api.id`, and `connectionRuntimeUrl` belong to the same intended deployed API connection. Preserve the supported authentication configuration. |
| Standard built-in | The operation's `serviceProviderConfiguration.connectionName` selects an entry in `connections.json` → `serviceProviderConnections`, with the provider and parameter names required by that built-in connector. Don't create a `Microsoft.Web/connections` resource to repair a built-in alias. |

For a parameterized entry, repair its resolved production value rather than replacing an expression with a secret or a development resource ID. Deploy an API connection resource before deploying a reference to it. Standard API connection access policies and backend identity authorization aren't repaired merely by changing an alias.

If you don't have an approved corrected or previously working release, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures). Don't delete and recreate a shared connection.

### Validate and deploy the approved repair

**Inspect the complete approved repair bundle.** The repairs in [Correct parameters and target settings](#correct-parameters-and-target-settings), [Correct unsupported operation configuration](#correct-unsupported-operation-configuration), [Restore missing artifacts and SAP libraries](#restore-missing-artifacts-and-sap-libraries), and [Correct connector-specific permissions](#correct-connector-specific-permissions) use this same deployment procedure after their specific checks.

The template must include all required infrastructure and configuration changes, including Standard app settings when needed. The Standard ZIP must contain the complete application, with `host.json` and `connections.json` at its root and each workflow in its own folder. A ZIP deployment can replace application content for **all** workflows in the site. Don't deploy a one-workflow ZIP over a multi-workflow application.

Use the following ZIP command only for an existing Windows Standard application whose approved release mechanism supports ZIP deployment. For container-based or externally managed run-from-package applications, use the existing release mechanism instead. If that mechanism isn't available, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) before changing any resources.

The following command validates the approved ARM template and production parameters at the selected resource group without deploying the resources.

**Azure CLI (validation, no configuration changes):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Repair deployment resource group: " RG
[ -z "$TEMPLATE_FILE" ] && read -rp "Local path to approved ARM JSON repair template: " TEMPLATE_FILE
[ -z "$PARAMETERS_FILE" ] && read -rp "Local path to its production deployment parameter file: " PARAMETERS_FILE

az deployment group validate --resource-group "$RG" \
  --subscription "$SUBSCRIPTION" \
  --template-file "$TEMPLATE_FILE" --parameters "@$PARAMETERS_FILE" \
  --output json
```

| If you see... | Meaning | Next step |
|---|---|---|
| Validation succeeds | Template syntax and resource validation passed; backend access isn't tested | Review the change preview |
| Validation fails, a file is absent, or required parameters are unresolved | The bundle isn't ready | Stop and correct the approved bundle; use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) if it can't be established |

The following command previews the infrastructure changes that an incremental ARM deployment of the approved template and production parameters would make. It doesn't apply those changes.

**Azure CLI (change preview):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Repair deployment resource group: " RG
[ -z "$TEMPLATE_FILE" ] && read -rp "Local path to approved ARM JSON repair template: " TEMPLATE_FILE
[ -z "$PARAMETERS_FILE" ] && read -rp "Local path to its production deployment parameter file: " PARAMETERS_FILE

az deployment group what-if --resource-group "$RG" \
  --subscription "$SUBSCRIPTION" --mode Incremental \
  --template-file "$TEMPLATE_FILE" --parameters "@$PARAMETERS_FILE"
```

| If you see... | Meaning | Next step |
|---|---|---|
| Only the reviewed repair changes, with the intended production IDs | Infrastructure preview matches the approved repair | Obtain approval before the deployment |
| Unrelated replacements, resource changes outside the repair, unresolved values, or a preview error | The proposed change isn't sufficiently bounded | Stop; correct the bundle or use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| No infrastructure changes for a Standard code-only correction | ARM doesn't preview ZIP contents | Review the application ZIP diff against the deployed release before approval |
| No changes for Consumption | The selected template doesn't change the reported configuration | Recheck the selected release and root-cause evidence; don't redeploy as a speculative fix |

> **⚠️ WRITE OPERATION — requires customer approval before executing**

> **TIP:** Review the template diff and, for Standard, the full ZIP diff. Incremental deployment avoids complete-mode resource deletion but can still overwrite properties and re-register triggers. Coordinate any event-subscription or trigger effects before approving.

The following block deploys the approved ARM repair template in incremental mode and, only for Standard after ARM deployment succeeds, deploys the complete approved application ZIP to the selected site.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Repair deployment resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
[ -z "$TEMPLATE_FILE" ] && read -rp "Local path to approved ARM JSON repair template: " TEMPLATE_FILE
[ -z "$PARAMETERS_FILE" ] && read -rp "Local path to its production deployment parameter file: " PARAMETERS_FILE
if [ "$TIER" = "standard" ]; then
  [ -z "$ZIP_FILE" ] && read -rp "Local path to complete approved Standard application ZIP: " ZIP_FILE
fi

(
  case "$TIER" in
    consumption) ;;
    standard)
      [ -f "$ZIP_FILE" ] || { printf 'ZIP file not found. No deployment started.\n'; exit 1; }
      ;;
    *) printf 'Invalid hosting model. No deployment started.\n'; exit 1 ;;
  esac
  [ -f "$TEMPLATE_FILE" ] && [ -f "$PARAMETERS_FILE" ] ||
    { printf 'Deployment files not found. No deployment started.\n'; exit 1; }
  az deployment group create --resource-group "$RG" \
    --subscription "$SUBSCRIPTION" --mode Incremental \
    --template-file "$TEMPLATE_FILE" --parameters "@$PARAMETERS_FILE" \
    --verbose --output json || exit 1
  if [ "$TIER" = "standard" ]; then
    az webapp deployment source config-zip --name "$RESOURCE_NAME" \
      --resource-group "$RG" --subscription "$SUBSCRIPTION" \
      --src "$ZIP_FILE" --timeout 600 --verbose --output json
  fi
)
```

Stop on a failed deployment. A successful ARM deployment followed by a failed ZIP deployment leaves a partially applied release. Don't continue as though it succeeded. Restore the previously approved matching infrastructure and application bundle through the same procedure after obtaining rollback approval.

### Confirm the repaired connection binding

Re-run [Inspect the deployed workflow](#inspect-the-deployed-workflow) and [Verify connection references](#verify-connection-references). The exact operation alias must now resolve to the intended connector. Then inspect a **new** operation using [Verify a new operation after repair](#verify-a-new-operation-after-repair). If the same binding defect remains, stop at [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures); don't recreate connections repeatedly.

### Verify a new operation after repair

**Verify a new operation, not the old failed record.**

After normal approved traffic or a scheduled poll exercises the repaired operation, inspect that new record. Clear `$VERIFY_PATH` before repeating verification for a different record; don't reuse an old failed or successful record. If you need to generate a test event, execute a trigger, send mail, consume messages, or replay a transaction, obtain separate approval first. This guide doesn't automatically replay anything.

**Azure CLI (read-only):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$RG" ] && read -rp "Logic app resource group: " RG
[ -z "$RESOURCE_NAME" ] && read -rp "Logic app resource or site name: " RESOURCE_NAME
[ -z "$TIER" ] && read -rp "Hosting model (consumption or standard): " TIER
[ -z "$VERIFY_PATH" ] && read -rp "NEW relative action/trigger history path after repair: " VERIFY_PATH
if [ "$TIER" = "standard" ]; then
  [ -z "$WORKFLOW_NAME" ] && read -rp "Workflow name within the Standard site: " WORKFLOW_NAME
fi
(
  case "$TIER" in
    consumption)
      RUNTIME_ID="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Logic/workflows/$RESOURCE_NAME"
      API_VERSION="2016-06-01"
      ;;
    standard)
      RUNTIME_ID="/subscriptions/$SUBSCRIPTION/resourceGroups/$RG/providers/Microsoft.Web/sites/$RESOURCE_NAME/hostruntime/runtime/webhooks/workflow/api/management/workflows/$WORKFLOW_NAME"
      API_VERSION="2024-11-01"
      ;;
    *) printf 'Invalid hosting model. Clear TIER and rerun.\n'; exit 1 ;;
  esac
  case "$VERIFY_PATH" in
    runs/*/actions/*|triggers/*/histories/*) ;;
    *) printf 'A new action or trigger history path is required.\n'; exit 1 ;;
  esac
  az rest --method get \
    --url "$RUNTIME_ID/$VERIFY_PATH?api-version=$API_VERSION" \
    --subscription "$SUBSCRIPTION" \
    --query "{status:properties.status,code:properties.code,startTime:properties.startTime,error:properties.error,correlation:properties.correlation}" \
    --output json
)
```

| If you see... | Meaning | Next step |
|---|---|---|
| `Succeeded` after deployment, with the expected business result separately confirmed | The repaired operation is working | Stop and retain the new record ID and deployment ID |
| Trigger `Skipped`, no new traffic, or no retained stateless history | The repaired business operation hasn't been verified | Keep the result unverified; use existing approved application telemetry or [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |
| A new failure | Another prerequisite or defect remains | Clear `$EVIDENCE_PATH` and use the new path in [Inspect the failed operation](#inspect-the-failed-operation), then follow the tree again |
| 403/404, invalid path/model, unavailable runtime, or another inspection failure | Verification isn't complete | Correct a known input mistake; otherwise [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

---

## Correct parameters and target settings

**Root cause:** A required workflow parameter or Standard app setting is missing, or a resolved endpoint, database, entity, mailbox, event source, integration account, or artifact reference differs from the intended environment.

### Restore environment-specific configuration

Use the mismatch you found in [Verify parameters and target settings](#verify-parameters-and-target-settings) to select the approved repair:

- **Consumption:** Restore the correct deployed `properties.parameters` value and the definition's matching declaration/default. If the target is stored on the API connection, repair that connection's environment-specific deployment parameters too. A definition default doesn't override an explicitly deployed parameter value.
- **Standard:** Restore the matching `parameters.json`, `connections.json`, workflow JSON, and Azure app setting from the same approved release. `local.settings.json` isn't a production app-setting deployment. For `@appsetting(...)`, the referenced name must exist in Azure; for `@parameters(...)`, the parameter must exist and resolve through the deployed parameter file.
- **SQL/Service Bus:** Correct the nonsecret server/database/entity selection; don't copy a connection string from development or provision an empty object to make a 404 disappear.
- **Outlook:** Restore the intended account/mailbox and personal-versus-shared-mailbox operation. Don't solve a wrong mailbox by granting access to the accidental mailbox.
- **Event Grid:** Restore the intended source scope and filter/schema configuration in the trigger's deployment source. Don't edit a connector-managed event subscription independently and leave the workflow configuration unchanged.
- **X12/SAP:** Restore the selected account, partner identities, schema reference, or SAP destination/client exactly as recorded for this environment.

Use [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair) to validate, preview, and deploy that approved configuration. If only a secret is unavailable or the intended value can't be established, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures), not a guessed value.

### Confirm parameters and targets

Re-run [Verify parameters and target settings](#verify-parameters-and-target-settings). No required parameter/app setting can remain unresolved, and the resolved target must equal the intended production target. Use [Verify a new operation after repair](#verify-a-new-operation-after-repair) to verify a new operation. If the failure changes to an explicit backend permission denial, continue through [Check target resources and backend permissions](#check-target-resources-and-backend-permissions), not directly to a broad role assignment.

---

## Correct unsupported operation configuration

**Root cause:** The selected trigger or action doesn't support the deployed authentication mode or configuration, a required input is invalid, or the Service Bus operation doesn't match the entity's session behavior.

### Restore a supported connector configuration

Restore an approved configuration that satisfies the exact operation reference identified in [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility):

- Use the **managed** reference for `ApiConnection` or `ApiConnectionWebhook` operations and the **built-in** reference for service-provider operations. Don't copy authentication properties between these models.
- For SQL, restore the required trigger and table prerequisites for the selected trigger. Don't change a trigger to an unrelated action merely because that action authenticates successfully.
- For Service Bus, select the session-aware operation for a session-enabled entity, or restore the intended non-session entity. Don't recreate a production queue to change its session behavior.
- For SAP, preserve the destination mode's required application server, message server, gateway, and program ID inputs. A registration failure isn't fixed by changing an RFC action's timeout.
- For Office 365 Outlook, use the connector's documented authentication and mailbox-supported operation. An application's client credentials token isn't a substitute for a connector connection's supported sign-in flow.
- For Event Grid's managed **When a resource event occurs** trigger, use that trigger's documented connection and source parameters. A publishing connector or action can have a different authentication contract.

Deploy the approved corrected or last-known-working release through [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair). If the only available option is an unreviewed authentication redesign, stop at [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures).

### Confirm operation compatibility

Re-run [Check operation and authentication compatibility](#check-operation-and-authentication-compatibility) and, for Service Bus, [Check target resources and backend permissions](#check-target-resources-and-backend-permissions). The unsupported combination or session mismatch must be absent. Use [Verify a new operation after repair](#verify-a-new-operation-after-repair) to verify a new operation. A successful connection status alone isn't sufficient.

---

## Restore missing artifacts and SAP libraries

**Root cause:** The runtime explicitly identifies a missing integration artifact or SAP library, or the exact artifact GET in [Check integration artifacts](#check-integration-artifacts) proves that it isn't present in the selected integration account.

### Restore the required artifact or library

Restore only the artifact source that the operation uses:

- **Integration account:** Include the named schema, map, partner, or agreement and its referenced dependencies in the approved infrastructure deployment. For X12, preserve agreement identities, schema references, and the partner configuration. Don't create a second agreement with guessed sender or receiver identities.
- **Standard local schema or map:** Include the artifact under the project's supported `Artifacts/Schemas` or `Artifacts/Maps` location and package it in the complete application ZIP. Don't add local files to an unrelated integration account and expect a local-artifact operation to find them.
- **SAP built-in library:** Restore the supported SAP .NET Connector dependencies and architecture required by your deployed SAP connector version, using the SAP connector setup instructions. Libraries come from SAP under your organization's entitlement; this guide doesn't download or redistribute them.
- **SAP managed connector with an on-premises data gateway:** The required libraries are on the gateway host, not in the logic app ZIP. Have the gateway administrator restore the documented dependencies on that host. Don't redeploy the logic app as a substitute.

Use [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair) for the approved Azure artifact or application repair. If a gateway-host change is required, use its approved host maintenance procedure; Azure CLI can't install a library on that host. If that procedure or the correct artifact isn't available, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures).

### Confirm artifact and library availability

Re-run [Check integration artifacts](#check-integration-artifacts) for integration account artifacts. The exact ID must return the intended artifact. For local artifacts or libraries, a new operation must no longer report that named missing dependency. In both cases, use [Verify a new operation after repair](#verify-a-new-operation-after-repair) to verify actual operation success, not merely deployment success.

---

## Grant the required backend permissions

**Root cause:** The verified connector identity reached the intended backend, but the backend explicitly denied the permission needed by that operation. Azure resource Reader or Contributor doesn't grant SQL database-object or mailbox permissions.

### Correct connector-specific permissions

Give the relevant administrator the new operation timestamp, connection identity, intended target, exact denied operation, and error from [Inspect the failed operation](#inspect-the-failed-operation). Request only the missing permission:

| Backend evidence | Exact repair boundary |
|---|---|
| SQL object-level permission denial | Have the database administrator authorize the connection's database principal on the named schema or object for the denied operation. Change-tracking triggers can need extra table or database prerequisites from the SQL connector reference. Don't grant `db_owner` or change the workflow's identity to bypass the denial. |
| Service Bus SAS policy explicitly lacks `Listen` or `Send` | Restore the intended approved SAS policy or credential with the required right at the intended namespace or entity. Receive and trigger operations need `Listen`; send operations need `Send`. Don't add `Manage` or use the root management key as a diagnostic. Use the shared Azure CLI validation, preview, and deployment blocks in [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair) for the approved policy and connection repair described in the following section, then recheck the operation. |
| SAP denied RFC authorization | Have the SAP security administrator trace the failed RFC for the exact SAP user, system, or client and authorize the named RFC function or group needed by the operation. Azure RBAC doesn't grant SAP RFC authorization. |
| Outlook `ErrorSendAsDenied` | Have the Exchange administrator verify and grant the supported sender delegation for the connector account on the intended mailbox. `Full Access` alone isn't `Send As`. Keep mailbox-access and sender-delegation requirements separate. |
| Event Grid event-subscription creation denied | Confirm the identity and source scope in the error, then use [Correct Event Grid subscription permissions](#correct-event-grid-subscription-permissions) if a new scoped assignment is approved. Don't assume the logic app's managed identity is the identity used by an OAuth API connection. |

> **⚠️ WRITE OPERATION — requires customer approval before executing**

For **Service Bus SAS**, include the authorization rule at the verified namespace or entity scope in the approved ARM repair bundle. Its `rights` must be the reviewed intended rights, including the denied `Listen` or `Send` right. Preserve any existing rights that other approved consumers require. If the connection references the wrong policy, include its approved secure credential or configuration correction. Run the shared Azure CLI blocks in [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair) to validate, preview, and deploy that bundle in the resource group containing the repaired resources. If the policy and logic app are in different resource groups, use separate approved bundles for each group. For a policy-only bundle, use only the ARM commands in [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair), not its Standard ZIP deployment. Don't rotate keys, print credentials, or deploy unrelated logic app changes to repair a policy. If no approved bundle exists, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures).

SQL grants, SAP role changes, and Exchange delegation require the corresponding administrator's approved native procedure. Azure resource role assignments don't grant these backend privileges. Don't substitute an Azure Owner assignment. Office 365 OAuth sign-in or consent also requires its supported interactive flow. `az login` doesn't reauthorize an Office 365 API connection.

For identity failures without the explicit backend signals in this table, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures).

### Correct Event Grid subscription permissions

**Event Grid only: inspect assignments for the identity actually denied.** The source scope must match the verified source in [Check target resources and backend permissions](#check-target-resources-and-backend-permissions). Use the target resource's subscription if it differs from the logic app subscription.

**Azure CLI (read-only):**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$TARGET_ID" ] && read -rp "Full ARM ID of the verified Event Grid event source: " TARGET_ID
[ -z "$PRINCIPAL_ID" ] && read -rp "Object ID of the connector identity named in the denial: " PRINCIPAL_ID

(
  TARGET_SUBSCRIPTION=$(printf '%s' "$TARGET_ID" | cut -d/ -f3)
  [ -n "$TARGET_SUBSCRIPTION" ] || { printf 'A full source resource ID is required.\n'; exit 1; }
  az role assignment list --assignee-object-id "$PRINCIPAL_ID" \
    --scope "$TARGET_ID" --include-inherited --fill-principal-name false \
    --subscription "$TARGET_SUBSCRIPTION" \
    --query "[].{role:roleDefinitionName,scope:scope,condition:condition}" \
    --output json
)
```

| If you see... | Meaning | Next step |
|---|---|---|
| No role authorizing event-subscription creation at the intended source, together with the explicit denial from [Inspect the failed operation](#inspect-the-failed-operation) | A scoped permission correction is supported by evidence | Obtain approval for the assignment below |
| An applicable built-in/custom role appears to allow the denied operation | An additional role might not fix conditions, deny assignments, tenant mismatch, or another identity's use | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures), with the exact denied principal/action/scope |
| 403, unavailable role information, or invalid source ID | You can't verify the permission gap | [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) |

> **⚠️ WRITE OPERATION — requires customer approval before executing**

The following assignment permits managing event subscriptions at the selected source. It doesn't grant general Contributor access. Use it only for the verified Event Grid subscription-creation denial.

**Azure CLI:**
```azurecli-interactive
[ -z "$SUBSCRIPTION" ] && read -rp "Logic app subscription ID: " SUBSCRIPTION
[ -z "$TARGET_ID" ] && read -rp "Full ARM ID of the verified Event Grid event source: " TARGET_ID
[ -z "$PRINCIPAL_ID" ] && read -rp "Object ID of the connector identity named in the denial: " PRINCIPAL_ID
[ -z "$PRINCIPAL_TYPE" ] && read -rp "Denied principal type (User or ServicePrincipal): " PRINCIPAL_TYPE

(
  case "$PRINCIPAL_TYPE" in
    User|ServicePrincipal) ;;
    *) printf 'Unsupported principal type. No assignment created.\n'; exit 1 ;;
  esac
  TARGET_SUBSCRIPTION=$(printf '%s' "$TARGET_ID" | cut -d/ -f3)
  [ -n "$TARGET_SUBSCRIPTION" ] || { printf 'A full source resource ID is required.\n'; exit 1; }
  az role assignment create --assignee-object-id "$PRINCIPAL_ID" \
    --assignee-principal-type "$PRINCIPAL_TYPE" \
    --role "EventGrid EventSubscription Contributor" --scope "$TARGET_ID" \
    --subscription "$TARGET_SUBSCRIPTION" --verbose \
    --query "{id:id,principalId:principalId,scope:scope,roleDefinitionId:roleDefinitionId}" \
    --output json
)
```

Record the returned assignment ID for your change record. If rollback is needed, have the role administrator remove **that assignment only** through the approved access-change procedure; don't remove preexisting shared assignments.

### Confirm backend permission changes

Allow the backend's permission change to propagate using that service's documented behavior. Then inspect a new operation with [Verify a new operation after repair](#verify-a-new-operation-after-repair). For Event Grid, also re-run the subscription GET in [Check target resources and backend permissions](#check-target-resources-and-backend-permissions) after the trigger's next approved subscription attempt. An assignment alone doesn't create an event subscription.

If subscription registration requires saving or redeploying the trigger, obtain approval and use the approved release procedure in [Validate and deploy the approved repair](#validate-and-deploy-the-approved-repair). Don't manually replay business messages. If the identical denial continues after the backend administrator confirms the change, use [Collect evidence and route unresolved failures](#collect-evidence-and-route-unresolved-failures) rather than widening access.

---

## Collect evidence and route unresolved failures

**Root cause:** The available evidence doesn't establish a safe configuration repair, or it establishes an identity, connectivity, missing-target, or runtime problem outside this guide's connector-configuration scope. This outcome is an evidence-and-routing outcome, not a claim that Azure is healthy.

### Choose the next investigation

Use the observed signal, not the connector name, to choose the next investigation:

| Evidence | Next investigation |
|---|---|
| Inspection command denied | Have an authorized operator run the same read-only block. Don't grant the connector identity permissions just to fix the CLI operator's access. |
| `invalid_grant`, expired or revoked OAuth sign-in, generic 401 or 403, or API connection authorization failure | Follow [managed connector guidance](/azure/connectors/managed) and [managed identity authentication guidance](/azure/logic-apps/create-managed-service-identity). Reauthorize Office 365 connections through their supported interactive flow; obtain approval before saving changes. |
| DNS, firewall, TLS, refusal, or timeout against the verified target | Follow [Logic Apps setup and connectivity troubleshooting](/troubleshoot/azure/logic-apps/troubleshoot-logic-apps-setup-connectivity). Don't disable a firewall or replace private DNS with a public endpoint based only on a timeout. |
| Expected target is absent | Have the resource owner verify the deployment or recovery state. Don't create an empty replacement database, queue, or mailbox. |
| Standard host or workflow unavailable, or stateless evidence absent | Use existing approved runtime or Application Insights telemetry. Don't enable diagnostic logging, restart a shared site, or change stateful or stateless mode without approval. |
| No approved repair bundle, uncertain supported operation, missing gateway maintenance procedure, or unresolved or masked values | Stop configuration changes and open a support request with the evidence. |

### Collect evidence for a support request

For an [Azure support request](https://portal.azure.com/#view/Microsoft_Azure_Support/HelpAndSupportBlade/~/overview), include:

- Logic app resource ID, hosting model, region, Standard workflow name when applicable, and connector name/version (managed or built-in).
- Failing action or trigger JSON name, run or history identifier, UTC timestamp, error code or message, and correlation ID.
- Expected versus actual **nonsecret** connection ID, target resource or entity, and operation or authentication mode.
- The diagnostic step that failed and its sanitized response. State whether that error came from the Azure CLI operator or the workflow's connector.
- Integration account and named artifact IDs when relevant. State whether an artifact is local to Standard or stored in an integration account.
- Last successful release and first failing release identifiers. Any repair deployment IDs and verification result.
- For Event Grid, the exact denied principal object ID, operation, scope, and event subscription provisioning state.

Don't include tokens, keys, signed content or callback URLs, passwords, connection strings, raw email bodies, business payloads, or unredacted project or app-setting exports. If all read-only diagnostics pass but the symptom persists, retain the evidence and request a connector-specific investigation rather than applying a speculative repair.

---

## Related articles

- [Managed connectors in Azure Logic Apps](/azure/connectors/managed)
- [DevOps deployment for Standard workflows](/azure/logic-apps/devops-deployment-single-tenant-azure-logic-apps)
- [Connect to SQL databases from workflows](/azure/connectors/connectors-create-api-sqlazure)
- [Connect to Azure Service Bus from workflows](/azure/connectors/connectors-create-api-servicebus)
- [Connect to SAP from workflows](/azure/logic-apps/connectors/sap)
- [Exchange X12 messages in B2B workflows](/azure/logic-apps/logic-apps-enterprise-integration-x12)
