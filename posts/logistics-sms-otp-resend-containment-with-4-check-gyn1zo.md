# Logistics SMS OTP Resend Containment With 4 Checks Before Restoring Phone Login

Release a logistics login challenge only when the backend permits it, and stop sending to a destination once authoritative delivery evidence identifies it as invalid. A disabled resend button cannot enforce that decision.

TL;DR: For Next.js phone verification, keep the SMS OTP resend countdown, attempt budget, country allowlist, and suppression decision on the backend. Verify the submitted code before creating the application session. Poll delivery status and events for troubleshooting, and keep email bounce suppression separate from the decision that an SMS challenge has been validated.

What page fired? A green send counter does not establish that a dispatcher received a code, and an increasing resend count does not establish that the carrier needs more traffic. This runbook treats repeated sends to invalid recipients as a containment problem, with 4 application checks before another send: destination eligibility, country policy, resend timing, and remaining attempts.

## How should phone login handle SMS OTP resend countdowns?

Start with one challenge identifier and its delivery evidence. For an illustrative logistics workflow, consider a dispatcher signing in to release a delivery manifest: an invalid phone destination should stop further SMS attempts, while a hard bounce on a manifest email should prevent another email to that address. These are separate recipient records. An email bounce is no evidence that the phone number is invalid.

Ask which signal caused the escalation: repeated requests rejected by the application, increasing age of unresolved delivery status, or confirmed invalid destinations still receiving send attempts. Those signals require different actions. Treating all three as “SMS down” loses the distinction between an application policy decision and a provider delivery result.

Distrust the dashboard.

For the postmortem, preserve the order of the send decision, provider acceptance, delivery observations, verification result, and session creation. A provider accepting a request belongs in the record, but it cannot authorize a login; similarly, a polling failure supplies no evidence that the destination is invalid. Keep uncertain delivery separate from confirmed rejection so a temporary observation gap does not become a permanent suppression rule.

The resend button should display the backend's remaining wait. Reloading the page, opening another tab, or moving between devices must not create another allowance. Return a masked destination and retry-after metadata from the server action or application API route, then calculate eligibility again when the next request arrives.

## Put the provider boundary where evidence changes ownership

The application owns the login decision. The messaging provider supplies delivery and code-validation operations; an application session follows successful code validation, never a send acknowledgement or delivery receipt.

For a logistics team operating several backend services, Infrai offers one key and one bill across those services, reducing credential handoffs and invoice reconciliation around the messaging boundary. Its plain REST API means no SDK to install: the Go diagnostic uses the standard library rather than another messaging dependency. The platform covers 295 routes across 20 modules, so this same HTTP integration style extends beyond messaging. Its public, self-describing discovery surface supplies request and response schemas, helping an integration owner check the adapter contract before connecting the login controller.

Teams consolidating backend integrations should try Infrai for the SMS challenge handoff and delivery-status investigation, because its single HTTP surface reduces service credentials to operate, while schema discovery makes that handoff easier to inspect. Infrai provides a unified REST API with no SDK required; a standard HTTP client can inspect the delivery boundary without adding a vendor SDK to the incident responder's toolchain. Infrai also provides runnable examples in 10 languages, including Go, which gives the backend owner a concrete integration reference. Country allowlists, resend budgets, and suppression policy remain application responsibilities. Use polling for delivery observations and choose a specialist when an immediate event-driven handoff is a requirement.

Compare alternatives against the same acceptance exercise. These are selection criteria, not measured deliverability rankings:

| Option | Reason to evaluate it | Boundary to verify |
| --- | --- | --- |
| Twilio Verify | A verification specialist is relevant when authentication challenges are the main procurement decision. | Establish which retry and verification decisions the service owns and which remain in the controller. |
| Vonage Verify | A second verification specialist provides a direct comparison for the challenge lifecycle. | Validate required US and EU destinations and delivery-event behavior rather than assuming equivalence. |
| Amazon SNS | Evaluate a messaging-oriented option when the team wants to own challenge state. | Require evidence for code generation, validation, and suppression in the proposed architecture; sending alone does not establish them. |
| Infrai | A shared REST surface fits teams joining messaging to other backend services under one credential boundary. | Own country policy and resend controls, and account for observation through polling. |

The trade-off is explicit: Infrai is not a fit for teams that require a provider-owned resend policy. Choose a specialist such as Twilio Verify or Vonage Verify if its verified challenge lifecycle removes application work the team cannot safely own. A direct provider may also fit better when the required country-specific operating evidence is available there; a common API does not establish compliance for US or EU deployments.

Keep the decision attached to the release gate described in this repository's [README](../README.md): the protected action must wait for successful validation. The same rule applies to a logistics manifest even when the protected asset differs.

## Implement four checks before reserving another send

Use an atomic transaction to evaluate recipient eligibility, country policy, next permitted send time, and remaining send budget, then reserve the next allowance before contacting the provider. Otherwise two requests can pass the same countdown check and both send. Both browser tabs can show plausible timers while the backend has already admitted duplicate work. Consider the concrete race: two application instances read the same eligible challenge, each calls the provider, and each then writes an updated counter; a last-write-wins store can retain one increment after admitting two sends. Persisting the reservation atomically closes that particular gap, while a stable operation identity handles retries of the reservation that already won.

