```yaml
╭ [0] ╭ Target         : nmaguiar/socksd:edge (alpine 3.24.4) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox@1.37.0-r31 
│                       │     ├ PkgName         : busybox 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=3
│                       │     │                  │       .24.4 
│                       │     │                  ╰ UID : 63ae16521d12b65a 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:29d490c048e953da9cb331fea9d7bbbfa3136ca8956fc
│                       │     │                  │         7255a4184e97b4f3abe 
│                       │     │                  ╰ DiffID: sha256:3280ae010b5c5f7269b35c9c91230d97fc86374eae398
│                       │     │                            b594f11a5b25703bdb7 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:ee655155f08b0b1b18ab8b8a1ef2128b6226a8ed52f930da014774
│                       │     │                   3626d13327 
│                       │     ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │     │                   HTTP daemon document root 
│                       │     ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │     │                   httpd without an explicit document root or reduced-privilege
│                       │     │                   user when HTTPD_OPTS is unset. In the validated standard
│                       │     │                   OpenRC boot path, the service runs as UID/GID 0 with / as its
│                       │     │                    working directory and listens on port 80. Because BusyBox
│                       │     │                   uses its current directory as the default HTTP home, an
│                       │     │                   unauthenticated network client can retrieve URL-addressable
│                       │     │                   files and special filesystem objects that the root process
│                       │     │                   can open. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-552 
│                       │     ├ VendorSeverity   ─ redhat: 3 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/
│                       │     │                           │           A:N 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │     │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │     │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/064
│                       │     │                  │      63674236653aa3ba0795479b04675c29e668c/main/busybox/http
│                       │     │                  │      d.initd 
│                       │     │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/6
│                       │     │                  │      70c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │     │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/b
│                       │     │                  │      usybox-extras-openrc 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │     ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │     ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │     ├ PkgName         : busybox-binsh 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&di
│                       │     │                  │       stro=3.24.4 
│                       │     │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:29d490c048e953da9cb331fea9d7bbbfa3136ca8956fc
│                       │     │                  │         7255a4184e97b4f3abe 
│                       │     │                  ╰ DiffID: sha256:3280ae010b5c5f7269b35c9c91230d97fc86374eae398
│                       │     │                            b594f11a5b25703bdb7 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:049c202f89859b1eed32038075536d6c923cd3adfaacce0fec4834
│                       │     │                   d463eb3918 
│                       │     ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │     │                   HTTP daemon document root 
│                       │     ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │     │                   httpd without an explicit document root or reduced-privilege
│                       │     │                   user when HTTPD_OPTS is unset. In the validated standard
│                       │     │                   OpenRC boot path, the service runs as UID/GID 0 with / as its
│                       │     │                    working directory and listens on port 80. Because BusyBox
│                       │     │                   uses its current directory as the default HTTP home, an
│                       │     │                   unauthenticated network client can retrieve URL-addressable
│                       │     │                   files and special filesystem objects that the root process
│                       │     │                   can open. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-552 
│                       │     ├ VendorSeverity   ─ redhat: 3 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/
│                       │     │                           │           A:N 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │     │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │     │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/064
│                       │     │                  │      63674236653aa3ba0795479b04675c29e668c/main/busybox/http
│                       │     │                  │      d.initd 
│                       │     │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/6
│                       │     │                  │      70c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │     │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/b
│                       │     │                  │      usybox-extras-openrc 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │     ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │     ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : ssl_client@1.37.0-r31 
│                       │     ├ PkgName         : ssl_client 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&distr
│                       │     │                  │       o=3.24.4 
│                       │     │                  ╰ UID : d9c42a66b6b0697 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:29d490c048e953da9cb331fea9d7bbbfa3136ca8956fc
│                       │     │                  │         7255a4184e97b4f3abe 
│                       │     │                  ╰ DiffID: sha256:3280ae010b5c5f7269b35c9c91230d97fc86374eae398
│                       │     │                            b594f11a5b25703bdb7 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:807b93b37b18b695d7a9cebac6b862bfb7e7ef04efab03a170a3f6
│                       │     │                   a4dc5b3af1 
│                       │     ├ Title           : busybox: BusyBox: Information disclosure via unconfigured
│                       │     │                   HTTP daemon document root 
│                       │     ├ Description     : Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox
│                       │     │                   httpd without an explicit document root or reduced-privilege
│                       │     │                   user when HTTPD_OPTS is unset. In the validated standard
│                       │     │                   OpenRC boot path, the service runs as UID/GID 0 with / as its
│                       │     │                    working directory and listens on port 80. Because BusyBox
│                       │     │                   uses its current directory as the default HTTP home, an
│                       │     │                   unauthenticated network client can retrieve URL-addressable
│                       │     │                   files and special filesystem objects that the root process
│                       │     │                   can open. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-552 
│                       │     ├ VendorSeverity   ─ redhat: 3 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/
│                       │     │                           │           A:N 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-140044 
│                       │     │                  ├ [1]: https://fluidattacks.com/advisories/pulp 
│                       │     │                  ├ [2]: https://gitlab.alpinelinux.org/alpine/aports/-/blob/064
│                       │     │                  │      63674236653aa3ba0795479b04675c29e668c/main/busybox/http
│                       │     │                  │      d.initd 
│                       │     │                  ├ [3]: https://gitlab.alpinelinux.org/alpine/aports/-/commit/6
│                       │     │                  │      70c4c332e98ff2e88db95867c088c82161d1cf5 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-140044 
│                       │     │                  ├ [5]: https://pkgs.alpinelinux.org/package/edge/main/x86_64/b
│                       │     │                  │      usybox-extras-openrc 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-140044 
│                       │     ├ PublishedDate   : 2026-12-01T18:17:26.577Z 
│                       │     ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ╰ [3] ╭ VulnerabilityID : CVE-2026-4738 
│                             ├ PkgID           : zlib@1.3.2-r1 
│                             ├ PkgName         : zlib 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                             │                  ╰ UID : a36f4f741c6a4024 
│                             ├ InstalledVersion: 1.3.2-r1 
│                             ├ FixedVersion    : 1.4-r0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:29d490c048e953da9cb331fea9d7bbbfa3136ca8956fc
│                             │                  │         7255a4184e97b4f3abe 
│                             │                  ╰ DiffID: sha256:3280ae010b5c5f7269b35c9c91230d97fc86374eae398
│                             │                            b594f11a5b25703bdb7 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:e23825adfaca77e827842b17f20304103de2816c4adc7bb39552a0
│                             │                   a36a037ecf 
│                             ├ Title           : Improper Restriction of Operations within the Bounds of a
│                             │                   Memory Buffe ... 
│                             ├ Description     : Improper Restriction of Operations within the Bounds of a
│                             │                   Memory Buffer vulnerability in OSGeo gdal
│                             │                   (frmts/zlib/contrib/infback9 modules). This vulnerability is
│                             │                   associated with program files inftree9.C‎.
│                             │                   
│                             │                   This issue affects gdal: before 3.11.0. 
│                             ├ Severity        : MEDIUM 
│                             ├ CweIDs           ─ [0]: CWE-119 
│                             ├ VendorSeverity   ╭ bitnami: 4 
│                             │                  ├ julia  : 4 
│                             │                  ╰ ubuntu : 2 
│                             ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/
│                             │                  │         │            VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y/R
│                             │                  │         │            :U/V:C/RE:L/U:Amber 
│                             │                  │         ╰ V40Score : 9.4 
│                             │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/
│                             │                            │            VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y/R
│                             │                            │            :U/V:C/RE:L/U:Amber 
│                             │                            ╰ V40Score : 9.4 
│                             ├ References       ╭ [0]: https://github.com/OSGeo/gdal/pull/12244 
│                             │                  ├ [1]: https://github.com/advisories/GHSA-hp6p-5qh5-w9fj 
│                             │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-4738 
│                             │                  ├ [3]: https://ubuntu.com/security/notices/USN-9224-1 
│                             │                  ╰ [4]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                             ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                             ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
