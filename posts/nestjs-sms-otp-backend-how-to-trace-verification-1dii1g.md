# NestJS SMS OTP Backend: How to Trace Verification, Audit, and Recovery

The page fires because a media order has settled but its receipt is waiting on NestJS SMS OTP buyer verification. In this backend example, the responder sees order `issue-42`, a payment-settled timestamp, and a two-factor authentication state that has not advanced; the messaging dashboard is green, which establishes very little about whether this reader can actually complete the purchase flow.

Short answer: for a NestJS two-factor authentication backend, use SMS OTP delivery and verification behind an application-owned boundary, with account and IP throttling, an audit log, and single-use recovery codes. Keep receipt dispatch tied to payment settlement and the required verification policy. Instrument the age of that blocked transition so the page identifies the next action.

Ask what page fired.

This example concerns a media marketplace selling a digital issue, where buyer verification is required before releasing the order receipt. That requirement is an explicit application policy for the example, not a claim that every receipt should require another authentication challenge. The integration question is how much work remains after selecting a messaging service; a successful send request cannot settle that question.

## What should a NestJS SMS OTP backend audit log reveal before paging?

Work backward from the receipt. Payment settlement, successful buyer verification, and receipt dispatch are separate events, and a useful incident record must let a responder distinguish an unsent challenge from an unverified challenge and a verified order whose receipt worker is stuck.

A provider delivery status is evidence about transport.

It doesn't establish that the buyer supplied the right OTP, that the application accepted it, or that the receipt job completed. That distinction changes both the signal and the response: resending a challenge after verification has succeeded creates noise while leaving the stalled receipt untouched. Suppose the audit record already contains verification success, followed by an unprocessed receipt job: another challenge would consume the buyer's attention, obscure the sequence support needs to understand, and provide no evidence about why the receipt worker failed to advance. That is the specific debugging trap the shared order identifier is intended to prevent.

For an illustrative policy, investigate a blocked verification transition after 120 seconds and page on a settled order still waiting after 600 seconds. These are proposed thresholds, not observed delivery times or service guarantees. The earlier signal should carry the reason: suppression, an account or IP limit, verification still pending, or a receipt job waiting after verification. A dashboard count without those transitions is a poor substitute for an incident timeline, particularly when the operator has to decide whether contacting the buyer or retrying a worker is appropriate.

Keep OTP values and recovery secrets out of that timeline. Record the order correlation identifier, a suitably protected account identifier, the decision, the timestamp, and the transport request identifier when one exists. Define retention and access rules before support staff get a search box.

## Step 1: Define the backend decision before choosing an adapter

The NestJS service should own a policy decision that can be exercised independently of the messaging adapter. Before sending a challenge, check suppression and apply both account and IP limits; use device fingerprint checks and lockouts as additional signals in that application policy. Suppression needs its own explanation because an opted-out or blocked number should not enter a resend loop merely because an order is waiting.

The trap is coupling receipt retries to OTP retries. A receipt worker that retries a settled order must not silently create another authentication challenge, and a messaging adapter must not decide that delivery means the account passed verification. Use a stable order transition identifier for deduplication, then persist verification success and the resulting receipt work together using an application transaction and a durable outbox.

The following runnable Go program is a local policy and instrumentation companion for the NestJS integration. All executable examples here use Go. It makes no network calls and models neither a provider response nor a production storage layer; its purpose is to make the ordering of checks and the proposed alert behavior inspectable before wiring those decisions into the backend.

Save it as `main.go` and run `go run main.go`. The 2-attempt account limit, 3-attempt IP limit, and fixed observation time are deliberately small example settings.

