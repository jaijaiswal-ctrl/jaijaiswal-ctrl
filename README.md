Hi, I'm **Jai Jaiswal**, a Computer Science undergrad at Tensor School of CS & AI (S-VYASA University, Bengaluru) focused on application security, offensive tooling, and upstream open-source engineering.

Most of my time goes into reading large production codebases, finding edge cases in authentication, protocol parsers, and stateful UIs, and shipping clean, tested fixes upstream.

### What I care about

- **Security-first engineering.** Whether it is password hash validation, HTTP auth filters, or network protocol framing, small edge cases turn into real vulnerabilities. I prefer fixing root causes with tests over patching symptoms.
- **Reading systems deeply.** Good patches come from understanding how a framework actually behaves end to end, from wire bytes and parsers to framework conventions and CI checks.
- **Contributing upstream, in the open.** I would rather land well-reviewed changes in software used in production worldwide than build throwaway side projects.

---

### Apache Shiro · The Apache Software Foundation

Contributing to [`apache/shiro`](https://github.com/apache/shiro) (targeted for the `3.1.0` release), focusing on authentication filter hardening, cryptographic hash parsing, and AOP annotation support.

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#3016](https://github.com/apache/shiro/pull/3016) | **HTTP auth filter hardening:** reject malformed Base64, extra whitespace, and null HTTP methods safely | Merged |
| [#3010](https://github.com/apache/shiro/pull/3010) | **Hash parsing validation:** reject malformed Shiro2, Argon2, and BCrypt hashes with `IllegalArgumentException` | Merged |
| [#3009](https://github.com/apache/shiro/pull/3009) | **JSR-250 annotation support** in `shiro-aspectj` | Merged |

---

### Metasploit Framework · Rapid7

Contributing to [`rapid7/metasploit-framework`](https://github.com/rapid7/metasploit-framework) across network scanner modules, output formatting, and CVE module metadata accuracy.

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

Contributing to [`openMF/web-app`](https://github.com/openMF/web-app), fixing Angular state-management bugs, RxJS subscription leaks, `OnPush` change detection issues, and table sorting/filtering across core banking workflows.

| PR | What landed | Status |
| :--- | :--- | :--- |
| [#4684](https://github.com/openMF/web-app/pull/4684) | **SavingProductAccountingStepComponent:** fix accounting rule cleanup, subscription leaks, and dialog safety (`WEB-1823`) | Merged |
| [#4673](https://github.com/openMF/web-app/pull/4673) | **EditRuleComponent:** fix empty-array validation and tag-based rule crash (`WEB-1814`) | Merged |
| [#4653](https://github.com/openMF/web-app/pull/4653) | **Manage Currencies:** fix dialog crash, `OnPush` updates, and maker-checker handling (`WEB-1795`) | Merged |
| [#4652](https://github.com/openMF/web-app/pull/4652) | **Bulk Import Documents:** fix sorting, pagination, and refresh behavior (`WEB-1794`) | Merged |
| [#4642](https://github.com/openMF/web-app/pull/4642) | **Cashiers table:** fix sorting and filtering (`WEB-1788`) | Merged |
| [#4639](https://github.com/openMF/web-app/pull/4639) | **Closing Entries table:** fix sorting, filtering, and date formatting (`WEB-1786`) | Merged |
| [#4583](https://github.com/openMF/web-app/pull/4583) | **Manage Holidays:** preserve active filter when switching offices (`WEB-1737`) | Merged |
| [#4568](https://github.com/openMF/web-app/pull/4568) | **Standing Instructions History:** attach sort/paginator and fix nested column sorting (`WEB-1724`) | Merged |
| [#4505](https://github.com/openMF/web-app/pull/4505) | **Scheduler Job History:** fix End Time header and column sorting (`WEB-1643`) | Merged |

*(Plus 6 additional merged table sorting/filtering fixes across Tellers, Loan Products, Floating Rate Periods, Tax Components, Holidays, and Share Product Dividends.)*

---

### Connect

- LinkedIn: [linkedin.com/in/jaijaiswal-dev](https://www.linkedin.com/in/jaijaiswal-dev/)
- GitHub: [github.com/jaijaiswal-ctrl](https://github.com/jaijaiswal-ctrl)
