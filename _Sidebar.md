# mgz-pkmn

**[🏠 Home](Home)**

### Reference

- [Account & data](account)
- [CLI](cli)
- [Input format](input-format)
- [Sources & coverage](sources)
- [Languages](languages)
- [Outputs](outputs)
- [PDF binder](binder-pdf)
- [Checklist PDF](checklist)
- [Cache](cache)
- [Plugins](plugins)
- [Accessibility](accessibility)
- [Deployment](deployment)

### Project direction

- [Roadmap](roadmap)
- [Architecture decisions](Architecture-decisions)

<details>
<summary>Browse all ADRs</summary>

<!-- ADR-LIST-START -->
- [0001 — Record architecture decisions in this directory](0001-record-architecture-decisions)
- [0002 — Layer three open data sources with explicit priority order](0002-multi-source-lookup-priority)
- [0003 — Click for the CLI; uv for dependency management](0003-click-and-uv-for-cli-tooling)
- [0004 — On-disk response cache with mtime TTL + sticky URL overrides](0004-disk-cache-with-mtime-ttl-and-overrides)
- [0005 — ReportLab + `BinderLayout` dataclass for PDF presets](0005-reportlab-with-binderlayout-dataclass)
- [0006 — A single `Row` shape feeds every output writer](0006-row-as-shared-output-shape)
- [0007 — FastAPI backend + Server-Sent Events for streaming lookup results](0007-fastapi-and-sse-for-streaming-results)
- [0008 — Two-pass stable sort for compound row ordering](0008-two-pass-stable-sort-for-row-ordering)
- [0009 — `docs/` is the source of truth; the GitHub Wiki is a mirror](0009-docs-as-source-with-wiki-sync)
- [0010 — Single unified GitHub Project with per-area views](0010-unified-project-with-area-views)
- [0011 — Marketing site under `site/` (Astro + Tailwind, Cloudflare Pages)](0011-marketing-site-stack)
- [0012 — Open-core architecture for a paid Vendor tier](0012-open-core-architecture)
- [0013 — SQLite + Alembic persistent store for runs, collections, and wishlists](0013-sqlite-persistence-for-runs-collections-wishlists)
- [0014 — Buttondown for newsletter / email subscriptions](0014-buttondown-for-email-subscriptions)
- [0015 — Tally for marketing surveys (with a Buttondown migration clause)](0015-tally-for-surveys)
- [0016 — Production deployment topology — Cloudflare Pages + Render](0016-deployment-topology)
- [0017 — Tropical design system — sun + palm + coconut, paired light/dark tokens](0017-tropical-design-system)
- [0018 — split lookup cache into structural + volatile slices with stale-while-revalidate on pricing](0018-structural-vs-volatile-cache-with-swr)
- [0019 — Hosted-demo identity and auth posture](0019-hosted-demo-identity-and-auth)
- [0020 — eBay as a first-class pricing source](0020-ebay-pricing-source)
- [0021 — First-class TCGPlayer pricing via the TCGPlayer API](0021-tcgplayer-first-class-pricing)
- [0022 — Structured query DSL with dual-mode + smart auto-detect](0022-query-dsl)
- [0023 — Source ensemble for pricing display (with user-selectable preferences)](0023-source-ensemble-pricing)
- [0024 — Wire up `anthropics/claude-code-action` for `@claude` PR review](0024-claude-review-github-action)
- [0025 — Collections data model rework — separate-but-linked wishlists, promoted card identity, lifecycle as data, first-class snapshots](0025-collections-data-model-rework)
- [0026 — Source export colors from a parity-tested tropical palette module](0026-tropical-export-palette)
- [0027 — Default card quick actions for wanted and owned cards](0027-default-card-quick-actions)
- [0028 — Resend for newsletter subscriptions + a reason-branched welcome automation](0028-resend-for-subscriptions-and-automations)
- [0029 — Sealed items as parallel tables, condition as per-copy rows](0029-sealed-items-and-per-copy-condition)
- [0030 — Preferred AI tool roles and opt-in token-efficiency practices](0030-ai-tool-roles-and-token-efficiency)
<!-- ADR-LIST-END -->

</details>

### Contributing

- [Guide](contributing)
- [End-to-end tests](e2e)
- [Security policy](SECURITY)

---

Edit at [`docs/`](https://github.com/mgzwarrior/mgz-pkmn/tree/main/docs) — direct wiki edits get clobbered on the next sync.
