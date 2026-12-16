---
title: Troubleshoot HTTP action issues in Azure Logic Apps
description: Troubleshoot HTTP action issues in Azure Logic Apps. Diagnose 502, 408, and 429 errors and retry backlogs, then apply fixes to restore your workflows.
ms.service: azure-logic-apps
manager: dcscontentpm
author: kaushika-msft
ms.author: kaushika
ms.reviewer: shakrish, xuehongg
ms.topic: troubleshooting
ms.date: 12/14/2026
ai-usage: ai-assisted
---
# Troubleshoot HTTP action issues in Azure Logic Apps

## Summary

This article helps you troubleshoot HTTP action issues in Azure Logic Apps, including 429 throttling, 408 timeouts, 502 gateway errors, and retry backlogs. Use it to identify the root cause and apply the right fix to restore your workflows.

## HTTP 429 responses occur when requests exceed a destination, gateway, or platform quota

### Symptoms

Requests exceed a destination, gateway, or platform quota.

### Cause

An HTTP 429 response means a component is rejecting requests because a rate or capacity limit has been reached. The constrained component might be the destination API, an intermediate gateway, or the Azure Logic Apps platform. The response and action error details matter: a destination quota isn't resolved by increasing workflow capacity.

Request pressure can come from parallel loop iterations, overlapping workflow runs, retries, and unrelated applications that share the same quota. A workflow can therefore receive 429 responses even when its own request volume appears modest. Repeated retries during the quota window can prolong the incident.

### Solution

Use the following guidance as applicable to your scenario.

- Reduce the volume of calls reaching the constrained destination or gateway. In the workflow designer, lower the concurrency of the enclosing **For each** loop. One concurrent iteration can provide temporary containment. Other workflow runs and other callers can still issue requests simultaneously, and even a sequential loop can exceed a requests-per-second quota.
- Respect the destination's **Retry-After** response and published quota window. Use bounded exponential retry spacing for transient throttling rather than rapid, repeated retries. Don't shorten a server-requested wait or increase retry counts to compensate for sustained overload.
- If throttling continues, reduce the producer's admitted rate or use a queue with consumers paced to the destination's shared quota. Account for all callers using the same identity, endpoint, or quota scope. Consumption platform throttling and destination throttling require different capacity remedies. Increasing Azure Logic Apps throughput doesn't remove a destination quota.

Recovery means new requests stop receiving 429 responses and backlog age decreases over a full quota window under representative load. Lower concurrency alone isn't proof of recovery.

## Repeated retries delay workflow completion and create a growing backlog

### Symptoms

Repeated attempts amplify dependency failures and delay new work.

### Cause

A retry policy can help a request survive a short-lived failure. It becomes part of the problem when the dependency remains unavailable or overloaded. Each original request generates more attempts, while unfinished runs accumulate. An action that spends a long time retrying isn't necessarily making one long-running HTTP request.

Distinguish time spent on individual attempts from time spent waiting between attempts. A growing backlog together with repeated failures points to a recovery policy that must be considered alongside the underlying dependency fault. Reducing the backlog by failing runs sooner doesn't, by itself, restore successful processing.

### Solution

Use the following guidance as applicable to your scenario.

- In the HTTP action's settings, replace an unnecessarily aggressive fixed or high-count retry policy with a bounded exponential policy that meets your recovery objective. Choose the retry count and spacing to fit the dependency's recovery behavior and the workflow's supported limits. Standard stateless workflows have different execution and retry constraints from stateful workflows.
- Reducing retries limits request amplification and waiting time, but it doesn't repair the dependency. It can cause runs to fail sooner. Persistent failures require a backend, network, authorization, or gateway fix rather than progressively larger retry allowances.
- Before enabling retries or resubmitting a run, ensure replay is safe. A backend can commit a POST or PATCH operation before the caller receives a timeout. Require a supported idempotency key or deduplication contract for operations that must not execute twice. If replay isn't safe, use a reviewed no-retry and explicit error-handling design instead.

Successful recovery means new requests complete within the approved recovery objective without an expanding backlog, not merely that failed runs finish faster.

## The HTTP action times out before long-running backend processing finishes

### Symptoms

The backend can't finish within a single outbound HTTP request's deadline.

### Cause

The HTTP action waits for a response only within the applicable request deadline. A backend can still be processing the operation after that wait expires, so a timeout doesn't prove that the backend rejected or canceled the work. You must interpret an HTTP 408 response or timeout-related action error with the elapsed time and the component that produced it; the status alone doesn't identify the limiting component.

