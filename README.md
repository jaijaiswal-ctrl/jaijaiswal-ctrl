Hi, I'm **Jai Jaiswal**, a CSE (AI) undergrad from Bengaluru. I mostly spend my time digging through open-source codebases, hunting down edge-case bugs in auth, backend, and network code, and sending fixes upstream.

### What I like working on

- **Auth, parsing, and protocol bugs.** Small oversights in input handling, hash validation, or packet framing usually break things in interesting ways. I like tracking those down to the root cause and locking them in with tests.
- **Reading existing codebases.** Before touching a module or filter, I prefer reading how the rest of the project actually works so the fix fits naturally instead of feeling bolted on.
- **Upstream contributions.** I'd rather get a clean, reviewed patch merged into software people actually rely on than keep a folder full of half-finished side projects.

---

### The Apache Software Foundation

Contributing to [`apache/shiro`](https://github.com/apache/shiro) (`3.1.0`) and [`apache/fineract`](https://github.com/apache/fineract) (`develop`) across HTTP/IP auth filters, cryptographic hash parsing, AOP annotations, and QueryDSL data-access migrations.

| Project / PR | What landed | Status |
| :--- | :--- | :--- |
| [shiro#3024](https://github.com/apache/shiro/pull/3024) | Only send HSTS header over secure requests in `SslFilter` (RFC 6797) | Merged |
| [shiro#3020](https://github.com/apache/shiro/pull/3020) | Reject null/blank IP addresses in `IpAddressMatcher` and reset matchers in `IpFilter` | Merged |
| [fineract#7487](https://github.com/apache/fineract/pull/7487) | Migrate `retrieveHook` to QueryDSL (`FINERACT-3509`) | Merged |
| [shiro#3016](https://github.com/apache/shiro/pull/3016) | Reject malformed Base64, extra whitespace, and null HTTP methods in HTTP auth filters | Merged |
| [shiro#3010](https://github.com/apache/shiro/pull/3010) | Reject malformed Shiro2, Argon2, and BCrypt hashes with `IllegalArgumentException` | Merged |
| [shiro#3009](https://github.com/apache/shiro/pull/3009) | Add JSR-250 annotation support to `shiro-aspectj` | Merged |

---

### Metasploit Framework · Rapid7

Contributing to [`rapid7/metasploit-framework`](https://github.com/rapid7/metasploit-framework) across LDAP/auth modules, network scanners, output cleanup, and CVE module metadata.

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#22460](https://github.com/rapid7/metasploit-framework/pull/22460) | Derive SSO domain from base DN in `vmware_vcenter_vmdir_auth_bypass` | Merged |
| [#22430](https://github.com/rapid7/metasploit-framework/pull/22430) | Remove duplicate target prefix in `db2_version` | Merged |
| [#22277](https://github.com/rapid7/metasploit-framework/pull/22277) | Remove duplicate target prefix in `pop3_version` | Merged |
| [#22268](https://github.com/rapid7/metasploit-framework/pull/22268) | Remove duplicate target prefix in `nntp_login` | Merged |

<details>
<summary><strong>View 9 additional merged CVE <code>DisclosureDate</code> metadata PRs (#22300–#22386)</strong></summary>

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#22386](https://github.com/rapid7/metasploit-framework/pull/22386) | Add verified `DisclosureDate` metadata to Novell MDM, Rails, Tomcat, and WordPress HTTP scanners | Merged |
| [#22382](https://github.com/rapid7/metasploit-framework/pull/22382) | Add verified `DisclosureDate` metadata to HP IMC, JBoss, and MS09-020 HTTP scanners | Merged |
| [#22380](https://github.com/rapid7/metasploit-framework/pull/22380) | Add verified `DisclosureDate` metadata to ePMP 1000 and HP IMC HTTP scanners | Merged |
| [#22379](https://github.com/rapid7/metasploit-framework/pull/22379) | Add verified `DisclosureDate` metadata to WordPress, ZENworks, and Zimbra HTTP scanners | Merged |
| [#22370](https://github.com/rapid7/metasploit-framework/pull/22370) | Add verified `DisclosureDate` metadata to `scanner/http` CVE modules | Merged |
| [#22368](https://github.com/rapid7/metasploit-framework/pull/22368) | Add verified `DisclosureDate` metadata to auxiliary and post CVE modules | Merged |
| [#22365](https://github.com/rapid7/metasploit-framework/pull/22365) | Add verified `DisclosureDate` metadata to `auxiliary/gather` CVE modules | Merged |
| [#22364](https://github.com/rapid7/metasploit-framework/pull/22364) | Add verified `DisclosureDate` metadata to `auxiliary/admin` CVE modules | Merged |
| [#22300](https://github.com/rapid7/metasploit-framework/pull/22300) | Add verified `DisclosureDate` metadata to `nginx_source_disclosure` and `admin/http` CVE modules | Merged |

</details>

---

### Mifos Web App · The Mifos Initiative

Fixing Angular state-management bugs, RxJS subscription leaks, `OnPush` change detection issues, and table sorting/filtering in [`openMF/web-app`](https://github.com/openMF/web-app).

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#4728](https://github.com/openMF/web-app/pull/4728) | Fix form control leaks, subscription leaks, and dialog safety in `FixedDepositProductAccountingStepComponent` (`WEB-1874`) | Merged |
| [#4708](https://github.com/openMF/web-app/pull/4708) | Fix pristine state, `OnPush` updates, and charge edit safety in `SavingsAccountChargesStepComponent` (`WEB-1856`) | Merged |
| [#4684](https://github.com/openMF/web-app/pull/4684) | Fix accounting rule cleanup, subscription leaks, and dialog safety in `SavingProductAccountingStepComponent` (`WEB-1823`) | Merged |
| [#4679](https://github.com/openMF/web-app/pull/4679) | Preserve saved account terms and overdraft values in `SavingsAccountTermsStepComponent` (`WEB-1820`) | Merged |
| [#4673](https://github.com/openMF/web-app/pull/4673) | Fix empty-array validation and tag-based rule crash in `EditRuleComponent` (`WEB-1814`) | Merged |
| [#4653](https://github.com/openMF/web-app/pull/4653) | Fix dialog crash, `OnPush` updates, and maker-checker handling in Manage Currencies (`WEB-1795`) | Merged |

<details>
<summary><strong>View 12 additional merged table sorting, filtering, and formatting PRs (#4505–#4652)</strong></summary>

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#4652](https://github.com/openMF/web-app/pull/4652) | Fix sorting, pagination, and refresh behavior on Bulk Import Documents (`WEB-1794`) | Merged |
| [#4642](https://github.com/openMF/web-app/pull/4642) | Fix sorting and filtering on Cashiers table (`WEB-1788`) | Merged |
| [#4639](https://github.com/openMF/web-app/pull/4639) | Fix sorting, filtering, and date formatting on Closing Entries (`WEB-1786`) | Merged |
| [#4611](https://github.com/openMF/web-app/pull/4611) | Fix sorting and filtering on Tellers table (`WEB-1763`) | Merged |
| [#4608](https://github.com/openMF/web-app/pull/4608) | Fix sorting on Floating Rate Periods table (`WEB-1761`) | Merged |
| [#4605](https://github.com/openMF/web-app/pull/4605) | Fix sorting and filtering on Loan Products table (`WEB-1759`) | Merged |
| [#4586](https://github.com/openMF/web-app/pull/4586) | Fix sorting and filtering on Manage Tax Components table (`WEB-1742`) | Merged |
| [#4583](https://github.com/openMF/web-app/pull/4583) | Preserve active filter when switching offices on Manage Holidays (`WEB-1737`) | Merged |
| [#4578](https://github.com/openMF/web-app/pull/4578) | Fix sorting and filtering on Manage Holidays table (`WEB-1735`) | Merged |
| [#4568](https://github.com/openMF/web-app/pull/4568) | Attach sort/paginator and fix nested column sorting on Standing Instructions History (`WEB-1724`) | Merged |
| [#4566](https://github.com/openMF/web-app/pull/4566) | Fix sorting and filtering on Share Product Dividend table (`WEB-1663`) | Merged |
| [#4505](https://github.com/openMF/web-app/pull/4505) | Fix End Time header and column sorting on Scheduler Job History (`WEB-1643`) | Merged |

</details>

---

### Find me

- LinkedIn: [linkedin.com/in/jaijaiswal-dev](https://www.linkedin.com/in/jaijaiswal-dev/)
- GitHub: [github.com/jaijaiswal-ctrl](https://github.com/jaijaiswal-ctrl)
