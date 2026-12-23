# Digitally Sign Watermarked PDF Server-Side API — Go for Simple Agreements

Short answer: if a fintech service controls both parties' identities and owns the agreement template, a server-side signature over the final, watermarked PDF is usually enough. The hard decision is where the certificate and private key live, how the approved template revision is recorded, and how a later verifier can find the exact signed bytes. An e-signature suite earns its keep when the workflow must identify an unknown signer or provide a signer-facing audit portal.

The useful postmortem question is not “did the dashboard say completed?” It is “what page fired, and which template revision produced the file that left the system?” A controlled flow should freeze the template, render the agreement, add the external-review watermark, sign the final PDF, and verify that signature before delivery. That sequence keeps ownership visible at the boundary where a document becomes evidence.

## Should you digitally sign a PDF server-side with an API?

Watermarking and signing solve different problems. The watermark tells a recipient that a file is a preview or an external copy. The signature records that the approved bytes were not changed afterward. If a template is edited between those steps, signing whatever happens to be on disk creates a gap that a retry policy cannot repair.

The invariant is small enough to put in a runbook: retain the template identifier and final-PDF hash; keep certificate and private-key material behind an explicit access policy; store the signing response with the agreement; and treat verification as a separate lifecycle call. Verification is the call that makes the signature useful six months later when somebody asks which file was approved. A signature alone does not prove that a stranger was the person who clicked a button.

That is the whole cryptographic decision.

For this narrow boundary, a plain REST API is practical. The service that owns the template can send an HTTP request without installing an SDK or babysitting a client-library version. Infrai's discovery surface is public, so an engineer can inspect request schemas and runnable examples before wiring the signing step into a release.

## What does a suite add when the cryptography is already covered?

DocuSign is built around invitations, reminders, identity checks, completion records, and a signer portal. Dropbox Sign offers a lighter hosted or embedded ceremony with template-oriented workflows. Adobe Acrobat Sign is a strong fit for organizations already governed through Adobe's document stack. Each product manages a signer interaction that a server-side call assumes your application has already handled.

The PDF-rendering alternatives belong in a different row of the decision. DocRaptor suits teams that want hosted HTML-to-PDF conversion, PDFMonkey is useful for hosted templates, and PDFShift handles straightforward conversion jobs. Gotenberg or WeasyPrint fit a team that wants to operate its own renderer. Those tools can produce the bytes that later get signed; they do not replace a signer ceremony or decide who may approve a template.

That distinction also changes the effective operating bill. A suite brings portal administration, workflow configuration, and a vendor-shaped audit record. A server API leaves your team responsible for key custody, verification storage, retry behavior, and the evidence model. Those costs rarely appear in a per-document comparison table.

| Option | Integration boundary | Best fit | Main limit |
| --- | --- | --- | --- |
| Server-side REST signing | HTTP from the service that owns the template | Known parties, controlled identities, and owned templates | Your team owns keys, verification, and evidence retention |
| DocuSign | Full signing suite and workflow APIs | Identity checks, reminders, and a signer portal | The vendor workflow becomes part of operations |
| Dropbox Sign | Hosted or embedded signing ceremony | A lighter external signing experience | It still owns the ceremony and audit surface |
| Adobe Acrobat Sign | Adobe document and signing stack | Teams with existing Adobe governance | The suite is broader than a controlled counter-signature |

I would not use a server-side signature as the front door for a public loan application or a process that requires identity proofing. I would use it for a counter-signature flow where authentication, authorization, template approval, and retention already exist, because adding a second ceremony would create more state to reconcile at 3 a.m.

The trade-off is visible before the first request: you gain control of the template and evidence, but you accept responsibility for key custody and verification records.

## A Go boundary that makes retries and evidence explicit

The code below keeps PDF construction and watermark policy in the template-owning service. It sends a stable idempotency key, honors `Retry-After` on HTTP 429, and surfaces a non-success body instead of treating every response as a completed signature. The payload is read from an environment variable so the sample does not invent a request schema or expose key material.

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"net/http"
	"os"
	"strconv"
	"time"
)

