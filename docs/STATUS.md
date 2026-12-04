# ServeAI status

**Reviewed 2 December 2026.** Repository baseline: [`91c88bf`](https://github.com/FahadIbrahim93/Htl-ServeAI/commit/91c88bf24f078d5714f768f6811234a06c47a8be). **Pre-production.** The guest experience is a simulation; it does not create real orders. The historical capability and evidence record is [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md).

## What is evidenced

| Capability | Evidence boundary |
| --- | --- |
| Guest QR/menu and AI waiter demo | Browser simulation; no persisted orders, durable kitchen tickets, or real AI waiter |
| Owner authentication and onboarding | Owner flow and tenant-scoped dashboard merged in [#15](https://github.com/FahadIbrahim93/Htl-ServeAI/pull/15); disposable auth and browser checks are linked in the historical record |
| Tenant foundation | Canonical migrations and disposable isolation checks exist; these do not establish pilot sign-off |
| Staff and kitchen | Staff invitations remain unmerged ([#26](https://github.com/FahadIbrahim93/Htl-ServeAI/pull/26), [#41](https://github.com/FahadIbrahim93/Htl-ServeAI/pull/41)); server order-to-kitchen flow is not implemented on the baseline |
| Environments | Internal staging is for test data only; [#42](https://github.com/FahadIbrahim93/Htl-ServeAI/issues/42) records the unresolved environment-access decision. No separate production release is verified |

## Next milestone: one-restaurant private pilot

One venue and one kitchen queue. The acceptance path is: scan a table QR, submit a server-validated order, see exactly one durable ticket, and recover that ticket after a kitchen reconnect. Use test data until release gates and owner approval are recorded. Payments, the AI waiter, and multi-branch operations are outside this pilot. The [PRD](PRD.md) describes the broader product; the [implementation plan](IMPLEMENTATION.md) describes release gates.

1. Replace the superseded dependency proposal: [#30](https://github.com/FahadIbrahim93/Htl-ServeAI/pull/30) closed without merging on 3 December 2026. Use [#43](https://github.com/FahadIbrahim93/Htl-ServeAI/issues/43) to track a compatible patch from current `main`; verify the dependency audit and exact-head CI before closing the issue. The old PR’s CI is not closure evidence.
2. Reconcile invitations under [#4](https://github.com/FahadIbrahim93/Htl-ServeAI/issues/4), resolve [#42](https://github.com/FahadIbrahim93/Htl-ServeAI/issues/42), then validate staging and operational gates in [#5](https://github.com/FahadIbrahim93/Htl-ServeAI/issues/5).
3. Build the menu/table and order-to-kitchen path in the [roadmap](ROADMAP.md), then verify retries, reconnect, isolated permissions, and documented manual fallback.

No current-head deployment, restaurant adoption, or pilot acceptance is established by this documentation.