```go
package main

import (
    "encoding/json"
    "fmt"
    "time"
)

type Audit struct {
    OrderID string    `json:"order_id"`
    Event   string    `json:"event"`
    At      time.Time `json:"at"`
}

type Policy struct {
    Accounts map[string]int
    IPs      map[string]int
    Events   []Audit
}

func (p *Policy) record(order, event string, now time.Time) {
    p.Events = append(p.Events, Audit{order, event, now})
}

func (p *Policy) allow(order, account, ip string, suppressed bool, now time.Time) bool {
    if suppressed {
        p.record(order, "challenge_suppressed", now)
        return false
    }
    if p.Accounts[account] >= 2 || p.IPs[ip] >= 3 {
        p.record(order, "challenge_throttled", now)
        return false
    }
    p.Accounts[account]++
    p.IPs[ip]++
    p.record(order, "challenge_allowed", now)
    return true
}

func signal(settled, verified, receiptSent bool, age time.Duration) string {
    if !settled || receiptSent {
        return "no_action"
    }
    if age >= 600*time.Second {
        return "page_receipt_waiting"
    }
    if age >= 120*time.Second && !verified {
        return "investigate_verification_waiting"
    }
    return "observe"
}

func main() {
    now := time.Date(2026, time.December, 12, 3, 0, 0, 0, time.UTC)
    p := Policy{Accounts: map[string]int{}, IPs: map[string]int{}}
    for attempt := 0; attempt < 3; attempt++ {
        allowed := p.allow("issue-42", "buyer-17", "192.0.2.42", false, now)
        fmt.Printf("attempt=%d allowed=%t\n", attempt+1, allowed)
    }
    p.allow("issue-43", "buyer-18", "192.0.2.43", true, now)
    fmt.Println(signal(true, false, false, 180*time.Second))
    fmt.Println(signal(true, true, false, 660*time.Second))
    encoded, err := json.MarshalIndent(p.Events, "", "  ")
    if err != nil {
        panic(err)
    }
    fmt.Println(string(encoded))
}
```

The first two attempts are allowed; the third is throttled. The suppressed example contributes an audit event without consuming either counter. A 180-second verification wait produces an investigation signal, while a verified order still waiting at 660 seconds produces a receipt page. These outputs give the reviewer concrete decisions to check.

The counters are process-local and never expire. Production throttling needs a defined time window and atomic shared updates across application instances; copying this storage choice into a distributed NestJS deployment would let restarts reset limits and separate instances admit excess requests. Retain the decision boundary, then implement persistence and expiration deliberately. Also protect the send operation against duplicate execution: admission counters alone do not provide idempotency.

## Step 2: Choose the integration work you want to own

Compare the complete receipt workflow before counting SDK calls. A buyer verification adapter, a receipt transport, durable application state, and support diagnostics are different pieces of integration work, even when a vendor offers several of them.

| Option | Integration direction | Boundary to review for this workflow |
| --- | --- | --- |
| Twilio Verify | Evaluate a verification-oriented service using its Verify documentation. | Check its verification contract against account limits, recovery handling, and the separate receipt transport your application needs. |
| Amazon SNS | Evaluate SMS messaging within an AWS-based application. | Keep the application challenge lifecycle explicit when comparing a messaging interface with a verification service. |
| Vonage Verify | Evaluate another verification-oriented integration using its Verify documentation. | Review the supported verification workflow and how the application records success before releasing the receipt. |
| Infrai | A single REST contract spans 295 routes across 20 modules under one key, reducing the number of distinct integration surfaces as the backend adds capabilities. | SMS OTP delivery and verification fit this boundary; public discovery supplies request and response schemas, while recovery, fraud policy, and the audit record remain application-owned. |

These are different integration starting points. An existing AWS deployment might value its operational context more than reducing the number of service interfaces; a team seeking a verification-focused contract should examine the two Verify products closely. A broader backend API is attractive when the media application also needs other backend capabilities, but breadth alone does not establish that any vendor meets the team's verification policy.

The supporting advantage of public discovery is practical: an engineer can inspect schemas before committing adapter code. Do not guess request fields from a route name. For a minimal transport example, read an existing SMS status without assuming any response fields.

