Hi, I'm **Jai Jaiswal**, a CS undergrad from Bengaluru. I mostly spend my time digging through open-source codebases, hunting down edge-case bugs in auth, backend, and network code, and sending fixes upstream.

### What I like working on

- **Auth, parsing, and protocol bugs.** Small oversights in input handling, hash validation, or packet framing usually break things in interesting ways. I like tracking those down to the root cause and locking them in with tests.
- **Reading existing codebases.** Before touching a module or filter, I prefer reading how the rest of the project actually works so the fix fits naturally instead of feeling bolted on.
- **Upstream contributions.** I'd rather get a clean, reviewed patch merged into software people actually rely on than keep a folder full of half-finished side projects.

---

### The Apache Software Foundation

Contributing to [`apache/shiro`](https://github.com/apache/shiro) (`3.1.0`) and [`apache/fineract`](https://github.com/apache/fineract) (`develop`) across HTTP auth filters, hash parsing, AOP annotations, and QueryDSL data-access migrations.

| Project / PR | What landed | Status |
| :--- | :--- | :--- |
| [fineract#7487](https://github.com/apache/fineract/pull/7487) | Migrate `retrieveHook` to QueryDSL (`FINERACT-3509`) | Merged |
| [shiro#3016](https://github.com/apache/shiro/pull/3016) | Reject malformed Base64, extra whitespace, and null HTTP methods in HTTP auth filters | Merged |
| [shiro#3010](https://github.com/apache/shiro/pull/3010) | Reject malformed Shiro2, Argon2, and BCrypt hashes with `IllegalArgumentException` | Merged |
| [shiro#3009](https://github.com/apache/shiro/pull/3009) | Add JSR-250 annotation support to `shiro-aspectj` | Merged |

---

### Metasploit Framework · Rapid7

Contributing to [`rapid7/metasploit-framework`](https://github.com/rapid7/metasploit-framework) across scanner modules, output cleanup, and CVE module metadata.

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#22430](https://github.com/rapid7/metasploit-framework/pull/22430) | Remove duplicate target prefix in `db2_version` | Merged |
| [#22277](https://github.com/rapid7/metasploit-framework/pull/22277) | Remove duplicate target prefix in `pop3_version` | Merged |
| [#22268](https://github.com/rapid7/metasploit-framework/pull/22268) | Remove duplicate target prefix in `nntp_login` | Merged |
| [#22300](https://github.com/rapid7/metasploit-framework/pull/22300)–[#22386](https://github.com/rapid7/metasploit-framework/pull/22386) | Add verified `DisclosureDate` metadata across HTTP, gather, admin, and post CVE modules (9 PRs) | Merged |

---

### Mifos Web App · The Mifos Initiative

Fixing Angular state bugs, RxJS leaks, `OnPush` change detection issues, and table sorting/filtering in [`openMF/web-app`](https://github.com/openMF/web-app).

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#4684](https://github.com/openMF/web-app/pull/4684) | Fix accounting rule cleanup, subscription leaks, and dialog safety in `SavingProductAccountingStepComponent` (`WEB-1823`) | Merged |
| [#4673](https://github.com/openMF/web-app/pull/4673) | Fix empty-array validation and tag-based rule crash in `EditRuleComponent` (`WEB-1814`) | Merged |
| [#4653](https://github.com/openMF/web-app/pull/4653) | Fix dialog crash, `OnPush` updates, and maker-checker handling in Manage Currencies (`WEB-1795`) | Merged |
| [#4652](https://github.com/openMF/web-app/pull/4652) | Fix sorting, pagination, and refresh behavior on Bulk Import Documents (`WEB-1794`) | Merged |
| [#4583](https://github.com/openMF/web-app/pull/4583) | Preserve active filter when switching offices on Manage Holidays (`WEB-1737`) | Merged |

*(Plus 10 additional merged table sorting, filtering, and date-formatting fixes across Cashiers, Closing Entries, Tellers, Loan Products, Floating Rate Periods, Tax Components, Holidays, Standing Instructions, Share Dividends, and Scheduler Job History.)*

---

### Find me

- LinkedIn: [linkedin.com/in/jaijaiswal-dev](https://www.linkedin.com/in/jaijaiswal-dev/)
- GitHub: [github.com/jaijaiswal-ctrl](https://github.com/jaijaiswal-ctrl)
