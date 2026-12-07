# Privacy Policy: SaaS Agent Runtime

**Effective date:** 2026-12-07

**Publisher contact:** `<PUBLISHER CONTACT EMAIL OR SUPPORT URL: fill in before hosting>`

"SaaS Agent Runtime" (the "extension") is a Chrome extension that provides a policy-gated Side Panel workspace and declarative DOM automation assistant for supported business SaaS web applications (currently QuickBooks Online), with an optional local command-line/MCP companion. This policy describes exactly what data the extension handles. It matches the disclosures made in the Chrome Web Store Privacy Practices tab.

## Summary

- The extension has **no servers, accounts, analytics, advertising or telemetry**. The developer receives no data from your use of it.
- By default, everything stays **in your browser**.
- If you **opt in** to the local companion (optional `nativeMessaging` permission), **redacted** page snapshots and error messages are passed to software **on your own computer**. That software may forward them to an MCP client or LLM provider **that you configure**. This is off by default.
- The extension **does not** collect browsing history, **does not** sell or rent data, **does not** transfer data to third parties for advertising, and **does not** use data to determine creditworthiness or for lending.

## What the extension accesses

| Data | When | Where it goes |
| :--- | :--- | :--- |
| **Website content** of the supported SaaS page you enabled it on (the page's controls, labels, values and error messages), after redaction | Only on origins you grant (`qbo.intuit.com`, `app.qbo.intuit.com`, `sandbox.qbo.intuit.com`) when you click "Enable QuickBooks Online" | Shown to you in the Side Panel ("Capture Snapshot"). Sent off the page only to the local companion if you enabled it (below) |
| **Cartridge files** (public, declarative JSON describing how to find controls on a supported site) | When you open the Side Panel or click "Force Refresh" | Downloaded from a GitHub-hosted address pinned in the extension. The request carries no page data; like any web request, the host sees your IP address and browser user agent. Stored in `chrome.storage.local` after validation |
| **Pending-action records** (action name, tab and control identifiers, timestamp) | Only while a confirmed action is being carried out | `chrome.storage.session` in the Side Panel; discarded when the browser session ends or you dismiss them. They contain no page text or field values |

The extension does not read your browsing history, does not read pages on any origin you have not enabled, and does not access cookies, passwords, or credentials.

## Redaction before anything leaves the page

A bundled **redaction floor** runs inside the extension's content script, on the page, before any snapshot or error message can leave it. It cannot be switched off by downloaded cartridges, which can only add stricter rules. It removes or masks:

- password fields and credit-card fields;
- ephemeral session identifiers in URLs (query parameters are stripped);
- tax identifiers (EIN/SSN patterns and tax-ID fields);
- bank account and routing numbers.

Redaction is automated and rule-based. It is designed to be conservative but cannot guarantee that every sensitive value on a page is recognized, so do not enable the optional companion on pages where you are not prepared to share what is visible.

## Optional local companion (Native Messaging)

The `nativeMessaging` permission is **optional** and requested only when you click "Connect Local CLI Host". The extension works for manual inspection without it. If you enable it:

- the extension exchanges messages over standard input/output with a companion program **you installed on your own computer**; nothing is sent to the developer;
- those messages include redacted snapshots, query results, action results and redacted error messages for the active supported page, and the companion's requests to act on it;
- every action that changes data requires your explicit **Approve** in the Side Panel; **Deny** leaves the page unchanged;
- if you connect an **MCP client** or choose an **external LLM provider** through the companion, the redacted content is transferred to that client or provider at your direction, and their own terms and privacy policies apply. LLM escalation is **off by default** and happens only if you configure it. The extension itself never contacts an LLM provider and holds no LLM credentials.

## Limited use

Data accessed by the extension is used only to provide its single purpose described above: operating the Side Panel workspace and, if you opt in, the local companion. It is not used or transferred for advertising, sold, used for creditworthiness or lending decisions, or read by humans except as you display it yourself.

## Your choices

- Revoke site or Native Messaging access at any time in `chrome://extensions` (the extension then disconnects and denies any pending approval).
- Click **Deny** on any confirmation prompt.
- Remove the extension to delete everything it stored.

## Security and code

The extension contains no remotely hosted executable code: downloaded cartridges are declarative JSON, validated (checksum and schema) before use.

## Changes

If this policy changes, the updated version will be published at this address with a new effective date.
