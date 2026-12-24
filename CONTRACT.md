# Qualification — award-decision public contract facet (compatibility 1)

**Status:** documentation target for `@nuxt-layers/qualification`, not a package release or implementation acceptance. This is the Credentials-facing published subset of the approved [Qualification conceptual specification](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/qualification/capability-record.md), especially §§2.3–2.4, 3.1–3.3 and 5. All other conceptual requirements remain binding; this facet does not replace the full future Qualification contract.

Qualification alone determines awards. Credentials may independently issue a representation of a confirmed, permitted award; certification, legal recognition, issuer authority and current credential validity are separate facts. No Credentials dependency is required by Qualification.

```ts
export namespace QualificationAwardV1 {
export type Id = string
export type Instant = string // qualified UTC RFC 3339, millisecond precision
export type Revision = number // positive safe integer, source-owned
export type Scope = Readonly<{installationId:Id;tenantId:Id;ownerGroupId:Id}>
export type Ref = Readonly<{owner:string;type:string;id:Id;scope:Scope;revision?:Revision}>
export type Context = Readonly<{scope:Scope;actor:Ref;purpose:string;correlationId:Id}>
export type ReadResult<T> =
 | {state:'complete';value:T;scope:Scope;observedAt:Instant;asOf:Instant;freshUntil:Instant;revision:Revision}
 | {state:'partial'|'stale';value?:T;scope:Scope;observedAt:Instant;asOf:Instant;limitations:readonly string[]}
 | {state:'concealed'|'denied'|'unavailable'|'unknown';code:string;correlationId:Id}

 export type AwardQuery = {ref:Ref;subject:Ref;issuer:Ref;asOf?:Instant}
 export type Award = {
   award:Ref;decision:Ref;schemeRevision:Ref;subject:Ref;issuer:Ref;mandate:Ref;
   outcome:'award'|'refuse'|'refer'|'correct'|'suspend'|'withdraw'|'reinstate';
   status:'active'|'suspended'|'withdrawn'|'superseded'|'disputed'|'unknown';
   effectiveAt:Instant;recordedAt:Instant;effectiveUntil?:Instant;
   externalDecision?:Ref;predecessor?:Ref;appeal?:Ref;
   evidence:readonly Ref[];classification?:string;grade?:string;
   title?:string;framework?:Ref;recognition?:Ref;
   finality:'final'|'non-final'
 }
 export interface Service {
   getAward(c:Context,q:AwardQuery):Promise<ReadResult<Award>>
 }
}
```

The trusted server context is bound from IAM, never accepted from browser or caller-supplied assertions. The suite resolves actual resource owner and scope; require `qualification.award.view` (`qualification.award:view` registered action) and purpose/field permission. Scope and subject/issuer must match the actual record; cross-owner sharing requires explicit qualified grant; missing and concealed return indistinguishable absence, no leak through timing or fields. Reference revision is requested immutable historical revision if supplied; omission resolves current. Historical read is labelled with asOf and cannot establish current award. GET /api/qualification/v1/awards/:id, permitted asOf/revision, no personal subject or issuer selectors in URL; native service validates selectors against trusted target. Never expose grade or recognition where withheld; mandatory unavailable source evidence prevents complete current result. A final refusal is not a rejected request; only a current final active award or a positively confirmed corrective/reinstated award may be used for issuance. Suspended/withdrawn/disputed/superseded/unknown make affected reliance unavailable; no inference from scheme publication, case progress, transport receipt or external assertion. Source freshness comes from authoritative source and mandatory evidence; no extrapolation or reuse after validity/withdrawal. Recheck before consequential use. Consumer preserves original decision reference and revision; it must not alter award state. Follow Qualification error suffixes in §3.3: not-found/concealed, forbidden, stale-revision, dependency-unavailable, time-untrusted, throttled, unexpected, with safe correlation. No provider private storage.

Committed awardDecisionRecorded, awardCorrected, awardStatusChanged, appealResolved and impactReviewRequired version 1 events include scoped opaque aggregate reference, revision, sequence, scope, effective/recorded time, event ID and safe status; no raw evidence. Authenticated subscriber deduplicates; requery getAward, gaps/reordering never restore stale validity. No reverse static Credentials import. Isolated doubles must cover current final, historical, denied/absent, stale, corrected/withdrawn and unavailable evidence. Full interface and production conformance remain separately owned implementation obligations.