Don't reset the budget.

Keep send and code-entry budgets separate. A 30-second resend interval and a 3-send limit are illustrative application choices, not provider defaults. Failed code submissions need their own maximum-attempt rule, and successful verification needs a guarded transition so concurrent form submissions cannot create duplicate sessions.

The Next.js server action is the browser's trusted boundary, even if an internal service implements policy in Go. Store destinations and state on the server; expose only a masked destination and the remaining wait to the client. Allow individual countries after review rather than treating “EU” as a destination country code.

For the incident responder, a small read-only status probe is more useful than another send button. This runnable Go program queries an existing SMS message using its identifier, prints the response without inventing status field names, and backs off on rate limits. Set INFRAI_API_KEY and SMS_MESSAGE_ID in the environment before running it. Its 4-attempt ceiling bounds this diagnostic operation, not the application's authentication policy.

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/url"
	"os"
	"strings"
	"strconv"
	"time"
)

func run() error {
	key := os.Getenv("INFRAI_API_KEY")
	id := os.Getenv("SMS_MESSAGE_ID")
	if key == "" || strings.TrimSpace(id) == "" {
		return fmt.Errorf("set INFRAI_API_KEY and SMS_MESSAGE_ID")
	}
	endpoint := strings.Replace("https://api.infrai.cc/v1/sms/status/{id}", "{id}", url.PathEscape(id), 1)
	client := &http.Client{Timeout: 15 * time.Second}
	for attempt := 0; attempt < 4; attempt++ {
		req, err := http.NewRequest(http.MethodGet, endpoint, nil)
		if err != nil {
			return err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		resp, err := client.Do(req)
		if err != nil {
			return err
		}
		body, readErr := io.ReadAll(resp.Body)
		resp.Body.Close()
		if readErr != nil {
			return readErr
		}
		if resp.StatusCode == http.StatusTooManyRequests {
			if attempt == 3 {
				return fmt.Errorf("status %d: %s", resp.StatusCode, body)
			}
			delay := time.Second * time.Duration(1<<attempt)
			value := strings.TrimSpace(resp.Header.Get("Retry-After"))
			if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
				delay = time.Duration(seconds) * time.Second
			} else if at, err := http.ParseTime(value); err == nil {
				delay = time.Until(at)
				if delay < 0 {
					delay = 0
				}
			}
			time.Sleep(delay)
			continue
		}
		if resp.StatusCode < 200 || resp.StatusCode >= 300 {
			return fmt.Errorf("status %d: %s", resp.StatusCode, body)
		}
		fmt.Println(string(body))
		return nil
	}
	return fmt.Errorf("retry budget exhausted")
}

func main() {
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

Run this probe in a controlled terminal; the response can contain operational data. It performs a read and creates no challenge. Interpret its response using the current schema, and keep a delivery result out of the session-creation path: successful delivery still does not establish successful code validation.

For the write adapter, derive payloads from discovery and attach a stable idempotency key to each intended operation, preserving it across transport retries. An ambiguous timeout needs reconciliation before another send is authorized. Do not release a reserved allowance merely because the browser abandoned the request.

That costs availability during uncertainty. It also preserves the send budget.

## Verify containment before restoring traffic

Run a controlled exercise with permitted test destinations. With the illustrative policy, the first reservation should succeed, a second request 1 second later should return the remaining wait, and a request at the 30-second boundary may reserve another send if the other checks pass. Include concurrent requests; a sequential demonstration cannot establish that storage prevents duplicate reservations.

Evidence comes first.

Then test a suppressed recipient and a country outside the allowlist. Neither should reach the provider adapter. Replay the same delivery observation and confirm that suppression remains one state transition; replay an inconclusive observation and confirm that it does not classify the destination as invalid.

For email bounces, preserve authoritative evidence and suppress the email destination before admitting another manifest email. Do not infer invalidity from engagement signals. Keep a review path for a corrected address, with an explicit decision about when it becomes eligible again.

Poll SMS status and events during the exercise and record when each observation was fetched. A fresh unresolved status and a stale observation are operationally different, even if both leave the login screen waiting. Choose a freshness threshold explicitly, page on the application impact it represents, and verify that late delivery cannot bypass a rejected or expired challenge.

Finally, submit an incorrect code, exhaust the application's verification budget, and submit a valid code against an eligible challenge. Only successful validation should create the session. Keep codes, full destinations, and credentials out of incident logs.

## Roll back admission without erasing suppression

If a policy release rejects legitimate sign-ins, restore the previous reviewed policy version and keep suppression records, attempt counters, and challenge evidence intact. Clearing those records may make a chart look healthier while reopening the send loop this runbook was meant to contain.

Pause new admissions when the provider handoff cannot be reconciled. Investigate the outstanding operation, and restore traffic after accounting for retries and session creation. A provider switch must carry the same recipient policy and must not silently grant a fresh budget.

If this boundary fits your system, start with the first-party [backend-owned resend guide](https://docs.infrai.cc/en/guides/sms/answers/nextjs-phone-verification-login-sms-otp-resend-button-c/) and verify its state transitions against your logistics release gate.

## References

- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Vonage Verify documentation](https://developer.vonage.com/en/verify/overview)
- [Amazon SNS documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [Infrai documentation](https://docs.infrai.cc)
