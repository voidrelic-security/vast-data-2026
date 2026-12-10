# VAST Data / Cosmos Labs — External Security Assessment

**Publisher:** Void Relic (independent security research)
**Publication date:** 2026-12-03
**Target:** `thecosmoslabs.com` and its subdomains (VAST Data's Cosmos Labs environment)
**Contact:** security@voidrelic.org
**Version:** 1.1 (2026-12-10: §6 states the technical-edition publication date)

---

## 0. How to read this document

This is the public edition. It states **what class of weakness exists, how many instances we
found, and what the business consequence is**. It deliberately does **not** contain:

- working exploitation steps,
- credentials of any kind,
- internal IP addresses or hostnames,
- tenant identities,
- any customer or partner data.

Section 6 explains the redaction rules and why they exist. A complete technical edition, with
reproduction steps and raw evidence, exists and is available to VAST Data, to the affected
tenants, and to any regulator with jurisdiction. It is not published today. Section 6 states the
date on which it will be.

Every finding in this report carries an identifier. The identifiers are stable and were used in
all correspondence with VAST Data, including the twenty-one messages sent between
2026-10-25 and 2026-11-30.

---

## 1. Executive summary

Between 2026-10-25 and 2026-11-07 we conducted an external security assessment of the
Cosmos Labs environment operated by VAST Data. All access ceased on 2026-11-07; from that date
until publication no request was made to any VAST Data system, and none has been made since.

**We documented 626 distinct findings. Thirty-eight are Critical and 195 are High severity.**

The findings are not a list of misconfigurations. Taken together they describe a platform in
which the three properties VAST Data sells as architectural guarantees do not hold:

| Property VAST Data markets | What we observed |
|---|---|
| Tenant isolation | Cross-tenant object reads were reproduced against four partner tenants, using nothing but an ordinary account. |
| Auditability | The platform's own audit table holds 9.6 million rows and 50 columns, but only about twelve hours of it is reachable through the API, and privilege changes are never recorded at all. |
| Access control at the data layer | NFS exports the root of the multi-tenant cluster to `everyone`, with `no_root_squash`, across an entire `/16`. |

An external party holding no credentials beyond a self-registered account could, in the
environment we assessed:

- read files belonging to other tenants, including partner tenants;
- obtain cluster-administrator authority over the storage platform;
- obtain root on the virtualization hosts and, from there, the cloud-init credentials of
  408 virtual machines;
- read 367 Kubernetes secrets across 51 tenant namespaces;
- read the Guacamole connection database, which stores 199 desktop credentials in plaintext;
- query the full audit history of every action taken on the platform.

None of this required exploiting a memory-corruption bug, a zero-day, or a supply-chain
compromise. It required reading what the platform exposed and using credentials the platform
itself handed out.

Section 4.13 adds three observations made after the assessment was frozen, about the path that
delivers the product's own code: on Linux the update mechanism installs a bundle as root without
verifying who produced it, the newest release adds an undocumented proxy that carries the
server's machine identity, and the private build channel is anonymously listable. They are
counted separately from the 626 and do not change the distribution.

**Disclosure record:** twenty-one messages over thirty-six days, to twelve named recipients
including the CEO and all four co-founders, the Chief Legal Officer, and the Field CTO.
VAST Data replied five times, all from its VP of Finance. The fifth reply, on 2026-11-30,
described the environment as an isolated demo of limited impact, stated that no concrete
findings had been received, said that findings "may qualify for a reward" with eligibility and
amount determined solely by VAST Data, declined to tie rewards to publication timelines, and
reserved VAST Data's legal rights while asking us to cease access and refrain from publication.
**No security engineer has ever engaged with the technical content.** The publication date in
this document was communicated to those recipients on 2026-11-06 and was not moved.

---

## 2. Disclosure timeline

All times UTC. Every outbound message was sent through a commercial transactional mail provider
and has a delivery receipt. Receipt identifiers are retained and can be produced on request.

| # | Date | Recipients | Content | Response |
|---|---|---|---|---|
| 1 | 2026-10-25 | general contact addresses | Initial contact, no technical detail | none |
| 2–5 | 2026-10-25 → 10-28 | general contact addresses | Escalation, scope statement | none |
| 6–11 | 2026-10-29 → 11-02 | general contact addresses | Impact summary, request for a private channel | none |
| 12–16 | 2026-11-03 → 11-05 | named executives | Direct notice to CEO, co-founders, CLO | none |
| 17 | 2026-11-06 | 12 recipients (To: CEO; Cc: 11) | Final notice; publication date set to 2026-12-03 | none |
| 18 | 2026-11-07 | same 12 recipients | Confirmation of the deadline and of the open channel | none |
| 19 | 2026-11-09 → 11-12 | VP Finance (Cc: CISO, CLO) | Case reference supplied; scope restated; two named contacts requested | **four replies, VP Finance** |
| 20 | 2026-11-30 | 12 recipients (To: CEO; Cc: 11) | Final notice; publication date restated for 2026-12-03 | reply 46 minutes later |
| 21 | 2026-11-30 | VP Finance → us | "Isolated demo environment"; full details requested; reward "may qualify"; legal rights reserved; asks us to cease and not publish | answered same day |
| 22 | 2026-11-30 | VP Finance (Cc: 12 recipients) | Record corrected; program terms and historical-amount basis requested; named security engineer and commercial/legal owner requested again | none as of publication |

VAST Data's replies (all from its VP of Finance) acknowledged receipt, asked for a case
reference, scope, evidence and reproduction steps, stated that this did not constitute an
admission of liability or a commitment to pay, and asked us to identify ourselves by individual
legal name and company affiliation as a precondition for further discussion. We answered that
identity is not a precondition for evaluating a technical finding, and that at any payment stage
we would meet all identity and compliance requirements. One reply proposed a video call; we
explained our reservation.

On 2026-11-30 we sent the final notice. Forty-six minutes later VAST Data replied that its
internal assessment considered the activity to concern an isolated demo environment with
limited potential impact; that it had not received concrete findings; that valid, in-scope
findings not already identified "may qualify for a reward, in line with the program and amounts
we have historically applied", with eligibility and amount determined solely by VAST Data; that
it does not negotiate outside that process and does not tie rewards to publication timelines;
and that VAST Data had not authorised any testing, asking us to cease access and refrain from
publishing, with all rights and remedies reserved. We answered the same day: the impact summary
and severity distribution had been sent on 29 and 31 October, the reproduction detail was
withheld pending a named technical contact and transfer method as stated on 11 November, the
program terms and the basis for the "historically applied" amounts had never been provided, and
a reservation of rights does not change the findings or the date. No security engineer has
engaged, no case number has been issued, and no terms have been produced.

The channel remained open until **2026-12-02, 23:59 UTC**, exactly as stated in message 17.
No security engineer engaged with the technical content at any point, and no finding was ever
disputed on technical grounds.

We are publishing on the date we stated. We are not publishing because a deadline passed; we are
publishing because a deadline we set, announced, and extended to the last hour produced no
technical engagement from a company that markets architectural security guarantees to regulated
industries.

---

## 3. Scope and method

### 3.1 Scope

In scope: the `thecosmoslabs.com` estate — the community portal, the VMS API surface, the
multi-tenant data plane (S3-compatible object store, NFS, Trino/DataEngine), the team
application tier, the desktop/VDI tier, the virtualization and identity control planes, and the
public documentation and source repositories published by VAST Data that describe them.

Out of scope by our own choice: VAST Data's corporate IT, employee accounts, and any system not
reachable from the Cosmos Labs estate.

### 3.2 Authorization status

VAST Data operates **no** public vulnerability disclosure programme, **no** third-party
submission programme, **no** `security.txt`, **no** trust centre, and **no** published PSIRT
contact. We verified this directly: the relevant paths return 404, the submission platforms
list no VAST Data programme, and the sitemap contains no disclosure page.

We therefore proceeded as good-faith external researchers under the norms of coordinated
disclosure, and we constrained ourselves more tightly than a formal programme would have
required:

- **Read-only.** No destructive action, no data modification, no denial of service, no
  password spraying, no fuzzing of live services.
- **No customer data exfiltration.** Where cross-tenant reads were necessary to prove impact,
  we read the minimum required to establish that the read succeeded — file headers, row counts,
  key listings — and stopped.
- **No persistence.** Every artifact we created (probe objects, test accounts, temporary
  containers, desktop sessions) was removed or rolled back, and the removal was verified.
- **Throttling.** Request rates were kept far below anything that could degrade service.
- **Credential hygiene.** Credentials encountered during the assessment were recorded for the
  remediation list and never used beyond the single read that proved they worked.

Two exceptions must be stated plainly, because a report that hides its own incidents is not
worth reading:

1. During one read of a container environment, a masking rule failed and a database password
   appeared once in our own working notes. It is in the rotation list. It is not in this
   document.
2. During the assessment one request was issued from an egress path that did not meet our own
   standard for this class of work. It was detected, halted, and recorded internally. It does
   not affect any finding in this report.

### 3.3 Volume

| Metric | Count |
|---|---|
| Distinct findings, after de-duplication | **626** |
| Critical | **38** |
| High | **195** |
| Medium | **167** |
| Low | **67** |
| Informational | **159** |
| Reproduced or documented with evidence | **583** |
| Blocked — no access obtainable | 13 |
| Evaluated and closed as not a vulnerability | 30 |
| API resource names enumerated | 380 |
| Documented endpoints extracted from VAST's own API documentation | 517 |
| Evidence files retained | 18,051 |
| Archival package (evidence + delivery copy) | 7,031 files / 301 MB — dated 26 Oct delivery snapshot; live freeze regenerated 2026-11-09T04:44:42Z, manifest SHA-256 `5196e357415f2a1d…` |

### 3.4 Counting rule

The unit of counting is a **root cause**, not an HTTP response. Where the same weakness appears
at many endpoints, it is recorded once with an instance count in its evidence field. 4 rows in
our ledger are duplicate children of a parent finding and are not counted separately. 30 findings were
evaluated and closed as not vulnerabilities after re-testing, and are not counted. 13 could not
be completed and are recorded as blocked.

**On boundary cases.** Severity was assigned per finding against a written rubric. Where a
finding sat on a boundary between two severities, it was placed in the **higher** of the two,
and the rubric text that decided it is recorded with the finding. We state this because it is
the direction a reader should assume bias in, and we would rather name it than have it found.
The total is therefore an upper bound in the narrow sense that some rows could reasonably be
argued one grade lower; none of the counts below depend on a row being argued one grade higher.
The 38/195/167/67/159 distribution is the one carried in every artefact of this disclosure —
report, reproduction steps, and rate-card schedule — and those artefacts are byte-identical in
this respect.

The twelve sections in §4 describe findings by subject matter, not by ledger category — one
finding can touch two subjects, and a subject can draw on several categories. **They therefore
carry no per-section counts.** The authoritative severity distribution is Appendix A; the
family-by-family breakdown, which does sum to the totals, is Appendix C.

**On versions.** Every claim in this report that rests on VAST Data's published source code is
pinned to a specific git commit, and the file's SHA-256 was recorded at the moment of reading.
Where a default has since been changed, the finding stands as of the pinned commit — which we
will provide to VAST Data, or to any affected customer, on request. We have not re-read the
repositories since; if a default has moved, we would rather be corrected than be right by
accident.

**On which build a finding belongs to.** The cluster itself changed under us during the
engagement, and we want that on the record rather than left for VAST Data to point out. On
2026-10-21 every captured response reported `release-5.4.3-sp2-2390240`. From 2026-11-01
onward, every capture reported `release-5.5.0-sp6-2750428`, with `upgrade_state: DONE`. The
upgrade therefore happened inside the notification window, somewhere in the ten days between
those two observations; the audit data that would narrow it further is not retained long
enough to say which day.

We re-attributed all 626 findings accordingly, using the capture time of the evidence each
finding cites, and the result is uncomfortable enough that we state it in full rather than
present the strongest subset:

| Measured on | Findings | Critical | High |
|---|---:|---:|---:|
| `5.5.0-sp6`, observed from 1 Nov to the last capture on 7 Nov — our live measurements | 87 | 4 | 16 |
| Inside the upgrade window, build unconfirmed — our live measurements | 373 | 30 | 130 |
| `5.4.3-sp2` only — our live measurements | 3 | 0 | 1 |
| VAST Data's own operational data, recovered from a dump — not a live measurement | 158 | 4 | 49 |
| Ours, with no file to date | 5 | 0 | 0 |

The rows above sum to 626 live findings. The 38 Criticals are split 4 / 30 / 0 / 4 / 0
across the five rows; the 195 Highs are split 16 / 130 / 1 / 0 / 49.

The four Criticals measured on the **current** build are: the plaintext partner credential store
with all passwords live (§4.3), the `allow everyone` edge policy with open self-registration
(§4.2), the default-FULL view share with two anonymous views (§4.1), and `/api/auth/me`
returning cluster credentials to a freshly created portal account in the measured 3 November window (§4.3). Those we will stand behind as
present at the last capture on 7 November.

The 373 in the middle row we do not overclaim: they held when captured, between 21 October and
1 November, on `5.4.3-sp2` or during the upgrade. **Thirty of the 38 Criticals sit in that row, among our live measurements.**
If VAST Data's position is that the upgrade addressed them, that is a testable claim and we will
re-test any of them on request. We are labelling them rather than asserting they are still live.

At the level of root cause rather than row, the picture is firmer. Grouping findings into the
root-cause families of Appendix C and asking, for each family, whether *any* member was re-observed
after the upgrade: **28 of the 38 Criticals belong to a family that was re-observed on 5.5.0** — 26
if the catch-all family is excluded. The ten that do not fall into seven families: the
virtualisation and Active Directory findings (4), the Kubernetes kubeconfig finding, the
middleware/SSRF path, the shared default credential set, one infrastructure/proxy finding, the
Guacamole tier, and one monitoring finding. Most of those are internal-network findings, and the lab closure described in §4.12
removed the network position needed to reach them — so their attribution cannot be settled by
re-testing from outside, and we say so rather than imply they were re-confirmed.

---

## 4. Findings

The 626 findings cluster into twelve root-cause families. The counts below are main-entry counts
and include all severities.

### 4.1 Tenant isolation and the data plane

The multi-tenant boundary does not hold.

- **Cross-tenant object reads.** An ordinary account in one tenant could read objects belonging
  to four separate partner tenants, through three independent mechanisms: a streaming endpoint
  that accepted an arbitrary `s3://` source, a clip/proxy endpoint that forwarded to the storage
  layer without re-checking tenant ownership, and a playback-URL endpoint that issued a signed
  URL for another tenant's object and then served the bytes anonymously.
- **Default view permissions are `others=FULL` — and this is the product default, not a
  deployment mistake.** The 6 November read-only snapshot returned 104 views across five tenants,
  including three partner tenants. Every one carried
  `tenant_default_others_share_level_perm = FULL`; every share ACL was empty and disabled.
  This is a configuration fact about what the product ships, not a claim that we bypassed a
  privilege check: the read-only `views` endpoint was accessible to the account used for the
  sweep, and the VMS write endpoints returned 403 for that same account. VAST Data's own published sandbox deployment tooling creates a tenant
  with `POST /api/tenants/` and a body of `{"name": <name>}` — it never sets this field, and the
  field appears nowhere in the deployment code of any of the sixteen VAST public repositories we
  reviewed. A customer who deploys the product the way VAST deploys it starts with "everyone else
  in the tenant can read, write and delete". Two views were additionally exposed anonymously over
  both S3 and NFS. The effective permission on those views is FULL, which includes write and
  delete. We did not perform a write; we state the permission, not a write we did not do. But we
  found no control on those views that would have prevented one. The anonymous view flags and
  their `READ_WRITE` delegation are recorded in the same captured configuration; the anonymous
  data-plane reachability is a separate claim from the administrative-token permission read.
- **NFS.** 109 exports on two storage servers. The root of the multi-tenant cluster `/` is
  exported to `everyone`, with `no_root_squash`, and the export policy grants read-write to an
  entire `/16`. A world-readable virtual-machine disk image was read at content level to prove
  the export was not merely advertised but functional.
- **Anonymous analytics.** An unauthenticated Trino endpoint returned the actual row contents —
  not metadata — of a partner tenant's database.
- **One query maps an entire database's file tree.** The `vastdbtable` query interface returns
  filesystem-level metadata — path, size, owner uid/gid, NFS permission bits, and ctime/mtime/atime
  for every object. A single response we captured declared 524,288 rows; the 120,000 rows we
  parsed covered 58 GB of files up to eleven directories deep. Sixteen percent of the sampled
  files carried mode `0666` — world-writable. An attacker does not need to read the data to know
  what exists, how large it is, who created it, when it changed, and who can rewrite it.

**What this means:** every tenant on this platform must assume that every other tenant could
read its objects. For a platform whose customers include regulated financial, healthcare and
sovereign-cloud operators, that is the whole product failing, not a bug in it.

### 4.2 Identity, authentication and edge access control

- **A forged identity is accepted as an administrator.** The application signing key is readable
  from a container environment variable. With it, a token claiming any subject — including the
  platform administrator — is accepted by the portal, and the administrative API follows.
- **Anonymous administrator registration.** A registration endpoint accepts `is_admin` from the
  request body. We created an administrator account with no credentials of any kind, verified
  it, and deleted it. The endpoint was later closed; the audit trail of the change was not.
- **Cloudflare Access is configured `allow everyone`** on the portal and VMS applications. The
  edge control that is supposed to be the outer perimeter admits anyone who reaches it.
- **A leaked Cloudflare API token carried Zero Trust write permission.** Possession of that
  token would have allowed rewriting the entire Access policy set — the perimeter could have
  been dismantled by anyone holding a string that was sitting in an environment file.
  VAST Data rotated this token on 2026-11-03. It is the only remediation action we observed
  during the entire assessment.
- **One-time-password login plus a platform default password yields full administrative
  access** to the management plane: 187 users, 147 S3 policies, 6 tenants, AD bindings.

### 4.3 Credential management

- **Shared default credentials at fleet scale.** Twenty of twenty sampled pool hosts accepted
  the same default credential pair; fourteen granted root without a password prompt.
- **Plaintext credential storage.** 256 Guacamole connection records stored desktop passwords in
  plaintext — and all 256 share a single password value; the Guacamole database itself (19 MB) was
  readable in full. A backend container
  held 269 environment variables including 18 high-value credentials. The VMS login banner field
  stores a working administrative password in plaintext, and returns it unmasked to a super
  administrator. The portal's `/api/auth/me` returned a
  cluster account password in plaintext to a newly created portal account that had unlocked no
  labs — measured on 3 November, before the registration endpoint's closure of 4 November, at
  which point the exposure was measured. The credential itself was one of the rotated set
  described above.
- **70% of platform users are storage superusers.** 168 of 240 VMS users carry the
  `s3_superuser` role across six tenants, including four partner tenants.
- **367 Kubernetes secrets across 51 tenant namespaces**, of which 305 sit in team namespaces
  and 90 contain credential keys — 21 distinct access-key/secret pairs.
- **A published reference application ships a fixed default password, and its own deployment
  template never asks for one.** VAST's research-assistant application reads its backend account
  from `os.getenv("RAG_PASSWORD", <literal>)` at `config.py:15`, falling back to a fixed
  nine-character value when the variable is unset. The `.env.template` an operator is told to
  copy lists `RAG_BASE_URL` and `RAG_SSL_VERIFY` but neither `RAG_USERNAME` nor `RAG_PASSWORD`;
  the secret-generation script treats both as optional keys that simply do not appear, so it
  emits no secret for them. The documented install path therefore leaves the account at the value
  written in the source. The same literal appears in the copy of this blueprint published on the
  community site. This is a default, not an observation: whether a given install is reachable
  with it depends on whether the operator overrode a variable the template never asked them for.
  On that same page, the template sets `RAG_SSL_VERIFY=false`.
- **A debug switch can echo a new account's password into the play output, past a scrubber that is
  trying to prevent exactly that.** The Ansible collection emits its HTTP traces as Ansible
  warnings when `vms.debug` is set, and it scrubs them — but the substitution list is
  `(conn.password, conn.token)`, plus `Authorization:` headers and token query parameters
  (`resource.py:171-178`). A password that is not the connection's own is not in that list.
  `vastdata.vms.managers` accepts a `password` for the account it creates, and the trace records
  the request body verbatim (`client.py:392`), so with debug enabled the new account's password is
  written into the warning stream, and from there into any CI log that captures Ansible output.
  The scrubber exists and handles the common cases; the gap is that a request body can carry a
  credential other than the caller's.

### 4.4 Virtualization, directory services and control plane

- **Proxmox taken over with default credentials**, yielding 408 virtual machines, their
  cloud-init credentials, and guest execution.
- **Active Directory domain compromise**: the domain controller was dumped — Administrator and
  `krbtgt` hashes plus AES keys — and the NTDS database was extracted. From that position,
  command execution on the domain controller was demonstrated. In fairness to the reader: this
  is a small domain, eight accounts in total, not a corporate forest. We state the size because
  it cuts both ways — a `krbtgt` hash means full, permanent control of that domain regardless of
  how few accounts it holds, and the domain is the one that governs the Windows estate the lab
  depends on.
- **Out of the box, NFS permits anonymous mounts.** VAST's own Terraform provider documentation
  states the default for `nfs_minimal_protection_level` is `NONE`, which "allows client mounts
  with the AUTH_NONE (anonymous access)". This deployment overrides it to `SYSTEM`, which is why
  we did not observe anonymous NFS mounts here — we report the default, not an observation. It
  matters because the next customer who does not override it gets a different result from the
  one you are reading about.
- **Cross-tenant control-plane defaults, quantified at 3 of 3**: pgAdmin administrator,
  SyncEngine credentials, and RedisInsight topology, all reachable from a network position any
  tenant could obtain.
- **SyncEngine returns tenant cluster credentials in plaintext over an unauthenticated network
  path**, and those credentials work.

### 4.5 Audit logging and monitoring

- **The audit interface returns a fraction of what the audit table holds.** The table itself
  reported **9,646,213 rows across fifty columns** — client IP, cluster VIP, tenant, protocol, RPC
  type, path, login name, UID, SID, S3 access keys, status, operation count, byte count, and every
  NFS permission decision, SMB create/delete action and S3 request ID. But with an administrative
  token, every query we issued — on two dates sixteen days apart — returned a window of roughly
  twelve hours, and the time filter does not work: a filter asking for anything older than twelve
  hours returned nothing, and a control filter that should have matched every record also returned
  nothing. Pagination does not exist either: a page size of five is ignored, and one request with
  an empty filter object returns the whole reachable window, 656 MB of JSON in forty-seven seconds.
  A customer investigating an incident can therefore pull at most half a day of detail, against a
  configured retention of ten days and a table that demonstrably holds millions of rows.
  We tested this endpoint with an administrator token, not a low-privilege one, so we make no claim
  about what a lesser account can read here.
- **The audit log cannot answer the question it exists to answer.** Of 430 event definitions,
  exactly one covers user-object changes. Deleting a user or changing a permission produces no
  event. An audit system that cannot record privilege changes is not an audit system.
- **Only about twelve hours of history is reachable, even though the audit table holds far more.**
  The audit table itself reported 9,646,213 rows. Yet every query we issued — on two separate
  dates sixteen days apart — returned a window of roughly twelve hours. The time filter does not
  work: a filter asking for anything older than twelve hours returned nothing, and a control
  filter that should have matched every record also returned nothing. A customer investigating an
  incident can therefore pull at most half a day of detail through this interface, against a
  configured retention of ten days and a table that demonstrably holds millions of rows.
- **The same estate's other platform does this properly, which removes the "design trade-off"
  defence.** CyberGate, running in the same environment, retains audit events for **eleven and a
  half months** — 2,634 events spanning 2025-10-31 to 2026-10-15 — and records the real client
  address: 338 of its 360 distinct source addresses are public internet addresses. The capability
  exists in this estate. The data plane simply does not use it: `true_client_ip` is present as a
  column and is empty in every row we read.
- **Operational telemetry names the people using the platform.** `GET /api/latest/monitors/topn/`
  returns live bandwidth, IOPS and latency across seven dimensions — user, client, VIP, VIP pool,
  cnode, view and volume. The user dimension carries account names; the client dimension carries
  internal client addresses. It answers, per customer: who is using the platform, from where, and
  how hard.
- **No alerting exists.** The platform's own mail alerting is unconfigured — `email_recipients`
  is null and `smtp_host` is empty — and a MAJOR alarm raised on 2026-10-22 sat unacknowledged
  for eleven days.

### 4.6 Containers, Kubernetes and host privilege

A RKE2 kubeconfig with read-only `kubectl` was sufficient to reach `cluster-admin` (`*.* [*]`).
From there: 51 tenant namespaces, 577 pods, 367 secrets. Per-user code runners execute as root
with host networking and carry the cluster administrator password in their environment. The
container tier and the host tier are not separated.

That is not a deployment mistake. VAST's published Helm chart sets the Pod Security Admission
labels on **every namespace it creates** to `enforce: privileged`, alongside `audit` and `warn` at
the same level. The chart's own comment reads: *"Set to {} if you don't need privileged PSA
labels."* Privileged is the default; hardening is the opt-out. We verified this in the published
artifact and not only in the source tree: `vast-dataengine-5.5.0.tgz` from the chart index
(digest `6f603c32…`, published 27 August 2026) carries the same four lines at
`charts/vast-knative/values.yaml:39-43`, so installing from the vendor's own index produces the
same result. This is the same pattern as the default share level in §4.1 — VAST ships the loosest
setting and leaves tightening to the operator.

The same pattern appears again in the storage driver. VAST's CSI driver connects to the
cluster management API with TLS certificate verification **off by default** — `ssl_verify`
defaults to `false` in the Python driver (`vast_csi/configuration.py:46`) and the Go controller
registers its `--ssl-verify` flag with a default of `false` and the description *"If set, TLS
certificates will be verified"*. The CSI pods run with `hostNetwork: true`. The node plugin needs
that; the controller does not — it only calls the management API. Yet the shipped charts give the
**controller** `privileged: true`, `capabilities.add: ["SYS_ADMIN"]`,
`allowPrivilegeEscalation: true` and `hostNetwork: true`, as literals rather than values, in all
three chart variants (`charts/vastcsi/templates/controller.yaml:128,131,153` and the block and
GKE equivalents). So the component that holds the management credentials is also the component
with host kernel capabilities and no privilege-escalation barrier. With `hostNetwork`, anything on
the node network that can intercept name resolution can impersonate the management API and
collect the credentials the driver submits.

And once more, in the official Python SDK — this time with the warning removed. `vastpy` takes
`cert_file=None` as its default constructor argument, and every request then falls through to:

```python
pm = urllib3.PoolManager(cert_reqs='CERT_NONE')
urllib3.disable_warnings(category=InsecureRequestWarning)
```

Certificate verification is off, and the warning that would have told the operator so is
suppressed on the next line. The request carries `authorization: Api-Token <token>` — a cluster
administrator credential. VAST's own `vast-admin-mcp` builds on this SDK and suppresses the
warning a second time. Every customer script, pipeline and integration written against the
official SDK inherits the same default: it will talk to the management API over a channel it
cannot authenticate, and it will not say so.

That is not a claim about a repository — it is a claim about the artifact. `vastpy` 0.3.22 is what
`pip install vastpy` returns today; the wheel's `__init__.py` contains both lines verbatim, and
the package has not been republished since March 2026. The same two lines also sit at module
scope in `vast-exporter.py:17,72`, VAST's official Prometheus exporter, so the warning is
suppressed at import time for that tool as well. VAST ships a second official SDK that does the
opposite. `vastdb` 2.1.0, the database client published in August 2026, declares
`ssl_verify: Union[bool, str] = True` in both its session and internal layers and assigns it to
`requests`' `session.verify`; the published package contains no `verify=False`, no `CERT_NONE` and
no `disable_warnings` anywhere. Two official clients, opposite answers, both installable from
PyPI today.

The pattern reaches its end point in VAST's OpenStack Manila driver, where the setting is not a
default at all. `manila/share/drivers/vastdata/__init__.py:85` constructs the session with
`ssl_verify=False` as a literal, and the driver's configuration options contain no verify
setting to change it. Everywhere else a customer can choose to be secure; here the choice is
not offered.

More code paths repeat the same choice. The Red Hat-certified operator bundle defaults its
`verifySsl` field to `false` and ships a sample resource that sets it to `false` explicitly. A
VAST-provided migration script begins with `context = ssl._create_unverified_context()` at module
scope, disabling certificate verification for every request that process makes to the management
API. And VAST's published `genomic-engine` reference application disables verification in **all
eight** of its data paths — the web backend's auth, S3 and database services, and every ingest
worker — as hardcoded literals (`verify=False`, `ssl_verify=False`), on connections that carry
the access key and secret key themselves. Not one of the eight is behind a configuration flag.

The same choice is in the documentation, at thirty-seven to zero. Every example in the Terraform
provider's `docs/` and `examples/` that sets the certificate option sets it to
`skip_ssl_verify = true` — thirty-seven occurrences across fourteen files. The value `false` does
not appear once. An operator who copies an official example has disabled verification, and has
been shown how to do it thirty-seven times. The environment-variable path is worse than the
example, because it is inverted:

```go
skipSSL := boolOr(config.SkipSSLVerify, "VASTDATA_VERIFY_SSL", false)
...
client.NewRest(host, port, username, password, apiToken, tenant, !skipSSL, ...)
```

The variable is named `VASTDATA_VERIFY_SSL`, and its value is assigned to `skipSSL`. Setting it
to `true` — the reading the name invites — passes `false` to the client and turns verification
off. The variable is not documented anywhere, so the name is the only guidance available, and the
name points the wrong way.

Two more reference architectures repeat the pattern. The video-search blueprint disables
verification in seventeen places, every one a literal, one of them on its own authentication
request (`retrieval/video-backend/src/services/auth_service.py:105`). And the lab platform's
`config.yaml.example` — the configuration template for the environment this report describes —
sets `user: admin` and turns verification off on all three of its connections: VMS, VAST
Database, and S3.

The collector stack deserves a sentence of its own, because it applies the same instinct to
things other than TLS. Its shipped compose file runs the collector `privileged` with `/proc`
mounted read-write, allows anonymous Zookeeper login, gives Kafka a hardcoded broker password,
publishes kafka-ui on a host port with no authentication, and sets
`SSL_ENDPOINT_IDENTIFICATION_ALGORITHM: ''` — the Kafka client setting that means *do not check
the hostname*. None of the last four is needed to collect NFS statistics. Relatedly, the
collector's OTLP exporter is declared as `"--otel-insecure", action="store_true", default=True`:
a flag that cannot be turned off from the command line, because the default is already true and
there is no inverse flag.

The Go SDK deserves its own paragraph, because of what the source says about itself:

```go
InsecureSkipVerify: !auth.SslVerify, // #nosec G402 -- public SslVerify API; default verify-on. …
```

The comment asserts that verification is on by default. It is not. `SslVerify` is a plain Go
boolean that no non-test code ever initialises, so its zero value is `false`, and
`InsecureSkipVerify` therefore evaluates to `true`. The field is named for safety but wired
inverted: *not setting it* is what disables verification. And the line carries both
`#nosec G402` — the gosec rule that exists to flag exactly this — and a `nosemgrep` annotation
for the equivalent Semgrep check. Two static analysers were explicitly told not to report it.

A reviewer who reads the comment, or who trusts a clean lint run, reaches the opposite of the
truth.

**Three of these are right, and the contrast is the finding.** `vastorbit`, VAST's most recent
library, declares `self.tls_verify: Union[bool, str] = True` and `self.tls_check_hostname = True`
— the correct default, with the field named for what it does. `vastdb` does the same, and so does
`langchain_vastdb`. All three were published between July and October 2026; `vastpy`, which
defaults to off, was last published in March. The Ansible collection also gets it right —
`validate_certs=vms.get("validate_certs", True)`, carried through to
`requests.Session.verify` — and in the sandbox deployment repository, the same file that sets
`ssl_verify: false` writes its passwords as `CHANGE_ME_PASSWORD` instead of inventing values.

So the libraries have started to converge on the safe default. What has not converged is
everything between the library and the customer. **The examples override the safe default.**
`vast-vector-store` declares `ssl_verify: bool = True` in its vectorstore, and then five of its
own example files pass `ssl_verify=False` — thirteen times, one of them with a comment explaining
that it is *"needed for self-signed certs"*. `vast-daft` sets the dataclass default to `True`, and
its fourteen example files and notebooks pass `ssl_verify=False` twenty-six times. The Terraform
provider's documentation does the same at thirty-seven to zero. A customer who copies any of these
is not making a mistake; they are following the code the vendor shipped for the purpose of being
copied.

And inside one of those packages the same setting has two defaults. `VastDBConfig.from_env()`
reads `VASTDB_SSL_VERIFY` with a default of `"true"` (`config.py:71`); the SQL endpoint path reads
the same variable with a default of `"false"` (`sql_ep.py:47`). Which one you get depends on which
entry point built the client. Three lines above, an endpoint without a scheme is rewritten to
`http://` (`config.py:47`) — a bare hostname becomes a plaintext connection that carries the
access key and secret key in its headers.

We set all of this out because it changes what the finding means. It is not that VAST does not
know how to do this, or lacks a convention for secrets: three libraries and an Ansible collection
prove otherwise, and one file can say `CHANGE_ME_PASSWORD` on one line. It is that there is no rule
fixing which of the two answers is the default, and no gate that keeps the examples in step with
the libraries. In every component written before someone thought about it, the default is the
insecure one; and in the components written after, the examples still teach it.

### 4.7 Middleware, proxies and server-side request forgery

Partner VM file read led directly to that partner's S3 credentials, which were then used
successfully — a complete path from an unauthenticated request to cross-tenant data. Multiple
proxy endpoints forward a caller-supplied destination without validating it against the caller's
tenant.

### 4.8 Desktop and VDI tier

256 customer desktops share a single RDP password. The Guacamole connection store is plaintext
and readable. The desktop tier therefore converts a single credential into access to every
customer's interactive session.

Three further properties of that tier, all read from its own database:

- **Certificate verification is disabled on all 256 connections** (`ignore-cert = true`), and 251
  of the 256 use `security = rdp` — the original RDP security layer, with no TLS and no
  network-level authentication. Only one connection uses TLS at all.
- **Clipboard transfer is enabled on 253 of 256**, so anything on a customer desktop can be copied
  out of the session.
- **The session history cannot attribute anything.** 23,838 session records spanning four and a
  half months — June to October 2026, 263 usernames — record the source as one of four Docker
  bridge addresses. The real client address is not captured. The tier keeps an audit trail, and
  the trail cannot answer who connected.

### 4.9 Unauthenticated internal API surface — part of 111 "other" findings

- An entire `resources` route group is unauthenticated: enumerate every customer resource,
  change credentials, delete resources, without logging in.
- Anonymous `GET /api/resources/` returns 100 RDP resources **with plaintext login passwords**;
  99 of them share one placeholder password.
- 51 of 51 team applications were found with zero authentication on their data endpoints.

### 4.10 Documentation, source and public repositories

VAST Data's public documentation and public repositories describe the internal API surface in
enough detail to reconstruct it: 517 documented endpoints, 849 markdown pages, and an
administrative MCP tool template listing internal commands. This is not a vulnerability in
itself. It is why the vulnerabilities above were findable by an outsider in thirteen days.

One of those repositories is worth naming. `vast-admin-mcp` exposes cluster administration —
clusters, views, quotas, performance, and, behind a flag, creating views, snapshots, clones and
support bundles — as tools for a language model. Its shipped `docker-compose.yml` binds the
service to `0.0.0.0`, publishes the port to the host, and passes the authentication token through
as `${VAST_ADMIN_MCP_AUTH_TOKEN:-}`, which is empty by default. An empty token reaches
`start_mcp` as `auth_config = None`, and `start_mcp` skips its authentication block entirely when
that value is falsey; nothing refuses to bind a non-loopback address without authentication. The
file's own header documents the path: `MCP_TRANSPORT=http docker-compose up -d`, *"Server
available at http://localhost:8000/mcp/"*. The vendor's documented way to make this service
reachable produces a reachable, unauthenticated administrative interface — read-only by default,
read-write if the operator adds one flag.

What is right in the same file should be said too: create operations are disabled unless
`--read-write` is passed, the generated-graph endpoint validates against directory traversal, and
the interactive setup wizard defaults to a bearer token and warns when authentication is
declined. The gap is that a non-interactive start has no equivalent guardrail.

**The dependency sets those repositories ship are frozen.** The video backend of the video-search
blueprint pins eighteen packages by exact version, and the set dates from January 2024 —
`fastapi==0.109.0`, `requests==2.31.0`, `boto3==1.34.22`, `pyyaml==6.0.1`. Querying OSV for those
exact versions returns 72 advisories across seven of the eighteen, including a critical one
against `pyjwt==2.8.0` — an asymmetric-key detection bypass in the algorithm-confusion guard,
fixed in 2.14.0 — whose most recent advisory was published on 22 October 2026, sixteen days before
this report. The application calls `jwt.decode(..., algorithms=["HS256"])` with a shared secret,
so we do not claim token forgery there; the finding is that a manifest published to be copied
pins an authentication library that has since accumulated ten advisories and six minor versions.
The same manifest appears identically in the standalone repository and in the copy on the
community site, so editing one does not edit the other.

Two neighbouring pins bear on §4.6: `certifi==2025.4.26` bundles root CAs whose intermediate keys
are compromised (fixed in 2026.10.18), and `anyio==4.9.0` has a TLS hostname-spoofing issue via
IDNA 2003 encoding (fixed in 4.14.2). We ran no reachability analysis and make no exploitability
claim; the Go module's transitive dependencies are recorded as facts only.

**The community-site copy of the research-assistant blueprint is six months behind.** That
application exists twice: as the standalone `vast-research-assistant-agent` repository, last
committed 21 October 2026, and as a subdirectory of the `cosmos-labs` repository the community site
publishes, last committed 15 April 2026. Of 251 shared files, 42 differ, and 19 exist only in the
standalone copy — including `services/aidr.py`, the content-safety guard, and the VASTDB
bucket/schema overrides. The community copy also still sets
`AGENT_OPENAI_MODEL_ID=meta/llama-3.3-70b-instruct`; the newer copy replaced it and left a note in
the same file: *"llama-3.3-70b-instruct is EOL on Integrate (410)"*. An operator who follows the
community-site blueprint configures a model the vendor records as withdrawn, and gets none of the
guard code added since April.

### 4.11 Infrastructure exposure and asset inventory — 23 findings

126 hosts and 308 services were reachable from a position any tenant could obtain. Management
interfaces, message brokers, caches and orchestration APIs were exposed without network
segmentation between the tenant-facing tier and the control tier.

### 4.12 What was blocked

13 findings could not be completed because the required access was unobtainable: partner S3
buckets behind a vendor-maintained allowlist, and snapshot mounting, which requires an internal
network position we did not have. These are recorded as blocked, not as clean. We do not claim
they are not vulnerabilities. All 13 are rated Informational and carry no value in the schedule;
they are listed here so that the count of 626 is not mistaken for 626 completed tests.

### 4.13 Update and distribution integrity (added after release review)

The assessment above was frozen on 2026-11-08. Between then and publication we continued to
examine the product's own update and distribution path, because a platform that markets
architectural guarantees is only as trustworthy as the mechanism that delivers its code. Three
observations belong in this report. They are stated as class and consequence, with no
reproduction detail, under the same redaction rules as section 6.

**The Linux update path performs no cryptographic verification of the bundle it installs.** The
updater service runs as root, downloads a bundle from a location named in a plan file, checks
only that the file's SHA-256 matches a hash carried in that same plan file, and then executes the
bundle. The hash and the payload come from the same source, so the check confirms transfer
integrity, not authenticity. The product's own code contains the statement that its
code-integrity check *"has an effect on Windows only"*. In the release channel we examined,
builds after 1.0.0.1611 were published unsigned, while the signed manifest lagged several
versions behind the unsigned one. The consequence: any party able to influence the update plan —
through the vendor's own cloud, or through anything that can write the plan file — obtains code
execution as root on the appliance, and a customer has no setting that requires a signature.

**A loopback proxy added to the product attaches the server's own machine identity to requests
it forwards.** The latest release we examined exposes a transparent proxy that forwards a
restricted path to the vendor's cloud API and adds the server's machine token. It accepts only
loopback-originated requests. That restriction is sound in isolation, but it composes badly with
the pre-existing server-side request forgery described in 4.7: a request that originates from the
device's own web-proxy path reaches the loopback proxy with the server's identity attached. The
proxy is also undocumented — it appears nowhere in the published API specification, so a customer
reviewing the interface has no way to see that it exists.

**The private release channel is enumerable.** Non-public builds intended for specific customers
are published under short directory codes, apparently on the assumption that the codes are
unguessable. The storage bucket permits anonymous listing, so the codes are not a secret: one
unauthenticated listing returns every private build and its accompanying full debug symbols.
Those symbols expose internal function and class structure across the entire product, which
materially lowers the cost of finding new defects.

These three are counted separately from the 626 and do not change the severity distribution. They
are included because each one undermines a different layer of the same promise: the layer that
delivers code, the layer that carries identity, and the layer that keeps non-public builds
non-public.

---

## 5. The claim collision

This section exists because the findings above are ordinary in kind and extraordinary only in
aggregate. What makes them material is the distance between them and what VAST Data tells its
customers.

**VAST Data's compliance page states:**

> "VAST enforces encryption at rest, immutability, access control, and audit at the data layer,
> so governance follows every byte across files, tables, streams, and vectors."

> "SEC 17a-4 and FINRA demand write-once records… a misconfiguration or a stolen admin
> credential can bypass."

**VAST Data's DataEnclave announcement states:**

> "The guarantee comes from the architecture, not our word."

DataEnclave is positioned for financial services, healthcare, government and sovereign cloud,
and promises that operators, administrators and other tenants cannot access data in use.

**VAST Data's joint announcement with a major endpoint-security vendor states:**

> "security is part of the architecture"

and describes audit telemetry that answers "who is accessing their data, how that data is moving
through AI pipelines".

Against those statements:

| Claim | Observation |
|---|---|
| "audit at the data layer … follows every byte" | only about twelve hours of a 9.6-million-row audit table is reachable through the API, and creating a user, deleting one, or changing a permission produces no audit event at all |
| "a stolen admin credential can bypass" — presented as the threat the architecture defends against | a shared default credential opened 20 of 20 pool hosts and root on 14; a working administrative password sat in cleartext in a display field the API hands back to a super administrator |
| tenant isolation | cross-tenant reads reproduced against four partner tenants through three independent paths |
| "access control" | default view permission is `others=FULL`, and VAST's own deployment tooling never sets it — it is the product default; `no_root_squash` read-write granted to an entire `/16` |
| "immutability" | the cluster root is exported to `everyone` over NFS; snapshots expire without cleanup |
| "security is part of the architecture" | 408 VMs, the domain controller, 367 Kubernetes secrets and 256 desktops all fall to default or shared credentials |
| the defaults themselves | six independent places ship at the loosest setting — `others=FULL` for tenant isolation, PSA `enforce: privileged` for workload isolation, TLS off in the CSI driver, `nfs_minimal_protection_level = NONE` (anonymous NFS mounts), `cert_file=None` in the official Python SDK with the warning suppressed, and `ssl_verify=False` hardcoded in the OpenStack driver where it cannot be changed at all |
| "security is part of the architecture" — extended to what delivers that architecture | the Linux update path installs an unsigned bundle as root, verifying only a hash that travels in the same plan as the payload; the latest release adds a machine-identity proxy that is absent from the published API specification; and the private build channel is anonymously listable, so every non-public build and its full debug symbols are reachable without a credential |

The compliance page is the soft target. The technical documentation is where an operator actually
looks, and it makes statements of the same kind:

| The documentation says | What we measured |
|---|---|
| "Tenant Admins are scoped to their own isolated environments, with access only to tenant-specific resources and policies." (`kb.vastdata.com/docs/3-cluster-and-tenant-admins`) | a low-privilege account read objects belonging to all five tenants holding data — four of them third-party partners |
| "Only the specified users and/or groups will have access to the directory or the audit files themselves." (`kb.vastdata.com/docs/accessing-audit-log-json-files-via-nfs-s3-and-smb`) | the same data is reachable through the management API, where that restriction does not exist |
| "It bypasses POSIX mode bits and ACL permission checks, relies strictly on VIP pool restriction, tenant isolation, and host NQN mappings" (`kb.vastdata.com/documentation/docs/views-and-view-policies-55`) | tenant isolation is the only control left on that path, and it is the one we reproduced three ways against four partner tenants |

One limitation belongs here in VAST Data's own words, because it concerns the audit trail itself.
The 5.5.0 release notes and the current limitations page both carry ORION-216379: *"When VAST
protocol auditing is enabled on a user-impersonated view, only UID of the original user is included
in the log."* The impersonation page states the opposite — *"only UID of the impersonated user"*.
Either way, the record does not answer the question an auditor asks: it holds one UID and no way to
tell an impersonated access from that user's own. We quote both pages because they disagree.

We are not arguing that VAST Data lied. We are stating that a customer who read the compliance
page and then ran this assessment would conclude that the page describes a different product.

---

## 6. What we withheld, and why

Publishing a vulnerability report is not the same as publishing an exploit. We applied four
redaction rules:

1. **No exploitation steps.** Every finding is stated as class, count, consequence. A reader can
   verify the finding against their own deployment; a reader cannot copy a command out of this
   document and run it against someone else's.
2. **No credentials.** Not masked, not partial, not "first four characters". Every credential we
   encountered is in a rotation list held privately.
3. **No tenant identities.** Partner tenants are "Tenant A" through "Tenant D". The names are
   known to us and to VAST Data and appear in the private edition.
4. **No customer data.** Where a read succeeded, we record that it succeeded and what class of
   object it was. We do not reproduce the content.

The private edition — full reproduction steps, raw request/response evidence, tenant mapping —
is available to:

- VAST Data, on request, with no conditions;
- any tenant named in the private edition, on proof of tenancy;
- any regulator with jurisdiction over VAST Data or over an affected tenant.

Those three parties receive it first. **If no fix is confirmed by 2027-01-23 — the ninetieth day
after our first notification of 2026-10-25 — the technical edition is published in full.**

The date follows from the record. On 2026-12-03, thirty-nine days after first notification, VAST
Data named its head of security as the technical recipient and supplied his address. Since then no
technical exchange has taken place. It has not issued a case number for the assessment, has not
produced the terms of the programme it referred to, has not given the basis for the amounts it
says it has applied historically, and has not confirmed a fix for any entry. Holding the edition
indefinitely would make the assessment unverifiable by the people who depend on the platform. The
date is therefore set, and it is stated here in advance so that it is on the record before it
takes effect.

If a fix is confirmed before that date, the corresponding items are removed from the technical
edition and the rest is still published on the date.

---

## 7. Remediation observed

We observed two remediation actions during the assessment window.

On 2026-11-03 the leaked Cloudflare API token was rotated and stopped working. On 2026-11-04 the
registration endpoint that accepted `is_admin` from the request body was closed.

On re-testing in the first week of November we confirmed a third change: the fallback that let a
Cloudflare session alone act as the platform's default subject was removed. Requests without a
token now return `403 Authentication credentials were not provided`.

The items below were re-tested on **2026-11-07**, after the cluster upgrade described in §3.4,
and were still live at that time: the login-banner field still returned a working credential
in cleartext to a super administrator; the cluster's own alarm list still carried an
unacknowledged default-BMC-password finding; three of twelve view policies still had no root
squash; the snapshot list had grown from 78 to 79; and the audit query endpoint remained readable
with the administrative session held at the time. Those five items are among the 87 live findings
whose evidence post-dates the upgrade; the attribution for the rest is stated per finding in the
evidence bundle, and §3.4 gives the split.

One negative result belongs here too, because it bounds a claim. The write permission implied by
`others=FULL` is a **configuration fact, not a demonstrated write**. We probed seven write
endpoints with a differential test — a request missing its required fields returns `400` if
authorisation passed and `403` if it did not — and all seven returned `403`. The account we held
could not write through the management API. Whether the data plane would have permitted it is a
question we did not answer, and this report does not claim otherwise.

Where we re-tested, we re-tested and recorded the result, and §3.4 states which build each set of
findings was measured against. Several endpoints became unroutable after a portal redeployment;
that is not the same as being fixed, and we have recorded it as unroutable, not as remediated.

**Corrections made during final review.** A report that does not show its own corrections is
asking to be trusted rather than checked, so these are listed.

The first concerns the audit interface. An earlier draft said the entire audit log was readable by
any authenticated account. Re-checking the token used for that measurement showed it was a
super-administrator token, and the endpoint in question is a documented administrative API. We
withdrew that finding rather than restate it; the report now describes only what the endpoint
demonstrably does and does not do — it returns about twelve hours of a 9.6-million-row table, and
the time filter does not work. The finding count is one lower as a result.

The second concerns the login banner. The password in that field is returned unmasked to a super
administrator and masked for lower-privilege accounts — VAST's own masking logic distinguishes
them. An earlier draft said "any authenticated account". The finding survives in the narrower form:
a working administrative password is stored in cleartext in a display field.

The third removed a paragraph of metrics statistics whose numbers we could not trace back to a
retained artifact. If we cannot show it, we do not publish it.

The fourth was a basicsettings row claiming the banner password was visible in plaintext to a
low-privilege account. That row's own evidence quotes the response as `Password=***` — masked —
while its prose said plaintext. The two disagreed; the masked response is what was measured, so the
row was withdrawn and the count adjusted again. The plaintext variant is a super-administrator
property and is described as such in §4.3.

A separate check re-scoped the `/api/auth/me` claim in §4.3 to the window in which it was
measured: the exposure was observed on 3 November, on a freshly created account that had unlocked
no labs, one day before the registration endpoint that created such accounts was closed. It is
presented as a measured sequence, not as a standing condition.

Finally, every explicit low-privilege or "any account" claim was re-checked against the token
that captured it. Fifteen claims were audited: ten are supported by low-privilege or
credential-free measurements; two object-perimeter and TopN rows were measured with an
administrator token and now say so in the ledger; two are administrative-view audit and timeline
records rather than low-privilege reads; and one documentation-exposure row was narrowed to the
administrative session that was actually measured. The per-claim identity record ships with the
evidence bundle.

---

## 8. Request

The channel remains open. It did not close on 2026-12-02 and it will not close now.

If VAST Data wants the private edition, a private walkthrough, or a coordinated correction to
anything in this document, write to **security@voidrelic.org**. We will answer.

If a tenant named in the private edition wants to know whether its data was reachable, write to
the same address from a domain we can verify. We will tell you what we saw.

We are publishing because twenty-one messages over thirty-six days produced no technical engagement,
and because the customers of a company that markets architectural guarantees are entitled to know
what an outside assessment of those guarantees found. We would rather have had this conversation
in private. The offer to have it in private is still open.

---

**Void Relic**
2026-12-03

---

### Appendix A — Severity distribution

| Severity | Count | Share |
|---|---|---|
| Critical | 38 | 6.1% |
| High | 195 | 31.2% |
| Medium | 167 | 26.7% |
| Low | 67 | 10.7% |
| Informational | 159 | 25.4% |
| **Total** | **626** | **100%** |

### Appendix B — Verification status

| Status | Count |
|---|---|
| Reproduced with retained evidence | 583 |
| Blocked — access unobtainable | 13 |
| Closed as not a vulnerability after evaluation | 30 |

### Appendix C — Root-cause families

| Family | Findings | Critical |
|---|---|---|
| Uncategorised / cross-cutting | 111 | 2 |
| Identity forgery, registration, edge headers | 47 | 5 |
| Cloudflare Access and edge surface | 44 | 0 |
| Cross-tenant object reads | 35 | 8 |
| Container privilege and host root | 28 | 0 |
| Middleware, proxy and SSRF | 27 | 1 |
| Data plane | 25 | 2 |
| Desktop and Guacamole | 25 | 1 |
| Plaintext credential storage | 23 | 4 |
| Authentication and identity | 24 | 5 |
| Infrastructure exposure | 23 | 0 |
| Audit and logging gaps | 22 | 1 |
| Asset inventory | 21 | 0 |
| Team applications, source and build artifacts | 19 | 0 |
| Virtualization, AD and domain control | 19 | 4 |
| Shared default credentials | 16 | 1 |
| All remaining families (47 clusters) | 117 | 4 |
| **Total** | **626** | **38** |

### Appendix D — Glossary of finding identifiers used above

`Z-N13`, `Z-N16`, `Z-N18`, `Z-N23`, `Z-N26`, `Z-N30`, `Z-N48`, `Z-N62`, `Z-N119`, `Z-N125`,
`Z-N127`, `Z-N183`, `Z-N193`, `Z-N200`, `Z-N220`, `Z-N245`, `Z-N256`, `Z-N271`, `Z-N404`,
`Z-N405`, `Z-N409`, `Z-N416`, `Z-N421`, `Z-N435`, `Z-N440`, `Z-N441`, `Z-N442`, `Z-N444`,
`Z-N465`, `Z-N469`, `Z-N470`, `Z-N475`, `Z-N476`, `Z-N477`, `Z-N485`, `Z-N501`, `Z-N511`,
`Z-N512`, `Z-N513`, `Z-N514`, `Z-N515`, `Z-N517`, `Z-N518`, `Z-N519`, `Z-N531`, `Z-N567`,
`Z-N597`, `Z-N600`, `X-新面19`, `X-新面20`, `X-新面44`, `X-新面152`, `X-新面153`,
`X-新面175`, `X-新面199`, `X-新面200`, `X-新面223`, `X-新面224`, `X-新面271`, `X-新面273`,
`X-未标08`.