The documented outbound HTTP request timeout defaults are **120 seconds for Consumption** and **225 seconds for Standard**. Standard configuration and intermediate gateways can affect the effective deadline. Increasing an overall action or workflow timeout doesn't remove a Consumption synchronous request limit. Retry duration, inbound caller timeout, run lifetime, and a single outbound request's response timeout aren't interchangeable.

These possible solutions apply when the request reaches the backend and its legitimate processing time exceeds the effective deadline. Domain Name System (DNS), Transport Layer Security (TLS), connectivity, authorization, and prompt gateway failures require their own remedies rather than a longer processing allowance.

### Solution

Use the following guidance as applicable to your scenario.

- For genuinely long-running operations, have the API promptly return **202 Accepted** with a **Location** polling URL. The polling endpoint must eventually return the final result, and every individual request must complete within its applicable deadline. Optimize or partition the backend operation if asynchronous processing isn't available.
- Use the built-in HTTP action's supported asynchronous pattern only with a compatible backend. If the action's asynchronous pattern is disabled, enable it through a reviewed workflow change after the backend contract is ready. For Azure Logic Apps Standard, use a stateful workflow for this durable polling approach. Don't convert a stateless workflow in place as an outage workaround.
- Preserve the required authentication, request method, request schema, and final-response schema when changing endpoints. Review authorization for polling separately, and never forward credentials to an unapproved polling host or place secrets in an endpoint URL.

A 202 response alone isn't completion. Recovery requires successful polling, a valid final response, and successful downstream processing.

## HTTP 502 responses occur when the gateway or upstream service fails

### Symptoms

A gateway or upstream service fails to return a usable response.

### Cause

A 502 response alone doesn't establish a timeout or prove that backend processing is too slow. A gateway can return it promptly because its upstream service is unhealthy, closes a connection, or fails to produce a valid response. A gateway can also generate a 502 for an upstream connection or timeout failure. You must tie the response status to the component's error details before choosing a remedy.

### Solution

Use the following guidance as applicable to your scenario.

- Have the gateway or dependency owner correlate the failed request with upstream health, connection, and application errors at the same Coordinated Universal Time (UTC). Repair the established fault in that component. If its evidence instead identifies a request deadline, use the outbound-timeout solution only after excluding connectivity failures.
- Don't increase retry counts or redesign the workflow for asynchronous processing solely because the status is 502. Recovery means the same supported request path produces valid responses and downstream actions can process them.

## The workflow can't resolve the destination hostname

### Symptoms

The workflow can't resolve the destination hostname.

### Cause

A name-resolution error occurs before the destination application can process the HTTP request. An incorrect hostname, a missing DNS record, or an inaccessible private DNS resolution path can prevent the action from reaching the service. Additional processing time at the backend can't resolve this failure.

### Solution

Use the following guidance as applicable to your scenario.

- Confirm that the configured endpoint hostname is the intended one. For a private destination, have the network owner restore the DNS configuration and resolution path used by the workflow's actual hosting and network configuration. A hostname resolving on an operator's workstation doesn't establish that the workflow can resolve it.
- Preserve the intended public or private access boundary. Recovery requires successful resolution from the workflow's execution path and successful completion of the HTTP action, not merely a correct-looking DNS record.

## The HTTPS connection fails because certificate trust or TLS negotiation fails

### Symptoms

The HTTPS connection can't establish the required trust or protocol agreement.

### Cause

A certificate or TLS handshake error prevents a usable HTTPS session. Possible causes include an expired certificate, a certificate that doesn't match the requested hostname, an incomplete certificate chain, or incompatible TLS requirements. These failures aren't evidence that business processing needs more time.

### Solution

Use the following guidance as applicable to your scenario.

- Have the endpoint or gateway owner correct the certificate, chain, hostname, or supported TLS configuration identified by the error. Keep the approved HTTPS hostname and required authentication intact. Don't bypass certificate validation or downgrade to unencrypted HTTP to make the action succeed.
- Recovery means the workflow establishes the approved HTTPS connection and receives the expected application response without weakening transport security.

## The workflow can't connect to the destination endpoint

### Symptoms

The workflow can't establish or maintain the network connection to the endpoint.

### Cause

Connection timeouts, refused connections, and connection resets can reflect different faults. Traffic might be blocked by a firewall or access restriction, routed to the wrong destination, or sent to a service that isn't listening. A reset can also originate from a gateway or backend. None of these symptoms alone establishes a long-running backend operation.

### Solution

Use the following guidance as applicable to your scenario.

- Have the network and dependency owners identify where the connection fails along the workflow's actual execution path. Restore the intended route, narrowly scoped access rule, private endpoint path, listening service, or connection handling according to the established cause.
- Don't remove security controls or enable broad public access as a workaround. Recovery requires the intended network path to carry successful requests under representative load. If connections work but the backend then exceeds the request deadline, address that separate processing-time problem.

