Hi, I'm **Jai Jaiswal**, a CS undergrad from Bengaluru. I mostly spend my time digging through open-source codebases, hunting down edge-case bugs in auth and network code, and sending fixes upstream.

### What I like working on

- **Auth, parsing, and protocol bugs.** Small oversights in input handling, hash validation, or packet framing usually break things in interesting ways. I like tracking those down to the root cause and locking them in with tests.
- **Reading existing codebases.** Before touching a module or filter, I prefer reading how the rest of the project actually works so the fix fits naturally instead of feeling bolted on.
- **Upstream contributions.** I'd rather get a clean, reviewed patch merged into software people actually rely on than keep a folder full of half-finished side projects.

---

### Apache Shiro · The Apache Software Foundation

Working on [`apache/shiro`](https://github.com/apache/shiro) (targeted for `3.1.0`) around HTTP auth filters, hash parsing, and AOP annotations.

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#3016](https://github.com/apache/shiro/pull/3016) | Reject malformed Base64, extra whitespace, and null HTTP methods in HTTP auth filters | Merged |
| [#3010](https://github.com/apache/shiro/pull/3010) | Reject malformed Shiro2, Argon2, and BCrypt hashes with `IllegalArgumentException` | Merged |
| [#3009](https://github.com/apache/shiro/pull/3009) | Add JSR-250 annotation support to `shiro-aspectj` | Merged |

---

### Metasploit Framework · Rapid7

Contributing to [`rapid7/metasploit-framework`](https://github.com/rapid7/metasploit-framework) across scanner modules, output cleanup, and CVE metadata.

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#22430](https://github.com/rapid7/metasploit-framework/pull/22430) | Remove duplicate target prefix in `db2_version` | Merged |
| [#22277](https://github.com/rapid7/metasploit-framework/pull/22277) | Remove duplicate target prefix in `pop3_version` | Merged |
| [#22268](https://github.com/rapid7/metasploit-framework/pull/22268) | Remove duplicate target prefix in `nntp_login` | Merged |
| [#22386](https://github.com/rapid7/metasploit-framework/pull/22386) | Add verified `DisclosureDate` metadata to Novell MDM, Rails, Tomcat, and WordPress HTTP scanners | Merged |
| [#22382](https://github.com/rapid7/metasploit-framework/pull/22382) | Add verified `DisclosureDate` metadata to HP IMC, JBoss, and MS09-020 HTTP scanners | Merged |
| [#22380](https://github.com/rapid7/metasploit-framework/pull/22380) | Add verified `DisclosureDate` metadata to ePMP 1000 and HP IMC HTTP scanners | Merged |
| [#22379](https://github.com/rapid7/metasploit-framework/pull/22379) | Add verified `DisclosureDate` metadata to WordPress, ZENworks, and Zimbra HTTP scanners | Merged |
| [#22370](https://github.com/rapid7/metasploit-framework/pull/22370) | Add verified `DisclosureDate` metadata to `scanner/http` CVE modules | Merged |
| [#22368](https://github.com/rapid7/metasploit-framework/pull/22368) | Add verified `DisclosureDate` metadata to auxiliary and post CVE modules | Merged |
| [#22365](https://github.com/rapid7/metasploit-framework/pull/22365) | Add verified `DisclosureDate` metadata to `auxiliary/gather` CVE modules | Merged |
| [#22364](https://github.com/rapid7/metasploit-framework/pull/22364) | Add verified `DisclosureDate` metadata to `auxiliary/admin` CVE modules | Merged |
| [#22300](https://github.com/rapid7/metasploit-framework/pull/22300) | Add verified `DisclosureDate` metadata to `nginx_source_disclosure` and `admin/http` CVE modules | Merged |

---

### Mifos Web App · The Mifos Initiative

Fixing Angular state bugs, RxJS leaks, `OnPush` issues, and table sorting/filtering in [`openMF/web-app`](https://github.com/openMF/web-app).

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#4684](https://github.com/openMF/web-app/pull/4684) | Fix accounting rule cleanup, subscription leaks, and dialog safety in `SavingProductAccountingStepComponent` (`WEB-1823`) | Merged |
| [#4673](https://github.com/openMF/web-app/pull/4673) | Fix empty-array validation and tag-based rule crash in `EditRuleComponent` (`WEB-1814`) | Merged |
| [#4653](https://github.com/openMF/web-app/pull/4653) | Fix dialog crash, `OnPush` updates, and maker-checker handling in Manage Currencies (`WEB-1795`) | Merged |
| [#4652](https://github.com/openMF/web-app/pull/4652) | Fix sorting, pagination, and refresh behavior on Bulk Import Documents (`WEB-1794`) | Merged |
| [#4642](https://github.com/openMF/web-app/pull/4642) | Fix sorting and filtering on Cashiers table (`WEB-1788`) | Merged |
| [#4639](https://github.com/openMF/web-app/pull/4639) | Fix sorting, filtering, and date formatting on Closing Entries (`WEB-1786`) | Merged |
| [#4583](https://github.com/openMF/web-app/pull/4583) | Preserve active filter when switching offices on Manage Holidays (`WEB-1737`) | Merged |
| [#4568](https://github.com/openMF/web-app/pull/4568) | Attach sort/paginator and fix nested column sorting on Standing Instructions History (`WEB-1724`) | Merged |
| [#4505](https://github.com/openMF/web-app/pull/4505) | Fix End Time header and column sorting on Scheduler Job History (`WEB-1643`) | Merged |

*(Plus 6 more merged table sorting/filtering fixes across Tellers, Loan Products, Floating Rate Periods, Tax Components, Holidays, and Share Product Dividends.)*

---

### Find me

- LinkedIn: [linkedin.com/in/jaijaiswal-dev](https://www.linkedin.com/in/jaijaiswal-dev/)
- GitHub: [github.com/jaijaiswal-ctrl](https://github.com/jaijaiswal-ctrl)
