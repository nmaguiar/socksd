```yaml
╭ [0] ╭ Target         : nmaguiar/socksd:build (alpine 3.25.0) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:be29c0d383450f2d7ccc24353d170b42af813b19ef5b6e3c2ac85
│                       │      │                   30769d12047 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cc11f1469c5ae8937283035e8f4819d68fa1a5169702d1203ef7e
│                       │      │                   2adc34f671e 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5483295c2a8683aeb4037bdd17e261c495fea26939c0b6142629b
│                       │      │                   f4bd4e26153 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:295adc8b9ddc119893793d55c1a018649a7b967521f78e004bb7a
│                       │      │                   260c9206c63 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5d52b0afe1bfc9cbabde0fc6c511e9404c47c0b7947b460c65bd9
│                       │      │                   8a6172cb36c 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9492feaae32d42907af81607ef7658287f03d1a062de2b664afef
│                       │      │                   cb93a157f32 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:15eda12b4d6c0ab71994ebf23198a784bb283c44422726675e1b8
│                       │      │                   f907fd96283 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.0 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bb62a25f4c38508c14ed5aee2c2e4366bdad7fcd1048b4bbfde3b
│                       │      │                   e4f0de1e959 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:11fca3eb3159c8b674f370d4ad0de93d102eee2ffca2371feaf40
│                       │      │                   342002d4d71 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : Doing pause or unpause of a transfer from within the write
│                       │      │                   callback could
│                       │      │                    result in a heap use-after-free and potentially a
│                       │      │                   double-free. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111480 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111480.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111480.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4102061 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111480 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111480 
│                       │      ├ PublishedDate   : 2026-12-20T20:20:31.113Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T14:19:23.733Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5a540699be206c6c212e8730837bac809c0b45e7b57e4ce7363b6
│                       │      │                   48e854e3cff 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : When Apple SecTrust handles certificate chain verification
│                       │      │                   during OCSP
│                       │      │                   stapling, curl skips its internal check and defers staple
│                       │      │                   evaluation entirely
│                       │      │                   to SecTrust. A staple it cannot validate counts as 'no
│                       │      │                   information' and the
│                       │      │                   handshake succeeds. This makes curl wrongly accept a staple
│                       │      │                   with a forged
│                       │      │                   signature, a stale 'good' staple and an 'unknown' staple. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-295 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111484 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111484.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111484.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4118610 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111484 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-111484 
│                       │      ├ PublishedDate   : 2026-12-20T20:20:32.103Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T14:19:24.45Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7da804f4308790f10b284dbf00f6c9a4fb7cc322f0638359301b5
│                       │      │                   40eac095fb3 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A mistake in libcurl made it do a Use-After-Free in some
│                       │      │                   circumstances with
│                       │      │                   the libcurl multi interface when tearing down a connection
│                       │      │                   that used an
│                       │      │                   OpenSSL provider. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111878 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111878.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111878.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4116527 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111878 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111878 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:01.3Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:42.05Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cd48db01d6b3fe7242508ea1366251a441840ad768346a6e01a4d
│                       │      │                   b7f7f16cb20 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : When performing transfers using OpenSSL 3 providers, libcurl
│                       │      │                    can cache a CA
│                       │      │                   certificate store on the multi handle. Certificates loaded
│                       │      │                   under a provider
│                       │      │                   library context can remain in this shared store after the
│                       │      │                   context is freed,
│                       │      │                   leaving dangling references and causing a
│                       │      │                   heap-use-after-free upon a
│                       │      │                   subsequent connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111952 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111952.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111952.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4122239 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111952 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111952 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:08.813Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:43.103Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:39d625beae286d2513eded3e2794f17a7a401a67f7e77cf07580d
│                       │      │                   ef7771d9624 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : When resetting the request state between two requests, the
│                       │      │                   function does not
│                       │      │                   properly clear the pending rewind flag, which leaves an
│                       │      │                   outdated client reader
│                       │      │                   stack attached to the session handle.
│                       │      │                   
│                       │      │                   If a redirected request fails because of for example an
│                       │      │                   invalid URL, the
│                       │      │                   orphaned stack persists into subsequent transfers instead of
│                       │      │                    being
│                       │      │                   reinitialized or freed.
│                       │      │                   When a subsequent non-HTTP protocol transfer reuses the same
│                       │      │                    handle, it might
│                       │      │                   read already freed memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111954 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111954.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111954.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4123190 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111954 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111954 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:09.03Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:43.48Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9461ccc3b1bf30bef46191e95468a49b3a0359114fc8ddc1a0f9d
│                       │      │                   6250a28a762 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw in libcurl makes use an already freed list of headers
│                       │      │                    when the transfer
│                       │      │                   first sent an email over SMTP or IMAP, the header list is
│                       │      │                   cleared and then the
│                       │      │                   curl handle is duplicated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125700 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-125700.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-125700.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl/issues/24144 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-125700 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-125700 
│                       │      ├ PublishedDate   : 2026-12-20T20:40:15.417Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:21:14.507Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:843ad9098332f5a4d78af4b17f33989115ffdc85a60f02bf82d85
│                       │      │                   07a973e7060 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : When writing a long cookie name and value to a Netscape
│                       │      │                   cookie jar, when
│                       │      │                   accessing a long request path, a remote HTTP server can make
│                       │      │                    `curl` write a
│                       │      │                   record that exceeds its line-length parsing limit.
│                       │      │                   Consequently, any
│                       │      │                   subsequent `curl` invocation reading from that same cookie
│                       │      │                   jar using
│                       │      │                   `--cookie` silently aborts parsing prematurely upon
│                       │      │                   encountering the too long
│                       │      │                   line, ignoring all subsequent valid cookies in the file. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-1284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111481 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111481.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111481.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4112912 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111481 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111481 
│                       │      ├ PublishedDate   : 2026-12-20T20:20:31.743Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T14:19:23.913Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:22c74affedcdbc5325b774867a88057fc5425410576bc82fc5f05
│                       │      │                   504a54087fe 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : curl can reuse a TLS session created for a transfer using a
│                       │      │                   particular scheme
│                       │      │                   when opening a new connection to the same hostname and port
│                       │      │                   using a different
│                       │      │                   scheme. The TLS session-cache key contains the hostname,
│                       │      │                   port, transport, TLS
│                       │      │                   backend, and TLS configuration, but it does not contain the
│                       │      │                   URL scheme or
│                       │      │                   application protocol family. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-295 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111950 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111950.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111950.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4122175 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111950 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111950 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:08.567Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:42.42Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:eda4a7f77f493315add314c88b2488713db2704f6b2bbc2ea4e43
│                       │      │                   a87c7e474d1 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : When `curl -O -J` encounters a `Content-Disposition:` header
│                       │      │                    lacking a usable
│                       │      │                   `filename=`, it can prematurely open and truncate an
│                       │      │                   existing file whose name
│                       │      │                   matches the URL-derived output filename. If a later
│                       │      │                   `Content-Disposition:`
│                       │      │                   header specifies that same filename, curl terminates with
│                       │      │                   return code 23,
│                       │      │                   but the file has already been truncated, violating its
│                       │      │                   documented no-overwrite
│                       │      │                   behavior. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-73 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111951 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111951.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111951.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl-www/pull/660 
│                       │      │                  ├ [4]: https://hackerone.com/reports/4124849 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-111951 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-111951 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:08.667Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:42.583Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5c92533612a7e54a4b9bff5fbe0c950bbc4a27e8f92ffa5c35ee1
│                       │      │                   88bad01db7e 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124333 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124333.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124333 
│                       │                         ├ [3]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │                         ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-124333 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:766b73e2030f0660e320ff71319afcf672dad595d5301a7f7bc61
│                       │      │                   f68880477b6 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : With the libssh2 backend, an on-path attacker who holds no
│                       │      │                   keys can cut the
│                       │      │                   end off an SCP upload while curl `-T` still exits 0 and
│                       │      │                   `curl_easy_perform()`
│                       │      │                   returns CURLE_OK, even with host key verification on. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-390 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124334 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-124334.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-124334.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl/issues/23774 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124334 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124334 
│                       │      ├ PublishedDate   : 2026-12-20T20:38:31.307Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:21:01.867Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : curl@8.23.0-r0 
│                       │      ├ PkgName         : curl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/curl@8.23.0-r0?arch=x86_64&distro=3.25.0 
│                       │      │                  ╰ UID : 907f92fad0889328 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9b45c80b33ddae6b3409d167f39d8cee056ba3a77cb22c5c393ad
│                       │      │                   90e4eca0a11 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A malicious HTTPS origin can unexpectedly receive the
│                       │      │                   username and password a 
│                       │      │                   curl user has configured for their HTTPS proxy. This only
│                       │      │                   happens when curl
│                       │      │                   reaches that origin over HTTP/3 through an HTTP/2 proxy. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-200 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125701 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-125701.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-125701.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl/issues/23802 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-125701 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-125701 
│                       │      ├ PublishedDate   : 2026-12-20T20:40:25.39Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:21:14.71Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-111480 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111480 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0cb6406f9ce899597470f4995f702cb6b498b827dda333273c27c
│                       │      │                   13f7fdf4813 
│                       │      ├ Title           : curl: curl_easy_pause UAF from within callback - #653 
│                       │      ├ Description     : Doing pause or unpause of a transfer from within the write
│                       │      │                   callback could
│                       │      │                    result in a heap use-after-free and potentially a
│                       │      │                   double-free. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:N/UI:N/S:U/C:L/I:L
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.2 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111480 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111480.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111480.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4102061 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111480 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111480 
│                       │      ├ PublishedDate   : 2026-12-20T20:20:31.113Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T14:19:23.733Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-111484 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111484 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:635ee95fda2530b6079323fe2ec634e40b7d78ccf4600edb78a94
│                       │      │                   684d0681bf3 
│                       │      ├ Title           : curl: OpenSSL with SecTrust accepts bad OCSP staples 
│                       │      ├ Description     : When Apple SecTrust handles certificate chain verification
│                       │      │                   during OCSP
│                       │      │                   stapling, curl skips its internal check and defers staple
│                       │      │                   evaluation entirely
│                       │      │                   to SecTrust. A staple it cannot validate counts as 'no
│                       │      │                   information' and the
│                       │      │                   handshake succeeds. This makes curl wrongly accept a staple
│                       │      │                   with a forged
│                       │      │                   signature, a stale 'good' staple and an 'unknown' staple. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-295 
│                       │      ├ VendorSeverity   ─ redhat: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111484 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111484.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111484.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4118610 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111484 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-111484 
│                       │      ├ PublishedDate   : 2026-12-20T20:20:32.103Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T14:19:24.45Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-111878 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111878 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:88ddc4c886d7a44cb13c35a07203e2eea76edb4b8916cf767bc77
│                       │      │                   cf3544a0e4a 
│                       │      ├ Title           : curl: OpenSSL provider UAF on TLS shutdown 
│                       │      ├ Description     : A mistake in libcurl made it do a Use-After-Free in some
│                       │      │                   circumstances with
│                       │      │                   the libcurl multi interface when tearing down a connection
│                       │      │                   that used an
│                       │      │                   OpenSSL provider. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111878 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111878.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111878.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4116527 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111878 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111878 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:01.3Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:42.05Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-111952 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111952 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4f58b11e4adfd287f592acdba812174c5a3c7c04075a6b6cdf717
│                       │      │                   21b870ad7eb 
│                       │      ├ Title           : curl: OpenSSL provider use-after-free again 
│                       │      ├ Description     : When performing transfers using OpenSSL 3 providers, libcurl
│                       │      │                    can cache a CA
│                       │      │                   certificate store on the multi handle. Certificates loaded
│                       │      │                   under a provider
│                       │      │                   library context can remain in this shared store after the
│                       │      │                   context is freed,
│                       │      │                   leaving dangling references and causing a
│                       │      │                   heap-use-after-free upon a
│                       │      │                   subsequent connection shutdown. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111952 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111952.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111952.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4122239 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111952 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111952 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:08.813Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:43.103Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-111954 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111954 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:572cbf70261742d1b9166111b62071afb3bddf6caea78e3e111d9
│                       │      │                   4595f4ca16b 
│                       │      ├ Title           : curl: upload reader failed redirect UAF 
│                       │      ├ Description     : When resetting the request state between two requests, the
│                       │      │                   function does not
│                       │      │                   properly clear the pending rewind flag, which leaves an
│                       │      │                   outdated client reader
│                       │      │                   stack attached to the session handle.
│                       │      │                   
│                       │      │                   If a redirected request fails because of for example an
│                       │      │                   invalid URL, the
│                       │      │                   orphaned stack persists into subsequent transfers instead of
│                       │      │                    being
│                       │      │                   reinitialized or freed.
│                       │      │                   When a subsequent non-HTTP protocol transfer reuses the same
│                       │      │                    handle, it might
│                       │      │                   read already freed memory. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111954 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111954.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111954.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4123190 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111954 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111954 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:09.03Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:43.48Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-125700 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125700 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c2c57eb2760e0d960b53c6e6bf4366a5ac8e7eae6c33872d4aec5
│                       │      │                   01de4b525c9 
│                       │      ├ Title           : curl: borrowed header list duphandle UAF 
│                       │      ├ Description     : A flaw in libcurl makes use an already freed list of headers
│                       │      │                    when the transfer
│                       │      │                   first sent an email over SMTP or IMAP, the header list is
│                       │      │                   cleared and then the
│                       │      │                   curl handle is duplicated. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 6.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125700 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-125700.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-125700.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl/issues/24144 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-125700 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-125700 
│                       │      ├ PublishedDate   : 2026-12-20T20:40:15.417Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:21:14.507Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-111481 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111481 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:31cc7bbe6ed2eb9c8458fc59946c98324bd8100e72707a40da690
│                       │      │                   dcc7e3cd3f8 
│                       │      ├ Title           : curl: server-set cookie still aborts cookie jar load - #654 
│                       │      ├ Description     : When writing a long cookie name and value to a Netscape
│                       │      │                   cookie jar, when
│                       │      │                   accessing a long request path, a remote HTTP server can make
│                       │      │                    `curl` write a
│                       │      │                   record that exceeds its line-length parsing limit.
│                       │      │                   Consequently, any
│                       │      │                   subsequent `curl` invocation reading from that same cookie
│                       │      │                   jar using
│                       │      │                   `--cookie` silently aborts parsing prematurely upon
│                       │      │                   encountering the too long
│                       │      │                   line, ignoring all subsequent valid cookies in the file. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-1284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111481 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111481.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111481.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4112912 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111481 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111481 
│                       │      ├ PublishedDate   : 2026-12-20T20:20:31.743Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T14:19:23.913Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-111950 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111950 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c3f75df44bcbc2e6ef747c685206e7039109465232cd54fccebfd
│                       │      │                   3ef6df5b4c3 
│                       │      ├ Title           : curl: TLS session cache diff scheme reuse 
│                       │      ├ Description     : curl can reuse a TLS session created for a transfer using a
│                       │      │                   particular scheme
│                       │      │                   when opening a new connection to the same hostname and port
│                       │      │                   using a different
│                       │      │                   scheme. The TLS session-cache key contains the hostname,
│                       │      │                   port, transport, TLS
│                       │      │                   backend, and TLS configuration, but it does not contain the
│                       │      │                   URL scheme or
│                       │      │                   application protocol family. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-295 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111950 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111950.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111950.json 
│                       │      │                  ├ [3]: https://hackerone.com/reports/4122175 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-111950 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-111950 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:08.567Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:42.42Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-111951 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111951 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0e47ef7b58b49e0cc07e19464c9cd2941cd5d661b2247e1c05c1b
│                       │      │                   029809658de 
│                       │      ├ Title           : curl: curl -OJ truncate without filename 
│                       │      ├ Description     : When `curl -O -J` encounters a `Content-Disposition:` header
│                       │      │                    lacking a usable
│                       │      │                   `filename=`, it can prematurely open and truncate an
│                       │      │                   existing file whose name
│                       │      │                   matches the URL-derived output filename. If a later
│                       │      │                   `Content-Disposition:`
│                       │      │                   header specifies that same filename, curl terminates with
│                       │      │                   return code 23,
│                       │      │                   but the file has already been truncated, violating its
│                       │      │                   documented no-overwrite
│                       │      │                   behavior. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-73 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-111951 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-111951.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-111951.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl-www/pull/660 
│                       │      │                  ├ [4]: https://hackerone.com/reports/4124849 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-111951 
│                       │      │                  ├ [6]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-111951 
│                       │      ├ PublishedDate   : 2026-12-20T20:21:08.667Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:19:42.583Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-124333 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124333 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:fdfae11810938882a2265768186b70d96bdcf14e7047b631b146d
│                       │      │                   ca196074c50 
│                       │      ├ Title           : curl: pinning bypass with TLS early data 
│                       │      ├ Description     : A flaw was found in curl. When TLS early data—a feature
│                       │      │                   allowing data transmission before completing the secure
│                       │      │                   connection handshake—is enabled alongside public key
│                       │      │                   pinning, curl fails to properly enforce public key
│                       │      │                   validation. An on-path attacker holding a certificate issued
│                       │      │                    by a trusted Certificate Authority (CA) can exploit this
│                       │      │                   vulnerability to bypass the public key pin check. This flaw
│                       │      │                   may allow an attacker to intercept or tamper with encrypted
│                       │      │                   network traffic. 
│                       │      ├ Severity        : LOW 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ╰ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124333 
│                       │                         ├ [1]: https://curl.se/docs/CVE-2026-124333.html 
│                       │                         ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124333 
│                       │                         ├ [3]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │                         ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-124333 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-124334 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124334 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:12bab613b3916baeeef3ca77420e49ee732553d0a178e8c4318e5
│                       │      │                   66dad54a650 
│                       │      ├ Title           : curl: SCP upload failure ignored 
│                       │      ├ Description     : With the libssh2 backend, an on-path attacker who holds no
│                       │      │                   keys can cut the
│                       │      │                   end off an SCP upload while curl `-T` still exits 0 and
│                       │      │                   `curl_easy_perform()`
│                       │      │                   returns CURLE_OK, even with host key verification on. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-390 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124334 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-124334.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-124334.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl/issues/23774 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124334 
│                       │      │                  ├ [5]: https://ubuntu.com/security/notices/USN-9886-1 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124334 
│                       │      ├ PublishedDate   : 2026-12-20T20:38:31.307Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:21:01.867Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-125701 
│                       │      ├ PkgID           : libcurl@8.23.0-r0 
│                       │      ├ PkgName         : libcurl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcurl@8.23.0-r0?arch=x86_64&distro=3
│                       │      │                  │       .25.0 
│                       │      │                  ╰ UID : f47dd287e80a9d1f 
│                       │      ├ InstalledVersion: 8.23.0-r0 
│                       │      ├ FixedVersion    : 8.24.0-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-125701 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:678325dcc08084328e55e0140053227e984188ab7394f0f7a3f7f
│                       │      │                   ea216c163e6 
│                       │      ├ Title           : curl: HTTP/2 proxy CONNECT leaks auth to HTTP/3 origin 
│                       │      ├ Description     : A malicious HTTPS origin can unexpectedly receive the
│                       │      │                   username and password a 
│                       │      │                   curl user has configured for their HTTPS proxy. This only
│                       │      │                   happens when curl
│                       │      │                   reaches that origin over HTTP/3 through an HTTP/2 proxy. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-200 
│                       │      ├ VendorSeverity   ─ redhat: 1 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-125701 
│                       │      │                  ├ [1]: https://curl.se/docs/CVE-2026-125701.html 
│                       │      │                  ├ [2]: https://curl.se/docs/CVE-2026-125701.json 
│                       │      │                  ├ [3]: https://github.com/curl/curl/issues/23802 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-125701 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-125701 
│                       │      ├ PublishedDate   : 2026-12-20T20:40:25.39Z 
│                       │      ╰ LastModifiedDate: 2026-12-22T16:21:14.71Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6e312aadd48f75359695c650fb32e33e7943bb51cfd15ff64ec99
│                       │      │                   c556d50f506 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e7548e4027495ef1ceaf14373677abaeabaa9531415804c77388d
│                       │      │                   5af7b7c94e1 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.0 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                       │      │                  │         42c9705b6978d0ac86e8 
│                       │      │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                       │      │                            917386fcdb45542bd036 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:736e0b0f00f148bce54d74f99c6d1d4acb340becd71943da0edb1
│                       │      │                   483747b20ba 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ╰ [35] ╭ VulnerabilityID : CVE-2025-60876 
│                              ├ PkgID           : ssl_client@1.38.0-r9 
│                              ├ PkgName         : ssl_client 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                              │                  │       o=3.25.0 
│                              │                  ╰ UID : ec82c431ba667847 
│                              ├ InstalledVersion: 1.38.0-r9 
│                              ├ FixedVersion    : 1.38.0-r11 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e
│                              │                  │         42c9705b6978d0ac86e8 
│                              │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d
│                              │                            917386fcdb45542bd036 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:34b48e915920b89cf281920085e7ef60194e23a5103489e09ff6a
│                              │                   ba69ad584fd 
│                              ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                              │                   injection 
│                              ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                              │                    other C0 control bytes in the HTTP request-target
│                              │                   (path/query), allowing the request line to be split and
│                              │                   attacker-controlled headers to be injected. To preserve the
│                              │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                              │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                              │                    be rejected (clients should use %20). 
│                              ├ Severity        : LOW 
│                              ├ CweIDs           ─ [0]: CWE-284 
│                              ├ VendorSeverity   ╭ redhat: 1 
│                              │                  ╰ ubuntu: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 5.4 
│                              ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                              │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                              │                  │      53495.html 
│                              │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                              │                  │      ec026adc311092 
│                              │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                              │                  │      ber/091817.html 
│                              │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                              │                  │      ber/091818.html 
│                              │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                              │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                              │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                              │                  │      s/20250828/e7f90492/attachment.htm 
│                              │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                              │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                              ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                              ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
╰ [1] ╭ Target         : Java 
      ├ Class          : lang-pkgs 
      ├ Type           : jar 
      ├ Packages        
      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-142242 
                              ├ VendorIDs        ─ [0]: GHSA-j78m-9g88-c867 
                              ├ PkgName         : io.jsonwebtoken:jjwt-impl 
                              ├ PkgPath         : openaf/openaf.jar 
                              ├ PkgIdentifier    ╭ PURL: pkg:maven/io.jsonwebtoken/jjwt-impl@0.13.0 
                              │                  ╰ UID : fb75cc968ac3dc0d 
                              ├ InstalledVersion: 0.13.0 
                              ├ Status          : affected 
                              ├ Layer            ╭ Digest: sha256:f647970bc52ee568e64faecd413a00c2bc94d70bf65e4
                              │                  │         2c9705b6978d0ac86e8 
                              │                  ╰ DiffID: sha256:82b643df0441036d42fa0e0286d951695a4a3119771d9
                              │                            17386fcdb45542bd036 
                              ├ SeveritySource  : ghsa 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-142242 
                              ├ DataSource       ╭ ID  : ghsa 
                              │                  ├ Name: GitHub Security Advisory Maven 
                              │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
                              │                          osystem%3Amaven 
                              ├ Fingerprint     : sha256:8d827995a5a2a2d29f9e3ce2e8503e89f652887debdb3450ad9222
                              │                   d0795224c8 
                              ├ Title           : JWT vulnerable to memory exhaustion through unbounded JWE
                              │                   decompression 
                              ├ Description     : JJWT through 0.13.0 contains an unbounded decompression
                              │                   vulnerability in DefaultJwtParser that allows unauthenticated
                              │                    remote attackers to exhaust memory by submitting highly
                              │                   compressible JWEs. Attackers who know the recipient's public
                              │                   key can craft small DEF or GZIP compressed JWEs using
                              │                   RSA-OAEP, RSA1_5 or ECDH-ES that inflate to hundreds of
                              │                   megabytes, causing OutOfMemoryError and denial of service. 
                              ├ Severity        : HIGH 
                              ├ CweIDs           ─ [0]: CWE-409 
                              ├ VendorSeverity   ─ ghsa: 3 
                              ├ CVSS             ─ ghsa ╭ V3Vector : CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H 
                              │                         ├ V40Vector: CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:
                              │                         │            N/VA:H/SC:N/SI:N/SA:N 
                              │                         ├ V3Score  : 5.9 
                              │                         ╰ V40Score : 8.2 
                              ├ References       ╭ [0]: https://github.com/jwtk/jjwt 
                              │                  ├ [1]: https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/
                              │                  │      java/io/jsonwebtoken/impl/DefaultJwtParser.java#L567-L5
                              │                  │      91 
                              │                  ├ [2]: https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/
                              │                  │      java/io/jsonwebtoken/impl/compression/AbstractCompressi
                              │                  │      onAlgorithm.java#L153-L168 
                              │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-142242 
                              │                  ╰ [4]: https://www.vulncheck.com/advisories/jjwt-through-0.13.
                              │                         0-memory-exhaustion-via-unbounded-jwe-payload-decompres
                              │                         sion 
                              ├ PublishedDate   : 2026-12-02T17:17:48.28Z 
                              ╰ LastModifiedDate: 2026-12-04T16:29:40.94Z 
```
