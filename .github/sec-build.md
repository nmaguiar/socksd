```yaml
╭ [0] ╭ Target         : nmaguiar/socksd:build (alpine 3.24.4) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox@1.37.0-r31 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=
│                       │      │                  │       3.24.4 
│                       │      │                  ╰ UID : 63ae16521d12b65a 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ac4a7e3fc457f5265dfdffeaae4646229ac812d6fff8de69a5baf
│                       │      │                   6733859e575 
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
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&d
│                       │      │                  │       istro=3.24.4 
│                       │      │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a7888d62d3a44e0e6ec32b9ad126671519da882e2bea259ba2ad1
│                       │      │                   21e85102830 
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
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5d33d41a7b12b93942d0e12d1a3be7feb8597ffd7c6243f67a846
│                       │      │                   5fddaa57f5e 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │      │                  │       bdbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │      │                  │       73109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │      │                  │       e8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:9c5808364ee54378a6af5ed45314a7b2be4e59e18d970e3eb906c
│                       │      │                   7817c471060 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │      │                  │       f158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/ead311df103
│                       │      │                  │       7e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │      │                  │       046741479482c51cec815839e1b05 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:f4072f4cd56756fe7990b659cb65fd2af58357f6a6711547d232e
│                       │      │                   1d55f035c66 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │      │                  │       cdff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │      │                  │       bf5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │      │                  │       1f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:51ea60e18fd3bfdb6235a8cf200c1bc87d99ec3930d14b6078dca
│                       │      │                   ddfbb26d3ea 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │      │                  │       a17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │      │                  │       1a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │      │                  │       3e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:048481afd76bc4d20fcf1e931b17a266b908ca598144d1a8ccc48
│                       │      │                   e311fe45e68 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │      │                  │       b8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │      │                  │       27330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │      │                  │       3be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:44a467d0ed29c3b6b4736ecce24c89cd5f05e74cd84dd777f8b99
│                       │      │                   3bc7523ab14 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │      │                  │       c2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │      │                  │       989b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/f6244675833
│                       │      │                  │       e097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:81529760c114323a1cc792f04054cfbcb161df7641a549a57d6c0
│                       │      │                   d85c00d7053 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │      │                  │       ef8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/510872388f5
│                       │      │                  │       d145cf870868b3d288a23822cb776 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │      │                  │       f3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:d56d8b502284ca484229122e64bc87cb2a24874fc80fb63f92ee0
│                       │      │                   f608d78bfdc 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │      │                  │       558e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │      │                  │       60755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │      │                  │       d40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a5596509792786dff30c58711a5d5cf45881401917ed99a37356b
│                       │      │                   e57d7bc065e 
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
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4aecf750162ca77e347999c8c858f14684172f1bbfaf93d1a2d98
│                       │      │                   cc04af40a8b 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │      │                  │       4665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │      │                  │       881365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │      │                  │       6e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [51]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:1841505539d38102e2b49ad1f82faea40b013ba6d2a81bfc4d06d
│                       │      │                   fae7666ae23 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │      │                  │       ad62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │      │                  │       401e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │      │                  │       50b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [51]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : libcrypto3@3.5.9-r0 
│                       │      ├ PkgName         : libcrypto3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r0?arch=x86_64&distro
│                       │      │                  │       =3.24.4 
│                       │      │                  ╰ UID : 2ab770cc1bb4c036 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:387f936cef03427505a1153f7e045baa8f887b02c6ffc8f88951c
│                       │      │                   69d046871ec 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │      │                  │       8d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │      │                  │       b5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │      │                  │       16dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6eed5d801183da102105a8f1a9925cb2ac37a1a2077f949179978
│                       │      │                   22894269802 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │      │                  │       bdbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │      │                  │       73109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │      │                  │       e8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:85352c5a15762e614a2127f6e28d80abbb32a935ebf91885c10e2
│                       │      │                   987902bca3f 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │      │                  │       f158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/ead311df103
│                       │      │                  │       7e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │      │                  │       046741479482c51cec815839e1b05 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ab31f948a1e23a2517df56a8a049baf41459ae671a105405b10cd
│                       │      │                   f2803f2cd36 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │      │                  │       cdff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │      │                  │       bf5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │      │                  │       1f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:762f4b7bd620fdaefebc50dbbdb6ba80f2db263692444c9492cb2
│                       │      │                   b8a8eb5344a 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │      │                  │       a17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │      │                  │       1a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │      │                  │       3e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:b570719ffff6c680ad40e8da4d163affdefb6290dffa60ebb52bf
│                       │      │                   32bb7bdc9db 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │      │                  │       b8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │      │                  │       27330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │      │                  │       3be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a1da68fb022c6efd80dc094f06b97ad8ef991a6985abc74661582
│                       │      │                   292eccb9b19 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │      │                  │       c2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │      │                  │       989b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/f6244675833
│                       │      │                  │       e097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:dc9f096a7fc2b1abac76456704a9100427827a420d48a68ec1267
│                       │      │                   c05af7ea219 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │      │                  │       ef8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/510872388f5
│                       │      │                  │       d145cf870868b3d288a23822cb776 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │      │                  │       f3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:37376afbf9c2ed3c934f9dc57064ab04560e6a79783b444036228
│                       │      │                   213c58f8299 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │      │                  │       558e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │      │                  │       60755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │      │                  │       d40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6a9502fef7588fa25c520a09066ec65be4b75f1cec02cc694b58e
│                       │      │                   82f9ced112b 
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
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6b8a40c0baa64ccbf0d718b889113f00a37d6fb673863e94e67c3
│                       │      │                   a3b45a0f3b2 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │      │                  │       4665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │      │                  │       881365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │      │                  │       6e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [51]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [24] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ee9c989f1be779ae5378583b2666f02bce60934488387fc82ce93
│                       │      │                   9fd4874d2a8 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │      │                  │       ad62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │      │                  │       401e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │      │                  │       50b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [51]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [25] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : libssl3@3.5.9-r0 
│                       │      ├ PkgName         : libssl3 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : d23444aacbfebc1b 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2fcef95bb846991b4e6f80ad87c2e60fe53aa87649f68dc6c56b0
│                       │      │                   a854692df6e 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │      │                  │       8d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │      │                  │       b5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │      │                  │       16dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [26] ╭ VulnerabilityID : CVE-2026-107494 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107494 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7b96645f51ab665c5fedf9698d9c872f0dc661739de171fc835c4
│                       │      │                   76fb20e8784 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107494 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-9x26-7724-x23j 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/734c6cd7444
│                       │      │                  │       bdbf589bfec917e47598c1b21ddd3 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/c94e74a0d62
│                       │      │                  │       73109ac86ad98ce42354c60499d1d 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/dec00b87a89
│                       │      │                  │       e8f81cef0e50cbbecdfad4d377849 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33544 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-107494 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-107494 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:01.347Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:15.133Z 
│                       ├ [27] ╭ VulnerabilityID : CVE-2026-124709 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:e1f9c5d736137499aa65e3f74653102eb2aa4589a19d26b1ae829
│                       │      │                   b7a4c839c12 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 3 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-v2xh-2vwr-xq7g 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/22291a6af12
│                       │      │                  │       f158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/ead311df103
│                       │      │                  │       7e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/f3acb0a3328
│                       │      │                  │       046741479482c51cec815839e1b05 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [28] ╭ VulnerabilityID : CVE-2026-107496 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107496 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:98f5f27a10291c871a90e865a4ef92d8476a7b825fe50c4149913
│                       │      │                   be7a61df26b 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-vv67-6crp-mvmp 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/36e15b618de
│                       │      │                  │       cdff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/a0051cfe699
│                       │      │                  │       bf5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/a8531368ddb
│                       │      │                  │       1f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [29] ╭ VulnerabilityID : CVE-2026-121482 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-121482 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0586d485e9bac19aebea3d57fc8b928914686027732c7834bb342
│                       │      │                   78cc89e437f 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.3 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-121482 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-frqh-hqg8-j36v 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/14a9f9ad6e8
│                       │      │                  │       a17437fb75545f33e4fc56e9d41f6 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/468c287cf45
│                       │      │                  │       1a834b370b69ab321b8ffdfac23aa 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c37874e29c4
│                       │      │                  │       3e86f5ed94d02275f1c31cf68afb3 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33546 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-121482 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-121482 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:04.423Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:17.953Z 
│                       ├ [30] ╭ VulnerabilityID : CVE-2026-84786 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84786 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a8ebef83ba63184898013463818def1f498e0aa7b59cc11558c00
│                       │      │                   2d26cc7ce00 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-84786 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-fwhc-6r4g-7gqw 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/1ad851363d5
│                       │      │                  │       b8588b0d40edcc045fd633e93f0c2 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/a7e57082ccb
│                       │      │                  │       27330a42f5f116a4e125b13bdcfef 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/fecc9ee387f
│                       │      │                  │       3be48afdaced3aeef243dc1566aab 
│                       │      │                  ├ [48]: https://github.com/openssl/openssl/pull/33634 
│                       │      │                  ├ [49]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [50]: https://nvd.nist.gov/vuln/detail/CVE-2026-84786 
│                       │      │                  ├ [51]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ├ [52]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [53]: https://www.cve.org/CVERecord?id=CVE-2026-84786 
│                       │      ├ PublishedDate   : 2026-11-18T12:17:23.473Z 
│                       │      ╰ LastModifiedDate: 2026-11-24T12:17:26.13Z 
│                       ├ [31] ╭ VulnerabilityID : CVE-2026-95691 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95691 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2c26e0444eb1ff460db62c2be08c6bf766ffc9d5710d83498e530
│                       │      │                   81424308170 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 8.1 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-q8c3-jq6j-fc5f 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/dd90ceb99a3
│                       │      │                  │       c2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/ec9d4de9d03
│                       │      │                  │       989b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/f6244675833
│                       │      │                  │       e097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [32] ╭ VulnerabilityID : CVE-2026-95692 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-95692 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:853365212f53b99537c59838766654dd3d4a1b2392d8ff641e6b1
│                       │      │                   27ecd3839c8 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-529p-7xq5-2rq6 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/257a3427aa0
│                       │      │                  │       ef8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/510872388f5
│                       │      │                  │       d145cf870868b3d288a23822cb776 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/70a47ac78b6
│                       │      │                  │       f3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [33] ╭ VulnerabilityID : CVE-2026-107493 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r2 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:cb8ec289e357a30ba5f818c0e43f2d9083e75766b3e58bc421240
│                       │      │                   23313e37493 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 3 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ photon: 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 7.7 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-jvvm-vvmf-jf3r 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/0486dfadfec
│                       │      │                  │       558e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/c57a5ccf0c0
│                       │      │                  │       60755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/c8f6d04f8e6
│                       │      │                  │       d40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [34] ╭ VulnerabilityID : CVE-2026-120666 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-120666 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a27a15ab31d0f7c4a926fcd1be5067adfadd9b165b9e9b697ab7f
│                       │      │                   eb086f89a43 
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
│                       ├ [35] ╭ VulnerabilityID : CVE-2026-84785 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.10-r0 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84785 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:2c886973d922d68a2d7425ef7c37d189de19546b8bbada1b44b15
│                       │      │                   74d8ef92ba0 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                  │        │           /A:H 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-84785 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-p7pj-vwgw-498c 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/05bfccf6818
│                       │      │                  │       4665b989dc7001fc5f1f885f84194 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/7a14b6e410c
│                       │      │                  │       881365881596231ea6f88e7d27c6e 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/fead004f52d
│                       │      │                  │       6e5efffa62019ea451218c0aa79e9 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-84785 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261124.txt 
│                       │      │                  ╰ [51]: https://www.cve.org/CVERecord?id=CVE-2026-84785 
│                       │      ├ PublishedDate   : 2026-11-24T12:17:25.983Z 
│                       │      ╰ LastModifiedDate: 2026-11-30T17:18:57.517Z 
│                       ├ [36] ╭ VulnerabilityID : CVE-2026-88822 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88822 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:4ba04c8dc69c24cfdcb078e42a2e526fca24487bfbe6bdbb07e66
│                       │      │                   c25523d8e3f 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 2 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 6.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-m2vh-6qf5-47p9 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/1a73dc590cb
│                       │      │                  │       ad62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/7b4f5344aa0
│                       │      │                  │       401e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/911eee8eb75
│                       │      │                  │       50b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [51]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [37] ╭ VulnerabilityID : CVE-2026-88823 
│                       │      ├ PkgID           : openssl@3.5.9-r0 
│                       │      ├ PkgName         : openssl 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r0?arch=x86_64&distro=3.
│                       │      │                  │       24.4 
│                       │      │                  ╰ UID : fda9ea450195b8e9 
│                       │      ├ InstalledVersion: 3.5.9-r0 
│                       │      ├ FixedVersion    : 3.5.9-r1 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-88823 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8c6634dbd0fcbc52aa76d0cafee7e590de62a5f70d22b6d44b3c2
│                       │      │                   94cae53a129 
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
│                       │      ├ VendorSeverity   ╭ alma  : 3 
│                       │      │                  ├ amazon: 2 
│                       │      │                  ├ azure : 2 
│                       │      │                  ├ julia : 3 
│                       │      │                  ├ redhat: 1 
│                       │      │                  ├ rocky : 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ╭ julia  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H
│                       │      │                  │        │           /A:N 
│                       │      │                  │        ╰ V3Score : 7.5 
│                       │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0] : https://access.redhat.com/errata/RHSA-2026:111468 
│                       │      │                  ├ [1] : https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [2] : https://bugzilla.redhat.com/2570341 
│                       │      │                  ├ [3] : https://bugzilla.redhat.com/2570545 
│                       │      │                  ├ [4] : https://bugzilla.redhat.com/2570663 
│                       │      │                  ├ [5] : https://bugzilla.redhat.com/2570988 
│                       │      │                  ├ [6] : https://bugzilla.redhat.com/2571133 
│                       │      │                  ├ [7] : https://bugzilla.redhat.com/2574243 
│                       │      │                  ├ [8] : https://bugzilla.redhat.com/2574244 
│                       │      │                  ├ [9] : https://bugzilla.redhat.com/2574245 
│                       │      │                  ├ [10]: https://bugzilla.redhat.com/2575874 
│                       │      │                  ├ [11]: https://bugzilla.redhat.com/2576155 
│                       │      │                  ├ [12]: https://bugzilla.redhat.com/2576156 
│                       │      │                  ├ [13]: https://bugzilla.redhat.com/2577810 
│                       │      │                  ├ [14]: https://bugzilla.redhat.com/2583159 
│                       │      │                  ├ [15]: https://bugzilla.redhat.com/show_bug.cgi?id=2570341 
│                       │      │                  ├ [16]: https://bugzilla.redhat.com/show_bug.cgi?id=2570545 
│                       │      │                  ├ [17]: https://bugzilla.redhat.com/show_bug.cgi?id=2570663 
│                       │      │                  ├ [18]: https://bugzilla.redhat.com/show_bug.cgi?id=2570988 
│                       │      │                  ├ [19]: https://bugzilla.redhat.com/show_bug.cgi?id=2571133 
│                       │      │                  ├ [20]: https://bugzilla.redhat.com/show_bug.cgi?id=2574243 
│                       │      │                  ├ [21]: https://bugzilla.redhat.com/show_bug.cgi?id=2574244 
│                       │      │                  ├ [22]: https://bugzilla.redhat.com/show_bug.cgi?id=2574245 
│                       │      │                  ├ [23]: https://bugzilla.redhat.com/show_bug.cgi?id=2575874 
│                       │      │                  ├ [24]: https://bugzilla.redhat.com/show_bug.cgi?id=2576155 
│                       │      │                  ├ [25]: https://bugzilla.redhat.com/show_bug.cgi?id=2576156 
│                       │      │                  ├ [26]: https://bugzilla.redhat.com/show_bug.cgi?id=2577810 
│                       │      │                  ├ [27]: https://bugzilla.redhat.com/show_bug.cgi?id=2583159 
│                       │      │                  ├ [28]: https://creativecommons.org/licenses/by/4.0/ 
│                       │      │                  ├ [29]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107493 
│                       │      │                  ├ [30]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107494 
│                       │      │                  ├ [31]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-107496 
│                       │      │                  ├ [32]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-121482 
│                       │      │                  ├ [33]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-124709 
│                       │      │                  ├ [34]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-35190 
│                       │      │                  ├ [35]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84785 
│                       │      │                  ├ [36]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-84786 
│                       │      │                  ├ [37]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88822 
│                       │      │                  ├ [38]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-88823 
│                       │      │                  ├ [39]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95690 
│                       │      │                  ├ [40]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95691 
│                       │      │                  ├ [41]: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-20
│                       │      │                  │       26-95692 
│                       │      │                  ├ [42]: https://errata.almalinux.org/10/ALSA-2026-111468.html 
│                       │      │                  ├ [43]: https://errata.rockylinux.org/RLSA-2026:111468 
│                       │      │                  ├ [44]: https://github.com/advisories/GHSA-mwpv-32cf-mj9v 
│                       │      │                  ├ [45]: https://github.com/openssl/openssl/commit/159e1de0c44
│                       │      │                  │       8d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [46]: https://github.com/openssl/openssl/commit/2f5fc833ff9
│                       │      │                  │       b5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [47]: https://github.com/openssl/openssl/commit/6747b1a2788
│                       │      │                  │       16dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [48]: https://issues.redhat.com/browse/RHEL-289828 
│                       │      │                  ├ [49]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [50]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ├ [51]: https://ubuntu.com/security/notices/USN-9466-1 
│                       │      │                  ╰ [52]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [38] ╭ VulnerabilityID : CVE-2026-140044 
│                       │      ├ PkgID           : ssl_client@1.37.0-r31 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&dist
│                       │      │                  │       ro=3.24.4 
│                       │      │                  ╰ UID : e7a04ba8086a4e40 
│                       │      ├ InstalledVersion: 1.37.0-r31 
│                       │      ├ FixedVersion    : 1.37.0-r32 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                       │      │                  │         8eb15540f09e75ef7be5 
│                       │      │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                       │      │                            57616245c4de25b5d055 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-140044 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:c395a4b7f2d763709c8a7e12af14de7eef4df6310645b0f627965
│                       │      │                   6c9dc34e758 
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
│                       │      ╰ LastModifiedDate: 2026-12-01T22:17:59.123Z 
│                       ╰ [39] ╭ VulnerabilityID : CVE-2026-4738 
│                              ├ PkgID           : zlib@1.3.2-r1 
│                              ├ PkgName         : zlib 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                              │                  ╰ UID : a36f4f741c6a4024 
│                              ├ InstalledVersion: 1.3.2-r1 
│                              ├ FixedVersion    : 1.4-r0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:6bed010d6cbd7f1947d9b763935224a57082f501f404
│                              │                  │         8eb15540f09e75ef7be5 
│                              │                  ╰ DiffID: sha256:eca5cd33cb7592a26bdb28d37dc6871b7fa4f0ed18e4
│                              │                            57616245c4de25b5d055 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:c95c0150c676ff006d423db7896a56ad647800164091ca5aeb15e
│                              │                   f0105c2bab4 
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
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