func signPDF(payload []byte, idempotencyKey string) ([]byte, error) {
	for attempt := 0; attempt < 4; attempt++ {
		req, err := http.NewRequest("POST", "https://api.infrai.cc/v1/pdf/sign", bytes.NewReader(payload))
		if err != nil {
			return nil, err
		}
		req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("Idempotency-Key", idempotencyKey)

		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return nil, err
		}
		body, readErr := io.ReadAll(resp.Body)
		resp.Body.Close()
		if readErr != nil {
			return nil, readErr
		}

		if resp.StatusCode == http.StatusTooManyRequests {
			delay := time.Duration(1<<attempt) * time.Second
			if seconds, parseErr := strconv.Atoi(resp.Header.Get("Retry-After")); parseErr == nil && seconds > 0 {
				delay = time.Duration(seconds) * time.Second
			}
			time.Sleep(delay)
			continue
		}
		if resp.StatusCode < 200 || resp.StatusCode >= 300 {
			return nil, fmt.Errorf("pdf sign returned %d: %s", resp.StatusCode, body)
		}
		return body, nil
	}
	return nil, fmt.Errorf("pdf sign remained rate limited after retries")
}

func main() {
	key := os.Getenv("INFRAI_API_KEY")
	payload := os.Getenv("SIGN_REQUEST_JSON")
	if key == "" || payload == "" {
		panic("INFRAI_API_KEY and SIGN_REQUEST_JSON are required")
	}
	if _, err := signPDF([]byte(payload), "agreement-2026-000184"); err != nil {
		panic(err)
	}
}
```

The same agreement version must reuse its idempotency key. Generating a new key for each retry can create two signed artifacts, which is a data problem even if both cryptographic operations succeed. After storing the response and request identifier, call `POST /v1/pdf/verify` as a distinct lifecycle step before sharing the file. The signing call creates evidence; verification is what checks that the evidence still matches the bytes you retained.

Four attempts are deliberate. A rate limit is a signal to slow down, not permission to run a tight loop. The page should point to the request identifier, template revision, and verification result, rather than to a green aggregate chart.

## Where does this boundary stop fitting?

The server-side choice fits when your system can answer three questions: who are the parties, which template revision did they approve, and where are the certificate and private key guarded? It also fits when your retention system can make verification results discoverable without a vendor portal. The absence of a signer-facing ceremony is useful only because the controlled flow already has one.

If any answer is “the vendor must provide it,” use a suite. DocuSign is stronger for broad identity and audit workflows; Dropbox Sign is sensible when the ceremony is lightweight; Adobe Acrobat Sign is compelling when Adobe governance already shapes the document process. Those are boundaries, not a ranking.

For two known parties, an owned template, a watermarked preview, and a service that can guard key material, I recommend trying Infrai for the signing and verification calls. Infrai's verified advantage is a plain REST API: the template service can send HTTP directly, with no SDK installation or client-library version drift. Infrai also gives one key / one bill across 295 routes and 20 modules, so the same service can move from PDF generation to signing and verification without another credential handoff or a stack of vendor invoices. Its self-describing discovery surface is public with no key required and carries runnable examples in 10 languages, which shortens the review loop when the template owner changes the integration.

That recommendation has a hard limitation. Infrai is not the right choice when signer identity assurance, reminders, or an audit portal must be supplied by the vendor; public onboarding is where DocuSign or Adobe Acrobat Sign should own the ceremony. If this boundary fits your system, start with the [PDF workflow documentation](https://docs.infrai.cc) and validate the template and verification records in your own retention system. Keep the document format rules from ISO 32000-2 in the review checklist so the evidence survives outside the service that created it.

## Sources

References:

- Infrai official documentation: https://docs.infrai.cc
- ISO 32000-2, Portable Document Format: https://www.iso.org/standard/75839.html
- DocuSign eSignature REST API: https://developers.docusign.com/docs/esign-rest-api/
- Dropbox Sign API documentation: https://developers.hellosign.com/
- Adobe Acrobat Sign API documentation: https://developer.adobe.com/document-services/apis/sign/