Save the following as `status.go` and run `go run status.go` separately from the policy example. Configure `INFRAI_API_ORIGIN` with the documented HTTPS API origin, `INFRAI_API_KEY` with your key, and `SMS_ID` with an existing message identifier. The origin is the host only; the program supplies the versioned path. It performs an authenticated read, checks status, bounds the response size, and retries HTTP 429 with exponential backoff while honoring a valid Retry-After value. No write is performed, so this example needs no write-idempotency key.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func run() error {
    origin := strings.TrimRight(os.Getenv("INFRAI_API_ORIGIN"), "/")
    key, id := os.Getenv("INFRAI_API_KEY"), os.Getenv("SMS_ID")
    parsed, err := url.Parse(origin)
    if err != nil || parsed.Scheme != "https" || parsed.Host == "" ||
        parsed.Path != "" || parsed.RawQuery != "" || parsed.Fragment != "" ||
        parsed.User != nil || key == "" || id == "" {
        return fmt.Errorf("set an HTTPS API origin, API key, and SMS identifier")
    }
    client := &http.Client{
        Timeout: 15 * time.Second,
        CheckRedirect: func(req *http.Request, via []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for attempt := 0; attempt < 4; attempt++ {
        path := strings.Replace("/v1/sms/status/{id}", "{id}", url.PathEscape(id), 1)
        target := origin + path
        req, err := http.NewRequest(http.MethodGet, target, nil)
        if err != nil {
            return err
        }
        req.Header.Set("Authorization", "Bearer " + key)
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        data, readErr := io.ReadAll(io.LimitReader(resp.Body, 65537))
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if len(data) > 65536 {
            return fmt.Errorf("status response exceeds local size limit")
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retry := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retry); err == nil && seconds >= 0 {
                if seconds > 3600 {
                    return fmt.Errorf("retry deferred beyond local wait budget")
                }
                if wait := time.Duration(seconds) * time.Second; wait > delay {
                    delay = wait
                }
            } else if deadline, err := http.ParseTime(retry); err == nil {
                if wait := time.Until(deadline); wait > delay {
                    delay = wait
                }
            }
            if delay > time.Hour {
                return fmt.Errorf("retry deferred beyond local wait budget")
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("status request returned HTTP %d: %s", resp.StatusCode, data)
        }
        fmt.Println(string(data))
        return nil
    }
    return fmt.Errorf("status retry budget exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Treat this output as restricted diagnostic material. Don't pipe full provider responses into the order audit log. The production adapter should select documented fields and record its observation time; this reader intentionally prints the response without inventing a schema.

Keep the communications contract narrow. For the broad REST option, plan diagnostics around polling, keep email recovery-code generation in the application, and choose a separate service if the design requires SMTP relay or voice, WhatsApp, or RCS. Treat geographic abuse controls and country-based spending cutoffs as application policy. Establish local delivery and compliance requirements independently; a vendor integration is not sufficient evidence of compliance.

No transport choice removes the need to test what a retry does to a settled order.

## Step 3: Attach audit and recovery decisions to the same trace

Once the adapter returns a verification result, the backend should persist an accepted success in its own audit tables and advance the order exactly once. The application must also decide how attempts expire, how lockouts are released, and what support staff may see. Those decisions are part of the backend example even though they are less compact than an SMS send call.

Recovery codes belong in that application boundary. Generate them with a cryptographically secure random source, display them through an authenticated enrollment flow, store protected verifiers rather than reusable plaintext secrets, and consume each code atomically so two concurrent requests cannot both accept it. Apply throttling to recovery verification too. This is a proposed implementation design, not a claim that the messaging provider manages recovery.

A recovery success should produce a distinct audit event and pass through the same authorization decision that releases the receipt; it should not masquerade as an SMS delivery event. A failed recovery attempt should leave the secret out of logs while retaining enough protected correlation data to investigate repeated abuse. Reissuing recovery codes should invalidate the previous set under an explicit account policy.

There is a real trade-off here. More detailed audit records help reconstruct a blocked purchase, but retaining unnecessary recipient or device data increases the amount of sensitive material support tooling can expose. Start with event transitions and identifiers, document access and retention, and add fields only when they answer an operational question.

For delivery diagnostics, let the support panel poll SMS status and show the observation time. A stale observation must remain visibly stale. Do not interpret the absence of a new observation as proof of either delivery or failure.

## Step 4: Page on a blocked outcome, then tune the threshold

Return to the original page: a settled order has no receipt. The instrumentation change is the link between that outcome and its last accepted transition, so the responder can see whether to investigate verification, inspect suppression, or recover receipt processing after verification already succeeded.

Before enabling a page, exercise the sample's decision cases and add production checks for duplicate settlement events, concurrent recovery attempts, and retries after the verification transaction commits. Validate durable state and the receipt outbox together. A green provider dashboard cannot establish those properties.

Thresholds have costs.

If 120 seconds routinely includes buyers who have stepped away from their phones, turning the early investigation signal into a page will create interruptions without offering a useful action. A 600-second page may also be inappropriate for the product's receipt promise; choose it using that promise and observed workflow data, then review both missed incidents and unnecessary pages. Those numbers are starting examples.

The final acceptance criterion is an actionable trace from payment settlement to receipt dispatch, with the verification decision visible in between. If a threshold wakes someone who cannot take a useful action, the false-positive cost belongs in the postmortem alongside the missing receipt.

## References

The comparison distinguishes verification-oriented interfaces from SMS messaging. Consult the primary documentation for exact product contracts before selecting an adapter; the local example above does not benchmark these services.

- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Amazon SNS SMS documentation](https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-phone-number-as-subscriber.html)
- [Vonage Verify documentation](https://developer.vonage.com/en/verify/overview)

## Further reading

- [NestJS rate limiting](https://docs.nestjs.com/security/rate-limiting)
- [OWASP multifactor authentication guidance](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [Go cryptographic randomness](https://pkg.go.dev/crypto/rand)