## HTTP 401 or 403 responses occur when authentication or permissions are rejected

### Symptoms

The destination rejects the request's authentication or access permissions.

### Cause

An HTTP 401 response commonly indicates missing or unacceptable authentication. An HTTP 403 response commonly indicates that access is forbidden, but the rejecting component might be an identity-aware service, a gateway policy, or a network access restriction. Neither status is normally repaired by extending the HTTP action's timeout.

### Solution

Use the following guidance as applicable to your scenario.

- Use the destination or gateway's error details to distinguish identity rejection from an access-policy restriction. For an identity failure, have the identity and dependency owners correct the approved authentication configuration, such as token audience, credential validity, or required permission. Grant only the access the workflow needs. For a network-policy rejection, restore the intended narrowly scoped network access rather than changing credentials.
- Never copy credentials from run history into an endpoint URL or disable authentication. Recovery means the intended workflow identity and approved request path are accepted without expanding access beyond the business requirement.

## The caller times out even though the workflow completes successfully

### Symptoms

The original caller stops waiting even though the workflow continues successfully.

### Cause

The caller's wait for the workflow response is separate from the workflow's outbound HTTP request. If the caller or an intervening gateway times out while the outbound action later succeeds, changing that action's timeout addresses the wrong deadline. The caller might also retry its original request, creating duplicate business operations while the first run is still active.

### Solution

Use the following guidance as applicable to your scenario.

- Align the caller's deadline, the intervening gateway's limits, and the workflow's response design. Where synchronous completion can't reliably fit those limits, use an agreed asynchronous acknowledgment and status contract rather than holding the caller open indefinitely. Acknowledge only according to the application's accepted-work contract, and retain a way to correlate the request with its final outcome.
- Make duplicate submissions safe through the supported idempotency or deduplication design. Recovery requires both a response the caller can handle within its deadline and a trackable final business outcome. A successful outbound action alone isn't enough.

## A managed connector fails because its limits differ from the built-in HTTP action

### Symptoms

A managed connector action is being treated as the built-in HTTP action.

### Cause

An action that calls an HTTP-based service isn't necessarily the built-in HTTP action. Managed connectors have their own service limits, authentication behavior, retry support, and dependency quotas. Applying a built-in HTTP timeout assumption to a connector can leave the actual constraint unchanged.

### Solution

Use the following guidance as applicable to your scenario.

- Identify the action's connector and use that connector's documented limits and retry guidance, together with the destination's quota. If the connector is throttled, reduce pressure within the applicable shared quota. If its connection or authorization fails, repair that connector's connection through the approved process.
- Don't replace a connector with a raw HTTP call without reviewing authentication, request and response schemas, and operational behavior. Recovery means the connector action succeeds within its supported constraints and downstream processing remains correct.

## HTTP failures persist without enough evidence to identify the failing component

### Symptoms

The available error details don't identify the failing component.

### Cause

Similar HTTP statuses can originate at different points in the request path. Changing timeouts or replay behavior without knowing which component failed can hide the real fault or duplicate backend work.

### Solution

Use the following guidance as applicable to your scenario.

- Involve the dependency owner or Azure support before making speculative changes. Share only redacted resource and workflow identifiers, UTC incident times, request correlation IDs, and relevant error details. Don't share signed content links, callback URLs, credentials, authorization headers, or business payloads.
- Keep the current security boundaries and replay safeguards in place until the cause is established.

## A workflow configuration change causes new failures or disrupts other workflows

### Symptoms

A workflow fix can affect active processing or introduce a new failure.

### Cause

Changes to concurrency, retries, endpoints, or response contracts can alter business behavior even when they remove the original error. Standard application deployments can affect multiple workflows, and restoring an earlier definition doesn't reverse operations already committed by a backend.

### Solution

Use the following guidance as applicable to your scenario.

- Use the workflow's established release process and retain the complete, reviewed artifact from immediately before the change. For Standard, deploy from the complete current application project. An application deployment can restart the app and affect every workflow it hosts; use an approved deployment window and the existing pipeline or package mechanism.
- Observe new legitimate runs on the changed workflow version. Don't replay production requests merely to test recovery; any test submission requires approval and safe replay semantics. Existing runs can continue using their original workflow version.
- If the change causes a regression, obtain rollback approval and restore the reviewed prior artifact through the same controlled release process. Standard rollback can replace app-wide content and restart the app. Don't redeploy a masked resource export as a complete definition or reconstruct credentials from run history. If the previous artifact is missing or uncertain, stop rather than improvise a replacement.

Rollback doesn't undo completed backend work. Reconcile partially completed or duplicated business operations with the dependency owner before any resubmission.