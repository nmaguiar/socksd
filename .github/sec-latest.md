```yaml
╭ [0] ╭ Target         : nmaguiar/socksd:latest (alpine 3.24.4) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3b255dabaeb78dd03f038b319917a469c52a34f7edf75e83e9963
│                       │      │                   16402c457d4 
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
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0ba67a363fc616f263d564535b414dbfda330c138d0860a561a5e
│                       │      │                   3c18a70d856 
│                       │      ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │      │                   HTTP daemon document root 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-552 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │      │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │      │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/06
│                       │      │                  │      463674236653aa3ba0795479b04675c29e668c/main/busybox/ht
│                       │      │                  │      tpd.initd 
│                       │      │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/
│                       │      │                  │      670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │      │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/
│                       │      │                  │      busybox-extras-openrc 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-18T23:22:45.91Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-38754 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r33 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38754 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ff15d064384775817e86223c2179ad24818fadf91ba264d2e8837
│                       │      │                   660efb8dade 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   ifsbreakup() function 
│                       │      ├ Description     : A heap overflow in the ifsbreakup() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38754 
│                       │      │                  ├ [1]: https://busybox.net 
│                       │      │                  ├ [2]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092353.html 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092360.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38754 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38754 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.233Z 
│                       │      ╰ LastModifiedDate: 2026-07-22T15:16:54.52Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r34 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a3800411b04282d11a92ae728047480a2e9df1a20d0e84829b030
│                       │      │                   cb6ed4f0839 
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
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:56b8e5e28afb8cea3c3477a68858f23ed9aa507ffea5c6dff069b
│                       │      │                   d45cc243d4b 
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
│                       ├ [5]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:84cdc38fd85edc4a73d3dfd517eaf7b0a28194a1b754d076bbc4c
│                       │      │                   294baf93df8 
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
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2a40c4c9bfc759a7b994b82315b9dafdb66c999a1da0dbd432925
│                       │      │                   38fa7e7f153 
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
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3c96f2c6e06b7dfb26a71deeae1b8273dbcc4ddcba976f04fd2ef
│                       │      │                   35ec022fb70 
│                       │      ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │      │                   HTTP daemon document root 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-552 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │      │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │      │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/06
│                       │      │                  │      463674236653aa3ba0795479b04675c29e668c/main/busybox/ht
│                       │      │                  │      tpd.initd 
│                       │      │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/
│                       │      │                  │      670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │      │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/
│                       │      │                  │      busybox-extras-openrc 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-18T23:22:45.91Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-38754 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r33 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38754 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:61a4200c1321053f50d6969162f83c995bf47fe27cad1bdbd11e0
│                       │      │                   0eaf64e6113 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   ifsbreakup() function 
│                       │      ├ Description     : A heap overflow in the ifsbreakup() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38754 
│                       │      │                  ├ [1]: https://busybox.net 
│                       │      │                  ├ [2]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092353.html 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092360.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38754 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38754 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.233Z 
│                       │      ╰ LastModifiedDate: 2026-07-22T15:16:54.52Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r34 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f99d48c501050cce5a45a8c099963013658d610e570847f0b5d06
│                       │      │                   2f753b47074 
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
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6d2a176a40766cfa7d6ca94e9b5b71d63ab4aa01af0b305bb4917
│                       │      │                   6d6f03b0de0 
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
│                       ├ [11] ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2f49201a0209c491f47e4eb0875c2a985e3346263d082993886f4
│                       │      │                   5d0cf1844a1 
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
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5a1b5dea17655eab412682382ca9c62d12667d79ec71933dc7e7e
│                       │      │                   18adc7de667 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │      │                  │       bdbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │      │                  │       73109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │      │                  │       e8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-107494.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1a254841c2d042542183f4e3fe27c257ba40517fa12dc42400263
│                       │      │                   c0dee5f42b0 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │      │                  │       f158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/ead311df103
│                       │      │                  │       7e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │      │                  │       046741479482c51cec815839e1b05 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-124709.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1b11f6b106d300517d704c7647548930c056a7f91410fab9aeaf3
│                       │      │                   630960250f4 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │      │                   certificate in CMS encryption 
│                       │      ├ Description     : Issue summary: Encrypting a CMS message to an EC certificate
│                       │      │                    whose group order
│                       │      │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │      │                   indefinitely.
│                       │      │                   
│                       │      │                   Impact summary: An attacker able to supply the recipient
│                       │      │                   certificate to an
│                       │      │                   application performing CMS encryption can cause that
│                       │      │                   application to loop
│                       │      │                   indefinitely, consuming CPU and resulting in Denial of
│                       │      │                   Service.
│                       │      │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │      │                   ('Infinite Loop')
│                       │      │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │      │                   message to one or
│                       │      │                   more recipient certificates and, for an EC recipient,
│                       │      │                   generate an ephemeral
│                       │      │                   key in the recipient's group. If the certificate declares a
│                       │      │                   group order of 1,
│                       │      │                   random scalar generation can only produce zero. The key
│                       │      │                   generation routine
│                       │      │                   then retries without limit while waiting for a nonzero
│                       │      │                   private scalar, so the
│                       │      │                   call never returns.
│                       │      │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │      │                   path. An application
│                       │      │                   is exposed only if it calls CMS_encrypt() or
│                       │      │                   CMS_encrypt_ex() with a recipient
│                       │      │                   certificate whose EC parameters are attacker-controlled.
│                       │      │                   Certificates with
│                       │      │                   normal EC group orders do not trigger the loop.
│                       │      │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │      │                   default builds.
│                       │      │                   These versions are affected only when configured with the
│                       │      │                   enable-ec_explicit_curves option.
│                       │      │                   The result is a hang that consumes a CPU core until the
│                       │      │                   process is
│                       │      │                   interrupted, a Denial of Service. The severity is Low
│                       │      │                   because the attacker
│                       │      │                   must supply the recipient certificate and the application
│                       │      │                   must choose to
│                       │      │                   encrypt to it; ordinary CMS encryption to trusted recipients
│                       │      │                    is unaffected.
│                       │      │                   The fix makes EC key generation fail when the group has no
│                       │      │                   valid nonzero
│                       │      │                   private scalar, instead of retrying indefinitely.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │      │                   The FIPS provider
│                       │      │                   does not support arbitrary explicit EC domain parameters, so
│                       │      │                    an order-1 group
│                       │      │                   is rejected during key import before the vulnerable key
│                       │      │                   generation path is
│                       │      │                   reached. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-835 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │      │                  │       cdff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │      │                  │       bf5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │      │                  │       1f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-107496.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4b2aaec889a0b42744dc84549cd63f20333551159696f2dab6545
│                       │      │                   a8453a0fcb8 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-407 
│                       │      │                  ╰ [1]: CWE-400 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │      │                  │       a17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │      │                  │       1a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │      │                  │       3e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-121482.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bf2aaaf8c9ab9f43259224310424345c6346e7be78f3f2bc936fb
│                       │      │                   a2761c28e38 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │      │                  │       b8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │      │                  │       27330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │      │                  │       3be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-84786.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:175957d59d1419b5ea7b809b1af8ff3cd149ea82f968f5be380fc
│                       │      │                   43da20e7f2e 
│                       │      ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │      │                   CRYPTO frame processing 
│                       │      ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can release
│                       │      │                    packet storage
│                       │      │                   while the TLS record layer retains a direct pointer into
│                       │      │                   that storage causing
│                       │      │                   use after free.
│                       │      │                   
│                       │      │                   Impact summary: A malicious QUIC server can cause a
│                       │      │                   heap-use-after-free read
│                       │      │                   in the OpenSSL QUIC client. The server can also identify one
│                       │      │                    allocator-adjacent
│                       │      │                   byte through the client's protected Handshake response.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: During CRYPTO stream processing, a pointer into
│                       │      │                    the first frame's
│                       │      │                   memory on the stream is lent to the TLS handshake
│                       │      │                   processing. The memory
│                       │      │                   must remain stable until it is processed and released.
│                       │      │                   However the processing
│                       │      │                   of retransmitted CRYPTO frames could release the memory if
│                       │      │                   the retransmitted
│                       │      │                   frame fully overlapped the existing frame. This then causes
│                       │      │                   use-after-free read
│                       │      │                   when the TLS handshake processing continues.
│                       │      │                   The use-after-free read can lead to a Denial-of-Service of
│                       │      │                   the client
│                       │      │                   application or a minor leak of information about the heap
│                       │      │                   memory contents
│                       │      │                   that might be overwritten with other data, subsequently
│                       │      │                   allocated by
│                       │      │                   the application, to the peer.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside of
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │      │                  │       c2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │      │                  │       989b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/f6244675833
│                       │      │                  │       e097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-95691.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b60ca088c9b50c6c1dfb729f2c6f44491599cdbaf259b8516d65b
│                       │      │                   d9c25dccfa3 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │      │                   in AES-GCM-SIV 
│                       │      ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │      │                   expected nonce
│                       │      │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │      │                   out-of-bounds read.
│                       │      │                   Supplying a longer IV is silently truncated instead of
│                       │      │                   rejected.
│                       │      │                   
│                       │      │                   Impact summary: An application passing a caller-supplied IV
│                       │      │                   of the wrong
│                       │      │                   length may crash or read beyond its buffer. Because trailing
│                       │      │                    IV bytes are
│                       │      │                   ignored, an attacker who knows one message and tag may forge
│                       │      │                    messages under a
│                       │      │                   different IV.
│                       │      │                   CWE: CWE-125: Out-of-bounds Read
│                       │      │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │      │                   nonce into its
│                       │      │                   internal state using a copy whose length is taken from the
│                       │      │                   expected nonce size
│                       │      │                   rather than from the length the caller actually provided.
│                       │      │                   When the caller
│                       │      │                   passes a shorter IV, the copy reads past the end of the
│                       │      │                   caller's buffer;
│                       │      │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │      │                   through
│                       │      │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │      │                   caller passes a
│                       │      │                   longer IV, the implementation silently discards the trailing
│                       │      │                    bytes instead of
│                       │      │                   rejecting the length.
│                       │      │                   The truncation breaks the binding between the IV and the
│                       │      │                   computed
│                       │      │                   authentication tag. An attacker who has observed a message
│                       │      │                   and its tag under
│                       │      │                   one IV can produce a message and tag that verify under a
│                       │      │                   different IV whose
│                       │      │                   first bytes match, since the surplus bytes never influence
│                       │      │                   the computation.
│                       │      │                   The message itself is unchanged, so this is a failure of IV
│                       │      │                   commitment rather
│                       │      │                   than a classic existential forgery.
│                       │      │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │      │                   equivalent provider
│                       │      │                   cipher initialization) with an IV length other than the
│                       │      │                   standard 12 bytes for
│                       │      │                   AES-GCM-SIV are affected. The severity is limited because
│                       │      │                   the out-of-bounds
│                       │      │                   read is small and attacker-controlled only in length, and
│                       │      │                   the forgery requires
│                       │      │                   an unusual IV length choice by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected by this issue, as
│                       │      │                   AES-GCM-SIV is not an
│                       │      │                   approved algorithm. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │      │                  │       ef8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/510872388f5
│                       │      │                  │       d145cf870868b3d288a23822cb776 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │      │                  │       f3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-95692.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0cad02c1b471de022b40bb7ff502d2bd12efd33383b6be4f5e226
│                       │      │                   dd077829f35 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │      │                  │       558e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │      │                  │       60755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │      │                  │       d40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-107493.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6d9fb13ddfbc61ff8cc215298fa9f9e545ed9cf9d12fc1dd57218
│                       │      │                   32030189cae 
│                       │      ├ Title           : openssl: openssl: Message forgery via improper processing of
│                       │      │                    additional authenticated data in AES-SIV 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-345 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed02
│                       │      │                  │      e337ac260d45a583353edab40070 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625b
│                       │      │                  │      83643e4896115683cc12f39a8df6 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade1
│                       │      │                  │      2430eb6ada25224ba04261310c41 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-07T19:17:30Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a1e3767c672768d671cb07c663746a0b438fd0152c547fd8cc6ae
│                       │      │                   7a9239655f3 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │      │                  │       4665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │      │                  │       881365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │      │                  │       6e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-84785.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [54]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:51880402bebd7f63ee33ee0908d2e2ac9a518e37139520da4952a
│                       │      │                   081af398ac4 
│                       │      ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │      │                   memory in QUIC peer detection 
│                       │      ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │      │                   detection, may allow
│                       │      │                   uninitialized stack data to leak into the received address
│                       │      │                   which is then used
│                       │      │                   as the destination for outgoing packets.
│                       │      │                   
│                       │      │                   Impact summary: Applications using QUIC's automated peer
│                       │      │                   detection mechanism
│                       │      │                   may receive an invalid address, leading to connection loss
│                       │      │                   and disclosure of
│                       │      │                   uninitialized stack data to an attacker observing the
│                       │      │                   outgoing network traffic.
│                       │      │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │      │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │      │                   which, when using an
│                       │      │                   already connected socket, it will auto-detect the peer
│                       │      │                   address during the SSL
│                       │      │                   handshake.  This feature uses the getpeername() function,
│                       │      │                   passing a buffer of
│                       │      │                   sufficient length to hold any supported address family, but
│                       │      │                   passes a buffer
│                       │      │                   length that is only sized such that larger addresses, such
│                       │      │                   as IPv6, cannot be
│                       │      │                   retrieved. The getpeername() function however, still returns
│                       │      │                    the full address
│                       │      │                   length, which is accepted as the valid input buffer length,
│                       │      │                   leading to the
│                       │      │                   address buffer containing uninitialized stack data instead
│                       │      │                   of the actual peer
│                       │      │                   address. The invalid peer address is then used as
│                       │      │                   destination for the outgoing
│                       │      │                   packets which leads to a connectivity breakage and a leakage
│                       │      │                    of the
│                       │      │                   uninitialized stack data to passive network observers.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │      │                   affected by this CVE as
│                       │      │                   the affected protocol is not implemented in the FIPS
│                       │      │                   module. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-457 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │      │                  │       ad62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │      │                  │       401e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │      │                  │       50b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-88822.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [54]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3c71725c35d41032e6efc79e9e2f705b43b70ce5581402109a1c9
│                       │      │                   1ee25b2c381 
│                       │      ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │      │                   zero-length AAD update 
│                       │      ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │      │                   zero-length Additional
│                       │      │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │      │                   supplied so far,
│                       │      │                   instead of leaving the AAD unchanged. An application that
│                       │      │                   supplies its AAD in
│                       │      │                   several fragments, one of which is empty, therefore produces
│                       │      │                    or verifies
│                       │      │                   messages whose authentication tag does not cover the AAD
│                       │      │                   supplied before
│                       │      │                   the empty fragment.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    alongside a
│                       │      │                   message is silently left unauthenticated. An attacker can
│                       │      │                   forge the AAD of such
│                       │      │                   a message.
│                       │      │                   CWE: CWE-325: Missing Cryptographic Step
│                       │      │                   Description: An application passing AAD in multiple chunks
│                       │      │                   of which some have
│                       │      │                   zero length will have the previous AAD chunks effectively
│                       │      │                   unauthenticated. Also,
│                       │      │                   on context re-initialisation, the AAD was not reset, which
│                       │      │                   meant that any AAD
│                       │      │                   accumulated from the previous context usage were also
│                       │      │                   included in the AAD of the
│                       │      │                   new message.
│                       │      │                   The fix makes a zero-length AAD update a no-op and clears
│                       │      │                   any accumulated AAD
│                       │      │                   whenever the context is re-initialised with a key or a
│                       │      │                   nonce.
│                       │      │                   A re-initialisation that only changes parameters keeps the
│                       │      │                   AAD.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │      │                   FIPS approved
│                       │      │                   algorithm and is implemented only in the default provider,
│                       │      │                   outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-325 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │      │                  │       8d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │      │                  │       b5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │      │                  │       16dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-88823.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:073fca8619f8f1543a9e9fc45fa6b4135362dda3a0015f7378182
│                       │      │                   4275ea1205b 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │      │                  │       bdbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │      │                  │       73109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │      │                  │       e8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-107494.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a2da119792fecf3444060706b811d0209cc1e4a9cf83aa81a91ed
│                       │      │                   b0a4514283a 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │      │                  │       f158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/ead311df103
│                       │      │                  │       7e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │      │                  │       046741479482c51cec815839e1b05 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-124709.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7b5af32065a5129915440d2200be22e1f775d6bf1c02a6982c5f6
│                       │      │                   8ed05f8e5b5 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │      │                   certificate in CMS encryption 
│                       │      ├ Description     : Issue summary: Encrypting a CMS message to an EC certificate
│                       │      │                    whose group order
│                       │      │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │      │                   indefinitely.
│                       │      │                   
│                       │      │                   Impact summary: An attacker able to supply the recipient
│                       │      │                   certificate to an
│                       │      │                   application performing CMS encryption can cause that
│                       │      │                   application to loop
│                       │      │                   indefinitely, consuming CPU and resulting in Denial of
│                       │      │                   Service.
│                       │      │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │      │                   ('Infinite Loop')
│                       │      │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │      │                   message to one or
│                       │      │                   more recipient certificates and, for an EC recipient,
│                       │      │                   generate an ephemeral
│                       │      │                   key in the recipient's group. If the certificate declares a
│                       │      │                   group order of 1,
│                       │      │                   random scalar generation can only produce zero. The key
│                       │      │                   generation routine
│                       │      │                   then retries without limit while waiting for a nonzero
│                       │      │                   private scalar, so the
│                       │      │                   call never returns.
│                       │      │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │      │                   path. An application
│                       │      │                   is exposed only if it calls CMS_encrypt() or
│                       │      │                   CMS_encrypt_ex() with a recipient
│                       │      │                   certificate whose EC parameters are attacker-controlled.
│                       │      │                   Certificates with
│                       │      │                   normal EC group orders do not trigger the loop.
│                       │      │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │      │                   default builds.
│                       │      │                   These versions are affected only when configured with the
│                       │      │                   enable-ec_explicit_curves option.
│                       │      │                   The result is a hang that consumes a CPU core until the
│                       │      │                   process is
│                       │      │                   interrupted, a Denial of Service. The severity is Low
│                       │      │                   because the attacker
│                       │      │                   must supply the recipient certificate and the application
│                       │      │                   must choose to
│                       │      │                   encrypt to it; ordinary CMS encryption to trusted recipients
│                       │      │                    is unaffected.
│                       │      │                   The fix makes EC key generation fail when the group has no
│                       │      │                   valid nonzero
│                       │      │                   private scalar, instead of retrying indefinitely.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │      │                   The FIPS provider
│                       │      │                   does not support arbitrary explicit EC domain parameters, so
│                       │      │                    an order-1 group
│                       │      │                   is rejected during key import before the vulnerable key
│                       │      │                   generation path is
│                       │      │                   reached. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-835 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │      │                  │       cdff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │      │                  │       bf5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │      │                  │       1f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-107496.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6a8cf0da47905c1bbd0189e4e7880313e9c01686af749a34a8d83
│                       │      │                   f80e9f0dd35 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-407 
│                       │      │                  ╰ [1]: CWE-400 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │      │                  │       a17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │      │                  │       1a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │      │                  │       3e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-121482.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0ca9d863e7444da5abc399d18d2b346742c2cdc9623f9fd1455cb
│                       │      │                   c5491d1cfff 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │      │                  │       b8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │      │                  │       27330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │      │                  │       3be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-84786.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:904b5f893ee93a01a3bbc98da9c52e4650d517cf014f8daf71abb
│                       │      │                   ab89e7babab 
│                       │      ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │      │                   CRYPTO frame processing 
│                       │      ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can release
│                       │      │                    packet storage
│                       │      │                   while the TLS record layer retains a direct pointer into
│                       │      │                   that storage causing
│                       │      │                   use after free.
│                       │      │                   
│                       │      │                   Impact summary: A malicious QUIC server can cause a
│                       │      │                   heap-use-after-free read
│                       │      │                   in the OpenSSL QUIC client. The server can also identify one
│                       │      │                    allocator-adjacent
│                       │      │                   byte through the client's protected Handshake response.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: During CRYPTO stream processing, a pointer into
│                       │      │                    the first frame's
│                       │      │                   memory on the stream is lent to the TLS handshake
│                       │      │                   processing. The memory
│                       │      │                   must remain stable until it is processed and released.
│                       │      │                   However the processing
│                       │      │                   of retransmitted CRYPTO frames could release the memory if
│                       │      │                   the retransmitted
│                       │      │                   frame fully overlapped the existing frame. This then causes
│                       │      │                   use-after-free read
│                       │      │                   when the TLS handshake processing continues.
│                       │      │                   The use-after-free read can lead to a Denial-of-Service of
│                       │      │                   the client
│                       │      │                   application or a minor leak of information about the heap
│                       │      │                   memory contents
│                       │      │                   that might be overwritten with other data, subsequently
│                       │      │                   allocated by
│                       │      │                   the application, to the peer.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside of
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │      │                  │       c2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │      │                  │       989b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/f6244675833
│                       │      │                  │       e097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-95691.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e7ba63607757f8d5d9e2f0c82ba721fb72804f812b5f601cd45a6
│                       │      │                   01251d0de11 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │      │                   in AES-GCM-SIV 
│                       │      ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │      │                   expected nonce
│                       │      │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │      │                   out-of-bounds read.
│                       │      │                   Supplying a longer IV is silently truncated instead of
│                       │      │                   rejected.
│                       │      │                   
│                       │      │                   Impact summary: An application passing a caller-supplied IV
│                       │      │                   of the wrong
│                       │      │                   length may crash or read beyond its buffer. Because trailing
│                       │      │                    IV bytes are
│                       │      │                   ignored, an attacker who knows one message and tag may forge
│                       │      │                    messages under a
│                       │      │                   different IV.
│                       │      │                   CWE: CWE-125: Out-of-bounds Read
│                       │      │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │      │                   nonce into its
│                       │      │                   internal state using a copy whose length is taken from the
│                       │      │                   expected nonce size
│                       │      │                   rather than from the length the caller actually provided.
│                       │      │                   When the caller
│                       │      │                   passes a shorter IV, the copy reads past the end of the
│                       │      │                   caller's buffer;
│                       │      │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │      │                   through
│                       │      │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │      │                   caller passes a
│                       │      │                   longer IV, the implementation silently discards the trailing
│                       │      │                    bytes instead of
│                       │      │                   rejecting the length.
│                       │      │                   The truncation breaks the binding between the IV and the
│                       │      │                   computed
│                       │      │                   authentication tag. An attacker who has observed a message
│                       │      │                   and its tag under
│                       │      │                   one IV can produce a message and tag that verify under a
│                       │      │                   different IV whose
│                       │      │                   first bytes match, since the surplus bytes never influence
│                       │      │                   the computation.
│                       │      │                   The message itself is unchanged, so this is a failure of IV
│                       │      │                   commitment rather
│                       │      │                   than a classic existential forgery.
│                       │      │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │      │                   equivalent provider
│                       │      │                   cipher initialization) with an IV length other than the
│                       │      │                   standard 12 bytes for
│                       │      │                   AES-GCM-SIV are affected. The severity is limited because
│                       │      │                   the out-of-bounds
│                       │      │                   read is small and attacker-controlled only in length, and
│                       │      │                   the forgery requires
│                       │      │                   an unusual IV length choice by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected by this issue, as
│                       │      │                   AES-GCM-SIV is not an
│                       │      │                   approved algorithm. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │      │                  │       ef8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/510872388f5
│                       │      │                  │       d145cf870868b3d288a23822cb776 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │      │                  │       f3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-95692.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:661ffd15df2699fe2ff2b94f5914b286f334eb66e878ee1d20cf4
│                       │      │                   7c2c768fd1b 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │      │                  │       558e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │      │                  │       60755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │      │                  │       d40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-107493.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5c45bceab9e0d31a356c7b80eff96880a1818c8669745f1662b85
│                       │      │                   fb02d441ee1 
│                       │      ├ Title           : openssl: openssl: Message forgery via improper processing of
│                       │      │                    additional authenticated data in AES-SIV 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-345 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed02
│                       │      │                  │      e337ac260d45a583353edab40070 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625b
│                       │      │                  │      83643e4896115683cc12f39a8df6 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade1
│                       │      │                  │      2430eb6ada25224ba04261310c41 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-07T19:17:30Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e37ff86ade0b30488ef84a65768e26d8e7092d1c1715ecd35e246
│                       │      │                   d032c6915b7 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │      │                  │       4665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │      │                  │       881365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │      │                  │       6e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-84785.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [54]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5e2f1ceb9314206212b6d6d534caf40c03f3a418c0e6553157aca
│                       │      │                   d6988db5957 
│                       │      ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │      │                   memory in QUIC peer detection 
│                       │      ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │      │                   detection, may allow
│                       │      │                   uninitialized stack data to leak into the received address
│                       │      │                   which is then used
│                       │      │                   as the destination for outgoing packets.
│                       │      │                   
│                       │      │                   Impact summary: Applications using QUIC's automated peer
│                       │      │                   detection mechanism
│                       │      │                   may receive an invalid address, leading to connection loss
│                       │      │                   and disclosure of
│                       │      │                   uninitialized stack data to an attacker observing the
│                       │      │                   outgoing network traffic.
│                       │      │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │      │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │      │                   which, when using an
│                       │      │                   already connected socket, it will auto-detect the peer
│                       │      │                   address during the SSL
│                       │      │                   handshake.  This feature uses the getpeername() function,
│                       │      │                   passing a buffer of
│                       │      │                   sufficient length to hold any supported address family, but
│                       │      │                   passes a buffer
│                       │      │                   length that is only sized such that larger addresses, such
│                       │      │                   as IPv6, cannot be
│                       │      │                   retrieved. The getpeername() function however, still returns
│                       │      │                    the full address
│                       │      │                   length, which is accepted as the valid input buffer length,
│                       │      │                   leading to the
│                       │      │                   address buffer containing uninitialized stack data instead
│                       │      │                   of the actual peer
│                       │      │                   address. The invalid peer address is then used as
│                       │      │                   destination for the outgoing
│                       │      │                   packets which leads to a connectivity breakage and a leakage
│                       │      │                    of the
│                       │      │                   uninitialized stack data to passive network observers.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │      │                   affected by this CVE as
│                       │      │                   the affected protocol is not implemented in the FIPS
│                       │      │                   module. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-457 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │      │                  │       ad62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │      │                  │       401e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │      │                  │       50b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-88822.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [54]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [35] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6f80b4548640b269077c1225ef34f93f979b2238161c2e5764ef7
│                       │      │                   844887f6d48 
│                       │      ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │      │                   zero-length AAD update 
│                       │      ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │      │                   zero-length Additional
│                       │      │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │      │                   supplied so far,
│                       │      │                   instead of leaving the AAD unchanged. An application that
│                       │      │                   supplies its AAD in
│                       │      │                   several fragments, one of which is empty, therefore produces
│                       │      │                    or verifies
│                       │      │                   messages whose authentication tag does not cover the AAD
│                       │      │                   supplied before
│                       │      │                   the empty fragment.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    alongside a
│                       │      │                   message is silently left unauthenticated. An attacker can
│                       │      │                   forge the AAD of such
│                       │      │                   a message.
│                       │      │                   CWE: CWE-325: Missing Cryptographic Step
│                       │      │                   Description: An application passing AAD in multiple chunks
│                       │      │                   of which some have
│                       │      │                   zero length will have the previous AAD chunks effectively
│                       │      │                   unauthenticated. Also,
│                       │      │                   on context re-initialisation, the AAD was not reset, which
│                       │      │                   meant that any AAD
│                       │      │                   accumulated from the previous context usage were also
│                       │      │                   included in the AAD of the
│                       │      │                   new message.
│                       │      │                   The fix makes a zero-length AAD update a no-op and clears
│                       │      │                   any accumulated AAD
│                       │      │                   whenever the context is re-initialised with a key or a
│                       │      │                   nonce.
│                       │      │                   A re-initialisation that only changes parameters keeps the
│                       │      │                   AAD.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │      │                   FIPS approved
│                       │      │                   algorithm and is implemented only in the default provider,
│                       │      │                   outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-325 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │      │                  │       8d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │      │                  │       b5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │      │                  │       16dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-88823.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9c7d1f45924d957604056b4e668073c600ed633edf4768ff77f12
│                       │      │                   4edaef08165 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded QUIC frame
│                       │      │                    queueing 
│                       │      ├ Description     : Issue summary: The QUIC stack queues a RETIRE_CONNECTION_ID
│                       │      │                   frame also for
│                       │      │                   retransmitted NEW_CONNECTION_ID frames. This allows a remote
│                       │      │                    malicious
│                       │      │                   QUIC stack to queue an unlimited number of
│                       │      │                   RETIRE_CONNECTION_ID frames.
│                       │      │                   
│                       │      │                   Impact summary: A malicious remote QUIC peer can trigger an
│                       │      │                   out-of-memory
│                       │      │                   condition causing a Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: The earlier fix for CVE-2026-84784 was not
│                       │      │                   complete. It
│                       │      │                   failed to ignore retransmissions of the NEW_CONNECTION_ID
│                       │      │                   frame. The QUIC
│                       │      │                   implementation created and inserted a RETIRE_CONNECTION_ID
│                       │      │                   frame for every
│                       │      │                   retransmitted NEW_CONNECTION_ID frame it received and there
│                       │      │                   was no limit
│                       │      │                   on how many RETIRE_CONNECTION_ID frames were queued.
│                       │      │                   This issue allows a malicious remote QUIC stack to trigger
│                       │      │                   an unbounded
│                       │      │                   allocation of memory and eventually an out-of-memory (OOM)
│                       │      │                   condition.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │      │                  │       bdbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │      │                  │       73109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │      │                  │       e8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-107494.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8b761109fc8b282938bc63fc10743fc8f4cf1fc907e83f26629a9
│                       │      │                   d92700fd4d3 
│                       │      ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │      │                   stream handling 
│                       │      ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │      │                    the peer may
│                       │      │                   retain that stream's state for the lifetime of the
│                       │      │                   connection if the peer
│                       │      │                   resets the stream before the rejection is signalled, even
│                       │      │                   though the peer's
│                       │      │                   stream credit is returned.
│                       │      │                   
│                       │      │                   Impact summary: A remote client that completes a QUIC
│                       │      │                   handshake can repeatedly
│                       │      │                   open and reset streams, causing server memory to grow
│                       │      │                   without bound until the
│                       │      │                   process runs out of memory and every connection on it is
│                       │      │                   lost. This is a
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │      │                   Lifetime
│                       │      │                   Description: QUIC servers track each stream the peer opens.
│                       │      │                   When the incoming
│                       │      │                   stream policy rejects a stream, OpenSSL schedules a
│                       │      │                   STOP_SENDING frame, marks
│                       │      │                   the stream deleted and returns the peer's stream credit. A
│                       │      │                   deleted stream is
│                       │      │                   collected only once its receive part is fully drained, which
│                       │      │                    for a rejected
│                       │      │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │      │                   peer sends
│                       │      │                   RESET_STREAM first, the reset cancels the pending
│                       │      │                   STOP_SENDING, so it is never
│                       │      │                   sent or acknowledged and the stream is never collected.
│                       │      │                   The default configuration reaches this path. Once a
│                       │      │                   connection has a default
│                       │      │                   stream, meaning the application has read from or written to
│                       │      │                   the connection as
│                       │      │                   the tutorial server does, the effective incoming stream
│                       │      │                   policy rejects streams
│                       │      │                   the application does not accept. Applications that set the
│                       │      │                   REJECT policy
│                       │      │                   explicitly are affected too.
│                       │      │                   Each retained stream costs about 300 bytes, and the peer's
│                       │      │                   stream credit
│                       │      │                   window paces how quickly they accumulate. A client that
│                       │      │                   keeps the connection
│                       │      │                   open and keeps opening and resetting streams grows server
│                       │      │                   memory without
│                       │      │                   bound. The severity is Low because growth is slow, needs a
│                       │      │                   long-lived
│                       │      │                   connection, and causes no memory corruption or disclosure.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-401 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 3 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │      │                  │       f158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/ead311df103
│                       │      │                  │       7e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │      │                  │       046741479482c51cec815839e1b05 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-124709.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f0abb66985c9dd2e56520229e9e7d300a2ecfa0bcc9a4cb6fdf85
│                       │      │                   8edcfdbdfdf 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted EC
│                       │      │                   certificate in CMS encryption 
│                       │      ├ Description     : Issue summary: Encrypting a CMS message to an EC certificate
│                       │      │                    whose group order
│                       │      │                   is 1 may cause CMS_encrypt() or CMS_encrypt_ex() to loop
│                       │      │                   indefinitely.
│                       │      │                   
│                       │      │                   Impact summary: An attacker able to supply the recipient
│                       │      │                   certificate to an
│                       │      │                   application performing CMS encryption can cause that
│                       │      │                   application to loop
│                       │      │                   indefinitely, consuming CPU and resulting in Denial of
│                       │      │                   Service.
│                       │      │                   CWE: CWE-835: Loop with Unreachable Exit Condition
│                       │      │                   ('Infinite Loop')
│                       │      │                   Description: CMS_encrypt() and CMS_encrypt_ex() encrypt a
│                       │      │                   message to one or
│                       │      │                   more recipient certificates and, for an EC recipient,
│                       │      │                   generate an ephemeral
│                       │      │                   key in the recipient's group. If the certificate declares a
│                       │      │                   group order of 1,
│                       │      │                   random scalar generation can only produce zero. The key
│                       │      │                   generation routine
│                       │      │                   then retries without limit while waiting for a nonzero
│                       │      │                   private scalar, so the
│                       │      │                   call never returns.
│                       │      │                   The OpenSSL TLS and QUIC implementations do not use this
│                       │      │                   path. An application
│                       │      │                   is exposed only if it calls CMS_encrypt() or
│                       │      │                   CMS_encrypt_ex() with a recipient
│                       │      │                   certificate whose EC parameters are attacker-controlled.
│                       │      │                   Certificates with
│                       │      │                   normal EC group orders do not trigger the loop.
│                       │      │                   OpenSSL 4.0 and later reject unknown explicit EC groups in
│                       │      │                   default builds.
│                       │      │                   These versions are affected only when configured with the
│                       │      │                   enable-ec_explicit_curves option.
│                       │      │                   The result is a hang that consumes a CPU core until the
│                       │      │                   process is
│                       │      │                   interrupted, a Denial of Service. The severity is Low
│                       │      │                   because the attacker
│                       │      │                   must supply the recipient certificate and the application
│                       │      │                   must choose to
│                       │      │                   encrypt to it; ordinary CMS encryption to trusted recipients
│                       │      │                    is unaffected.
│                       │      │                   The fix makes EC key generation fail when the group has no
│                       │      │                   valid nonzero
│                       │      │                   private scalar, instead of retrying indefinitely.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.1, 4.0, 3.5 and 3.0 are not affected.
│                       │      │                   The FIPS provider
│                       │      │                   does not support arbitrary explicit EC domain parameters, so
│                       │      │                    an order-1 group
│                       │      │                   is rejected during key import before the vulnerable key
│                       │      │                   generation path is
│                       │      │                   reached. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-835 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │      │                  │       cdff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │      │                  │       bf5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │      │                  │       1f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-107496.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [39] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3bf59534edb8f37c03b39ea7b35de9c01a284089def415da3a919
│                       │      │                   f10b622621e 
│                       │      ├ Title           : openssl: openssl: Denial of Service via crafted CMS or
│                       │      │                   PKCS#7 SignedData message 
│                       │      ├ Description     : Issue summary: Verifying a maliciously crafted CMS or PKCS#7
│                       │      │                    SignedData
│                       │      │                   message with CRL checking enabled may consume excessive CPU
│                       │      │                   time, growing with
│                       │      │                   the square of the message size.
│                       │      │                   
│                       │      │                   Impact summary: An attacker who can submit a CMS or PKCS#7
│                       │      │                   SignedData message
│                       │      │                   to an application that verifies it with CRL checking enabled
│                       │      │                    can occupy a CPU
│                       │      │                   core for seconds to minutes, causing Denial of Service.
│                       │      │                   Applications that
│                       │      │                   leave CRL checking disabled are not affected.
│                       │      │                   CWE: CWE-407: Inefficient Algorithmic Complexity
│                       │      │                   Description: With CRL checking enabled, OpenSSL compares
│                       │      │                   each CRL distribution
│                       │      │                   point of a certificate against the issuing distribution
│                       │      │                   point of every
│                       │      │                   candidate CRL. For a nameRelativeToCRLIssuer distribution
│                       │      │                   point, the full name
│                       │      │                   is the CRL issuer name with the relative name appended.
│                       │      │                   Since the change that
│                       │      │                   deferred this computation, crl_crldp_check() rebuilds that
│                       │      │                   full name for each
│                       │      │                   candidate CRL and frees it again.
│                       │      │                   CMS_verify() and PKCS7_verify() take both the distribution
│                       │      │                   points and the
│                       │      │                   candidate CRLs from the message, and this scoring runs
│                       │      │                   before any signature is
│                       │      │                   checked. An application is exposed only if it sets
│                       │      │                   X509_V_FLAG_CRL_CHECK on
│                       │      │                   the store and does not pass CMS_NOCRL or PKCS7_NOCRL; CRL
│                       │      │                   checking is off by
│                       │      │                   default. In TLS the CRLs come from the local store, so a
│                       │      │                   peer controls only
│                       │      │                   the distribution point count.
│                       │      │                   The cost grows with the product of the distribution point
│                       │      │                   count, the CRL count
│                       │      │                   and the issuer name length, all chosen by the message
│                       │      │                   author; a few hundred
│                       │      │                   kilobytes can occupy a CPU core for tens of seconds.
│                       │      │                   Verification still fails
│                       │      │                   as it should, with no crash, no incorrect result and no
│                       │      │                   memory growth.
│                       │      │                   Requiring CRL checking is what limits the severity.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-407 
│                       │      │                  ╰ [1]: CWE-400 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │      │                  │       a17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │      │                  │       1a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │      │                  │       3e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-121482.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [40] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:eab4f90257a4f6dc228e368bebb4b1b1eb155bfdd09b42c4128d2
│                       │      │                   82cb545440b 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via NULL pointer
│                       │      │                   dereference during DANE TLSA record processing 
│                       │      ├ Description     : Issue summary: A DANE-enabled TLS client may crash by
│                       │      │                   dereferencing a NULL
│                       │      │                   pointer when processing an unusual combination of
│                       │      │                   certificate and TLSA
│                       │      │                   records.
│                       │      │                   
│                       │      │                   Impact summary: The impact is limited to a client crash
│                       │      │                   (potential Denial
│                       │      │                   of Service).
│                       │      │                   CWE: CWE-476: NULL Pointer Dereference
│                       │      │                   Description: A DANE-enabled TLS client that supports TLSA
│                       │      │                   records with at
│                       │      │                   least one of the PKIX-TA(0) or PKIX-EE(1) usages alongside
│                       │      │                   the DANE-TA(2)
│                       │      │                   usage may crash by dereferencing a NULL pointer if the
│                       │      │                   server claims a trusted
│                       │      │                   CA's certificate to be its end-entity certificate and has an
│                       │      │                    unusual mix of
│                       │      │                   associated TLSA records.
│                       │      │                   DANE SMTP clients should not be affected since only the
│                       │      │                   DANE-TA(2) and DANE-EE(3) TLSA record usages are specified
│                       │      │                   applicable
│                       │      │                   in SMTP.  For example, the Postfix MTA is not affected,
│                       │      │                   while the Exim
│                       │      │                   MTA does not at present use OpenSSL's DANE implementation.
│                       │      │                   Use of DANE in validation of RFC7250 raw public keys (RPKs)
│                       │      │                   is also
│                       │      │                   unaffected, as these only use DANE-EE(3) TLSA records.
│                       │      │                   Only applications that support combining the DANE PKI with a
│                       │      │                    traditional PKI
│                       │      │                   are potentially affected.  A DANE-enabled browser or
│                       │      │                   similar, that uses
│                       │      │                   OpenSSL's DANE API could be affected.
│                       │      │                   FIPS impact: no
│                       │      │                   The DANE API is outside the FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-476 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │      │                  │       b8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │      │                  │       27330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │      │                  │       3be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [49]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [50]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [51]: https://linux.oracle.com/cve/CVE-2026-84786.html 
│                       │      │                  ├ [52]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [53]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [54]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [55]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [56]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [41] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9ac7fad55c6d0ea6e2a7ba1cc9c799ac1834bd0de12bf2fa08d34
│                       │      │                   007d066a8bd 
│                       │      ├ Title           : openssl: openssl: Denial of Service via overlapping QUIC
│                       │      │                   CRYPTO frame processing 
│                       │      ├ Description     : Issue summary: A retransmitted QUIC CRYPTO frame can release
│                       │      │                    packet storage
│                       │      │                   while the TLS record layer retains a direct pointer into
│                       │      │                   that storage causing
│                       │      │                   use after free.
│                       │      │                   
│                       │      │                   Impact summary: A malicious QUIC server can cause a
│                       │      │                   heap-use-after-free read
│                       │      │                   in the OpenSSL QUIC client. The server can also identify one
│                       │      │                    allocator-adjacent
│                       │      │                   byte through the client's protected Handshake response.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: During CRYPTO stream processing, a pointer into
│                       │      │                    the first frame's
│                       │      │                   memory on the stream is lent to the TLS handshake
│                       │      │                   processing. The memory
│                       │      │                   must remain stable until it is processed and released.
│                       │      │                   However the processing
│                       │      │                   of retransmitted CRYPTO frames could release the memory if
│                       │      │                   the retransmitted
│                       │      │                   frame fully overlapped the existing frame. This then causes
│                       │      │                   use-after-free read
│                       │      │                   when the TLS handshake processing continues.
│                       │      │                   The use-after-free read can lead to a Denial-of-Service of
│                       │      │                   the client
│                       │      │                   application or a minor leak of information about the heap
│                       │      │                   memory contents
│                       │      │                   that might be overwritten with other data, subsequently
│                       │      │                   allocated by
│                       │      │                   the application, to the peer.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS module is not affected as the QUIC implementation
│                       │      │                   is outside of
│                       │      │                   the OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │      │                  │       c2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │      │                  │       989b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/f6244675833
│                       │      │                  │       e097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-95691.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [42] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cb8ab1a4ca4342c05cc9cc1277b2a83a0e9c9402d0270614ac2c6
│                       │      │                   2c2b51b3ffb 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via out-of-bounds read
│                       │      │                   in AES-GCM-SIV 
│                       │      ├ Description     : Issue summary: Setting an AES-GCM-SIV IV shorter than the
│                       │      │                   expected nonce
│                       │      │                   length via EVP_CipherInit_ex() may trigger a heap
│                       │      │                   out-of-bounds read.
│                       │      │                   Supplying a longer IV is silently truncated instead of
│                       │      │                   rejected.
│                       │      │                   
│                       │      │                   Impact summary: An application passing a caller-supplied IV
│                       │      │                   of the wrong
│                       │      │                   length may crash or read beyond its buffer. Because trailing
│                       │      │                    IV bytes are
│                       │      │                   ignored, an attacker who knows one message and tag may forge
│                       │      │                    messages under a
│                       │      │                   different IV.
│                       │      │                   CWE: CWE-125: Out-of-bounds Read
│                       │      │                   Description: AES-GCM-SIV copies the caller-supplied IV or
│                       │      │                   nonce into its
│                       │      │                   internal state using a copy whose length is taken from the
│                       │      │                   expected nonce size
│                       │      │                   rather than from the length the caller actually provided.
│                       │      │                   When the caller
│                       │      │                   passes a shorter IV, the copy reads past the end of the
│                       │      │                   caller's buffer;
│                       │      │                   AddressSanitizer confirms a heap out-of-bounds read reached
│                       │      │                   through
│                       │      │                   EVP_CipherInit_ex() into ossl_aes_gcm_siv_init(). When the
│                       │      │                   caller passes a
│                       │      │                   longer IV, the implementation silently discards the trailing
│                       │      │                    bytes instead of
│                       │      │                   rejecting the length.
│                       │      │                   The truncation breaks the binding between the IV and the
│                       │      │                   computed
│                       │      │                   authentication tag. An attacker who has observed a message
│                       │      │                   and its tag under
│                       │      │                   one IV can produce a message and tag that verify under a
│                       │      │                   different IV whose
│                       │      │                   first bytes match, since the surplus bytes never influence
│                       │      │                   the computation.
│                       │      │                   The message itself is unchanged, so this is a failure of IV
│                       │      │                   commitment rather
│                       │      │                   than a classic existential forgery.
│                       │      │                   Only applications that call EVP_CipherInit_ex() (or the
│                       │      │                   equivalent provider
│                       │      │                   cipher initialization) with an IV length other than the
│                       │      │                   standard 12 bytes for
│                       │      │                   AES-GCM-SIV are affected. The severity is limited because
│                       │      │                   the out-of-bounds
│                       │      │                   read is small and attacker-controlled only in length, and
│                       │      │                   the forgery requires
│                       │      │                   an unusual IV length choice by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected by this issue, as
│                       │      │                   AES-GCM-SIV is not an
│                       │      │                   approved algorithm. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-125 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 2 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │      │                  │       ef8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/510872388f5
│                       │      │                  │       d145cf870868b3d288a23822cb776 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │      │                  │       f3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-95692.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [43] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:eb11266c4aa42ac62853fb3044a11c9750a376ec0d67087d0bdb9
│                       │      │                   9bd3a333f3c 
│                       │      ├ Title           : openssl: openssl: Denial of Service via malformed PEM data
│                       │      │                   in PEM_X509_INFO_read_bio_ex 
│                       │      ├ Description     : Issue summary: When an application passes a stack to
│                       │      │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │      │                   fails,
│                       │      │                   OpenSSL frees every entry in the stack, both the old ones
│                       │      │                   and any new
│                       │      │                   ones, but leaves them in the stack.
│                       │      │                   
│                       │      │                   Impact summary: An application that passes an existing stack
│                       │      │                    to
│                       │      │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a
│                       │      │                   failed read may
│                       │      │                   use memory that was already freed. This can cause a crash
│                       │      │                   or, in
│                       │      │                   principle, memory corruption. Malformed PEM data can make
│                       │      │                   the read fail,
│                       │      │                   but only applications that pass an existing stack are
│                       │      │                   affected, and
│                       │      │                   OpenSSL itself does not do this.
│                       │      │                   CWE: CWE-416: Use After Free
│                       │      │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │      │                    CRLs and
│                       │      │                   private keys from PEM data and adds them to a stack of
│                       │      │                   X509_INFO
│                       │      │                   structures. If the application passes a stack that is not
│                       │      │                   NULL, the
│                       │      │                   function adds the new entries to it and must leave the
│                       │      │                   entries that are
│                       │      │                   already there unchanged.
│                       │      │                   If reading fails, the function frees every entry in the
│                       │      │                   stack. This
│                       │      │                   includes the entries that were there before the call, and
│                       │      │                   the entries
│                       │      │                   added by the call. It does not remove these entries from the
│                       │      │                    stack, so
│                       │      │                   the stack keeps pointers to freed memory. The failure can
│                       │      │                   happen at any
│                       │      │                   point, even before any entry was added. A PEM item with
│                       │      │                   invalid content
│                       │      │                   is enough.  This also happens if the stack was empty:
│                       │      │                   entries added
│                       │      │                   before the failure are freed but stay in the stack.
│                       │      │                   An application that then reads or frees the stack will use
│                       │      │                   memory that
│                       │      │                   was already freed. This can crash the application or, in
│                       │      │                   principle,
│                       │      │                   corrupt memory.
│                       │      │                   Only applications that pass a stack that is not NULL are
│                       │      │                   affected.
│                       │      │                   OpenSSL itself never does this. Its own callers, including
│                       │      │                   the code that
│                       │      │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │      │                    stack is
│                       │      │                   NULL, the function frees only the entries that it created
│                       │      │                   itself, which
│                       │      │                   is safe. We expect that very few applications pass an
│                       │      │                   existing stack. An
│                       │      │                   attacker can make the read fail with malformed PEM data, but
│                       │      │                    cannot make
│                       │      │                   an application pass an existing stack.
│                       │      │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │      │                   PEM_X509_INFO_read()
│                       │      │                   and PEM_X509_INFO_read_ex(), which use the same code.
│                       │      │                   OpenSSL 1.1.1 and
│                       │      │                   1.0.2 have only the first two of these functions.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 3 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ photon     : 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │      │                  │       558e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │      │                  │       60755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │      │                  │       d40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-107493.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [44] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ff4f7add0d6828bec03f1e433d93a65ed5a883c05e04b9b09b2e4
│                       │      │                   c51287aeefe 
│                       │      ├ Title           : openssl: openssl: Message forgery via improper processing of
│                       │      │                    additional authenticated data in AES-SIV 
│                       │      ├ Description     : Issue summary: An application that passes additional
│                       │      │                   authenticated data to
│                       │      │                   EVP_EncryptUpdate() or EVP_DecryptUpdate() after the
│                       │      │                   plaintext when using
│                       │      │                   AES-SIV may have that data excluded from authentication,
│                       │      │                   while the call still
│                       │      │                   reports success.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    within a message
│                       │      │                   is silently left unauthenticated. An attacker can forge the
│                       │      │                   AAD in messages
│                       │      │                   sent or received by such an application.
│                       │      │                   CWE: CWE-345: Insufficient Verification of Data
│                       │      │                   Authenticity
│                       │      │                   Description: AES-SIV in the default provider is an AEAD
│                       │      │                   mode, and
│                       │      │                   EVP_EncryptUpdate() and EVP_DecryptUpdate() are expected to
│                       │      │                   fold every piece
│                       │      │                   of additional authenticated data (AAD) into the S2V state
│                       │      │                   before the tag is
│                       │      │                   computed. When an application supplies AAD after the
│                       │      │                   plaintext,
│                       │      │                   aes_siv_cipher() still hands it to ossl_siv128_aad(), but
│                       │      │                   the tag has already
│                       │      │                   been computed and that state is never read again. The call
│                       │      │                   returns success and
│                       │      │                   leaves nothing on the error queue.
│                       │      │                   Only applications that use AES-SIV through the default
│                       │      │                   provider and pass AAD
│                       │      │                   in that order are exposed. The usual sequence, setting the
│                       │      │                   tag and supplying
│                       │      │                   AAD before the ciphertext, is unaffected, and OpenSSL's own
│                       │      │                   TLS, QUIC and CMS
│                       │      │                   implementations do not use AES-SIV this way. Other AEAD
│                       │      │                   ciphers either reject
│                       │      │                   late AAD or authenticate it.
│                       │      │                   A signer that supplies AAD after the plaintext produces a
│                       │      │                   tag covering only
│                       │      │                   the AAD sent before it, so an attacker can drop the later
│                       │      │                   AAD and the message
│                       │      │                   still verifies. The severity is Low because the flaw depends
│                       │      │                    on an unusual
│                       │      │                   call order chosen by the application.
│                       │      │                   FIPS impact: no
│                       │      │                   The AES-SIV algorithms are not FIPS validated. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-345 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-120666 
│                       │      │                  ├ [1]: https://github.com/advisories/GHSA-jmxr-64pp-4vfg 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/429ed93eed02
│                       │      │                  │      e337ac260d45a583353edab40070 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a35cd3a5625b
│                       │      │                  │      83643e4896115683cc12f39a8df6 
│                       │      │                  ├ [4]: https://github.com/openssl/openssl/commit/d48c5f13ade1
│                       │      │                  │      2430eb6ada25224ba04261310c41 
│                       │      │                  ├ [5]: https://nvd.nist.gov/vuln/detail/CVE-2026-120666 
│                       │      │                  ├ [6]: https://openssl-library.org/news/secadv/20261201.txt 
│                       │      │                  ╰ [7]: https://www.cve.org/CVERecord?id=CVE-2026-120666 
│                       │      ├ PublishedDate   : 2026-12-01T17:17:20.363Z 
│                       │      ╰ LastModifiedDate: 2026-12-07T19:17:30Z 
│                       ├ [45] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d84326de6671583a18992f11ab83dc19f5d320ec6d048eac5a603
│                       │      │                   fea3d0f7dfc 
│                       │      ├ Title           : openssl: OpenSSL: Denial of Service via unbounded
│                       │      │                   out-of-order QUIC stream fragment buffering 
│                       │      ├ Description     : Issue summary: A QUIC peer that sends many small
│                       │      │                   out-of-order STREAM fragments
│                       │      │                   while withholding the first byte of the stream may cause
│                       │      │                   OpenSSL to buffer
│                       │      │                   a large number of reassembly nodes occupying much larger
│                       │      │                   memory than
│                       │      │                   the actual data sent.
│                       │      │                   
│                       │      │                   Impact summary: A remote peer can pin large amounts of
│                       │      │                   memory on a server that
│                       │      │                   accepts incoming QUIC streams, potentially exhausting memory
│                       │      │                    and causing
│                       │      │                   Denial of Service.
│                       │      │                   CWE: CWE-770: Allocation of Resources Without Limits or
│                       │      │                   Throttling
│                       │      │                   Description: QUIC receive flow control limits the highest
│                       │      │                   byte offset a peer
│                       │      │                   may reach on a stream. It does not limit how many
│                       │      │                   out-of-order fragments the
│                       │      │                   receiver buffers. OpenSSL allocates a reassembly node for
│                       │      │                   each non-adjacent
│                       │      │                   STREAM fragment and never caps the count. A peer that opens
│                       │      │                   a stream and sends
│                       │      │                   many one-byte fragments at increasing offsets, while
│                       │      │                   withholding the first
│                       │      │                   byte, makes the receiver retain one node per fragment
│                       │      │                   without delivering any
│                       │      │                   data.
│                       │      │                   Only applications that accept incoming streams are exposed.
│                       │      │                   With the default
│                       │      │                   policy, which rejects peer-initiated streams, the stream is
│                       │      │                   torn down before
│                       │      │                   state accumulates. Because the read side never advances past
│                       │      │                    the missing
│                       │      │                   prefix, the flow control window never slides and the nodes
│                       │      │                   stay pinned for the
│                       │      │                   life of the connection.
│                       │      │                   The per-stream window bounds the highest offset, so the
│                       │      │                   memory one stream can
│                       │      │                   pin is finite, but it can reach tens of megabytes and,
│                       │      │                   across many streams and
│                       │      │                   connections, drive memory pressure and Denial of Service.
│                       │      │                   The severity is
│                       │      │                   limited because the exhaustion is bounded by flow control
│                       │      │                   and requires a
│                       │      │                   non-default configuration.
│                       │      │                   FIPS impact: no
│                       │      │                   The affected code is outside the FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-770 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │      │                  │       4665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │      │                  │       881365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │      │                  │       6e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-84785.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [54]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [46] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6086305d13a7913d791d5a9cbba0095a5383d25c4bcc0527f6a72
│                       │      │                   e31de1b4827 
│                       │      ├ Title           : openssl: openssl: Information disclosure via uninitialized
│                       │      │                   memory in QUIC peer detection 
│                       │      ├ Description     : Issue summary: QUIC, when performing automated peer
│                       │      │                   detection, may allow
│                       │      │                   uninitialized stack data to leak into the received address
│                       │      │                   which is then used
│                       │      │                   as the destination for outgoing packets.
│                       │      │                   
│                       │      │                   Impact summary: Applications using QUIC's automated peer
│                       │      │                   detection mechanism
│                       │      │                   may receive an invalid address, leading to connection loss
│                       │      │                   and disclosure of
│                       │      │                   uninitialized stack data to an attacker observing the
│                       │      │                   outgoing network traffic.
│                       │      │                   CWE: CWE-457 (Use of Uninitialized Variable)
│                       │      │                   Description: The OpenSSL QUIC stack contains a feature in
│                       │      │                   which, when using an
│                       │      │                   already connected socket, it will auto-detect the peer
│                       │      │                   address during the SSL
│                       │      │                   handshake.  This feature uses the getpeername() function,
│                       │      │                   passing a buffer of
│                       │      │                   sufficient length to hold any supported address family, but
│                       │      │                   passes a buffer
│                       │      │                   length that is only sized such that larger addresses, such
│                       │      │                   as IPv6, cannot be
│                       │      │                   retrieved. The getpeername() function however, still returns
│                       │      │                    the full address
│                       │      │                   length, which is accepted as the valid input buffer length,
│                       │      │                   leading to the
│                       │      │                   address buffer containing uninitialized stack data instead
│                       │      │                   of the actual peer
│                       │      │                   address. The invalid peer address is then used as
│                       │      │                   destination for the outgoing
│                       │      │                   packets which leads to a connectivity breakage and a leakage
│                       │      │                    of the
│                       │      │                   uninitialized stack data to passive network observers.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules in 4.0, 3.6, 3.5, 3.4, and 3.0 are not
│                       │      │                   affected by this CVE as
│                       │      │                   the affected protocol is not implemented in the FIPS
│                       │      │                   module. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-457 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 2 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │      │                  │       ad62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │      │                  │       401e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │      │                  │       50b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-88822.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [54]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [47] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e72a093cbb847ae1ae39af7cff81581c5acbd75b97a1d112afc0a
│                       │      │                   d0f163be60d 
│                       │      ├ Title           : openssl: OpenSSL: Message authentication bypass via
│                       │      │                   zero-length AAD update 
│                       │      ├ Description     : Issue summary: The AES-GCM-SIV implementation treats a
│                       │      │                   zero-length Additional
│                       │      │                   Authenticated Data (AAD) update as a reset of all the AAD
│                       │      │                   supplied so far,
│                       │      │                   instead of leaving the AAD unchanged. An application that
│                       │      │                   supplies its AAD in
│                       │      │                   several fragments, one of which is empty, therefore produces
│                       │      │                    or verifies
│                       │      │                   messages whose authentication tag does not cover the AAD
│                       │      │                   supplied before
│                       │      │                   the empty fragment.
│                       │      │                   
│                       │      │                   Impact summary: Data an application intended to authenticate
│                       │      │                    alongside a
│                       │      │                   message is silently left unauthenticated. An attacker can
│                       │      │                   forge the AAD of such
│                       │      │                   a message.
│                       │      │                   CWE: CWE-325: Missing Cryptographic Step
│                       │      │                   Description: An application passing AAD in multiple chunks
│                       │      │                   of which some have
│                       │      │                   zero length will have the previous AAD chunks effectively
│                       │      │                   unauthenticated. Also,
│                       │      │                   on context re-initialisation, the AAD was not reset, which
│                       │      │                   meant that any AAD
│                       │      │                   accumulated from the previous context usage were also
│                       │      │                   included in the AAD of the
│                       │      │                   new message.
│                       │      │                   The fix makes a zero-length AAD update a no-op and clears
│                       │      │                   any accumulated AAD
│                       │      │                   whenever the context is re-initialised with a key or a
│                       │      │                   nonce.
│                       │      │                   A re-initialisation that only changes parameters keeps the
│                       │      │                   AAD.
│                       │      │                   FIPS impact: no
│                       │      │                   The FIPS modules are not affected, as AES-GCM-SIV is not a
│                       │      │                   FIPS approved
│                       │      │                   algorithm and is implemented only in the default provider,
│                       │      │                   outside the
│                       │      │                   OpenSSL FIPS module boundary. 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-325 
│                       │      ├ VendorSeverity   ╭ alma       : 3 
│                       │      │                  ├ amazon     : 2 
│                       │      │                  ├ azure      : 2 
│                       │      │                  ├ julia      : 3 
│                       │      │                  ├ oracle-oval: 3 
│                       │      │                  ├ redhat     : 1 
│                       │      │                  ├ rocky      : 3 
│                       │      │                  ╰ ubuntu     : 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111466 
│                       │      │                  ├ [1] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [2] : https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [28]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [29]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [42]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [43]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [44]: https://errata.rockylinux.org/RLSA-2026:111466 
│                       │      │                  ├ [45]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │      │                  │       8d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │      │                  │       b5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │      │                  │       16dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289840 
│                       │      │                  ├ [50]: https://linux.oracle.com/cve/CVE-2026-88823.html 
│                       │      │                  ├ [51]: https://linux.oracle.com/errata/ELSA-2026-500758.html 
│                       │      │                  ├ [52]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [53]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [54]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [55]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [48] ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:db277f1e83a571ecebf286458bf1413e85bdb1d9a107654981ec2
│                       │      │                   d2062ceb7d7 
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
│                       ├ [49] ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:98165f762f82ec6e2873aa7c46949b8c6749ebead7cabd7f4201d
│                       │      │                   fb7ddc951e5 
│                       │      ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │      │                   HTTP daemon document root 
│                       │      ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │      │                   httpd without an explicit document root or reduced-privilege
│                       │      │                    user when HTTPD_OPTS is unset. In the validated standard
│                       │      │                   OpenRC boot path, the service runs as UID/GID 0 with / as
│                       │      │                   its working directory and listens on port 80. Because
│                       │      │                   BusyBox uses its current directory as the default HTTP home,
│                       │      │                    an unauthenticated network client can retrieve
│                       │      │                   URL-addressable files and special filesystem objects that
│                       │      │                   the root process can open. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-552 
│                       │      ├ VendorSeverity   ─ redhat: 3 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │      │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │      │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/06
│                       │      │                  │      463674236653aa3ba0795479b04675c29e668c/main/busybox/ht
│                       │      │                  │      tpd.initd 
│                       │      │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/
│                       │      │                  │      670c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │      │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/
│                       │      │                  │      busybox-extras-openrc 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │      ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │      ╰ LastModifiedDate: 2026-12-18T23:22:45.91Z 
│                       ├ [50] ╭ VulnerabilityID : CVE-2026-38754 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r33 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38754 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8600fa768653e26584aeb55acbb9195ae6de553505bcb174e6e3f
│                       │      │                   942fab33614 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   ifsbreakup() function 
│                       │      ├ Description     : A heap overflow in the ifsbreakup() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ╭ [0]: CWE-125 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38754 
│                       │      │                  ├ [1]: https://busybox.net 
│                       │      │                  ├ [2]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092353.html 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092360.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38754 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38754 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.233Z 
│                       │      ╰ LastModifiedDate: 2026-07-22T15:16:54.52Z 
│                       ├ [51] ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r34 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:bd09a029920c0a6573e376c319df96cba04a167ad30163689f401
│                       │      │                   3dab825ca33 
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
│                       ├ [52] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cd7d1ee8897dd6442800cf596604cdc05e595d1e08db23beb5831
│                       │      │                   a6d002983b4 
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
│                       ├ [53] ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r35 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8cfa28f6d92355feeadbcf50f88a4d9b2bd194bec086b92c35209
│                       │      │                   7913a6a75d5 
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
│                       ╰ [54] ╭ VulnerabilityID : CVE-2026-4738 
│                              ├ PkgID           : zlib@1.3.2-r1 
│                              ├ PkgName         : zlib 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                              │                  ╰ UID : a36f4f741c6a4024 
│                              ├ InstalledVersion: 1.3.2-r1 
│                              ├ FixedVersion    : 1.4-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                              │                  │         b12a38f23cb1c3680a84 
│                              │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                              │                            e4a8cd078d20e9dc33a4 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:5e9705abc488362b2a6ed9bf49d44bc064eee66acb17525f49969
│                              │                   8fde3e0fb92 
│                              ├ Title           : Improper Restriction of Operations within the Bounds of a
│                              │                   Memory Buffe ... 
│                              ├ Description     : Improper Restriction of Operations within the Bounds of a
│                              │                   Memory Buffer vulnerability in OSGeo gdal
│                              │                   (frmts/zlib/contrib/infback9 modules). This vulnerability is
│                              │                    associated with program files inftree9.C‎.
│                              │                   
│                              │                   This issue affects gdal: before 3.11.0. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs           ─ [0]: CWE-119 
│                              ├ VendorSeverity   ╭ bitnami: 4 
│                              │                  ├ julia  : 4 
│                              │                  ╰ ubuntu : 2 
│                              ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                              │                  │         │            /VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y
│                              │                  │         │            /R:U/V:C/RE:L/U:Amber 
│                              │                  │         ╰ V40Score : 9.4 
│                              │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H
│                              │                            │            /VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y
│                              │                            │            /R:U/V:C/RE:L/U:Amber 
│                              │                            ╰ V40Score : 9.4 
│                              ├ References       ╭ [0]: https://github.com/OSGeo/gdal/pull/12244 
│                              │                  ├ [1]: https://github.com/advisories/GHSA-hp6p-5qh5-w9fj 
│                              │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-4738 
│                              │                  ├ [3]: https://ubuntu.com/security/notices/USN-9224-1 
│                              │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                              ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                              ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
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
                              ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2fb
                              │                  │         12a38f23cb1c3680a84 
                              │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61e
                              │                            4a8cd078d20e9dc33a4 
                              ├ SeveritySource  : ghsa 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-142242 
                              ├ DataSource       ╭ ID  : ghsa 
                              │                  ├ Name: GitHub Security Advisory Maven 
                              │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
                              │                          osystem%3Amaven 
                              ├ Fingerprint     : sha256:7d17e335764e3bab490c2401d74725101a6d257947ecb377837b27
                              │                   3a7c80e00f 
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
