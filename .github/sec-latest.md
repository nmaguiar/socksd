```yaml
╭ [0] ╭ Target         : nmaguiar/socksd:latest (alpine 3.24.4) 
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
│                       │      ├ Layer            ╭ Digest: sha256:1d38e2efa4c15953c314236bb63f0202ff2cba4d9c2f
│                       │      │                  │         b12a38f23cb1c3680a84 
│                       │      │                  ╰ DiffID: sha256:b734bf6f3c38b8eb54022b3a27269c98ed62b063fe61
│                       │      │                            e4a8cd078d20e9dc33a4 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:0ba67a363fc616f263d564535b414dbfda330c138d0860a561a5e
│                       │      │                   3c18a70d856 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-140044 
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
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:3c96f2c6e06b7dfb26a71deeae1b8273dbcc4ddcba976f04fd2ef
│                       │      │                   35ec022fb70 
│                       │      ╰ Severity        : UNKNOWN 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-124709 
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
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f
│                       │      │                  │      158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037
│                       │      │                  │      e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a33280
│                       │      │                  │      46741479482c51cec815839e1b05 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2026-107496 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/36e15b618dec
│                       │      │                  │      dff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/a0051cfe699b
│                       │      │                  │      f5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a8531368ddb1
│                       │      │                  │      f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-95691 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/dd90ceb99a3c
│                       │      │                  │      2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ec9d4de9d039
│                       │      │                  │      89b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f6244675833e
│                       │      │                  │      097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-95692 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/257a3427aa0e
│                       │      │                  │      f8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/510872388f5d
│                       │      │                  │      145cf870868b3d288a23822cb776 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/70a47ac78b6f
│                       │      │                  │      3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-107493 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec5
│                       │      │                  │      58e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c06
│                       │      │                  │      0755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d
│                       │      │                  │      40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2026-88822 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/1a73dc590cba
│                       │      │                  │      d62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/7b4f5344aa04
│                       │      │                  │      01e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/911eee8eb755
│                       │      │                  │      0b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-88823 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/159e1de0c448
│                       │      │                  │      d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/2f5fc833ff9b
│                       │      │                  │      5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/6747b1a27881
│                       │      │                  │      6dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-124709 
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
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f
│                       │      │                  │      158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037
│                       │      │                  │      e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a33280
│                       │      │                  │      46741479482c51cec815839e1b05 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-107496 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/36e15b618dec
│                       │      │                  │      dff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/a0051cfe699b
│                       │      │                  │      f5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a8531368ddb1
│                       │      │                  │      f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [11] ╭ VulnerabilityID : CVE-2026-95691 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/dd90ceb99a3c
│                       │      │                  │      2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ec9d4de9d039
│                       │      │                  │      89b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f6244675833e
│                       │      │                  │      097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [12] ╭ VulnerabilityID : CVE-2026-95692 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/257a3427aa0e
│                       │      │                  │      f8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/510872388f5d
│                       │      │                  │      145cf870868b3d288a23822cb776 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/70a47ac78b6f
│                       │      │                  │      3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [13] ╭ VulnerabilityID : CVE-2026-107493 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec5
│                       │      │                  │      58e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c06
│                       │      │                  │      0755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d
│                       │      │                  │      40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [14] ╭ VulnerabilityID : CVE-2026-88822 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/1a73dc590cba
│                       │      │                  │      d62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/7b4f5344aa04
│                       │      │                  │      01e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/911eee8eb755
│                       │      │                  │      0b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [15] ╭ VulnerabilityID : CVE-2026-88823 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/159e1de0c448
│                       │      │                  │      d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/2f5fc833ff9b
│                       │      │                  │      5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/6747b1a27881
│                       │      │                  │      6dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [16] ╭ VulnerabilityID : CVE-2026-124709 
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
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f
│                       │      │                  │      158fbb13bfbd572a33dbdbf290d2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037
│                       │      │                  │      e7994a6d86c7e862d71ad59c52c7 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a33280
│                       │      │                  │      46741479482c51cec815839e1b05 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [17] ╭ VulnerabilityID : CVE-2026-107496 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.9 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107496 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/36e15b618dec
│                       │      │                  │      dff1b116eead6747718e6e729ad2 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/a0051cfe699b
│                       │      │                  │      f5a047bc1c4faef65f80f7987366 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/a8531368ddb1
│                       │      │                  │      f86d2a2782a8b693926bb67b59e7 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107496 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107496 
│                       │      ├ PublishedDate   : 2026-11-10T19:18:02.583Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:24.6Z 
│                       ├ [18] ╭ VulnerabilityID : CVE-2026-95691 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95691 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/dd90ceb99a3c
│                       │      │                  │      2ddba336bb4a00be9ebabd84c2a1 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/ec9d4de9d039
│                       │      │                  │      89b29db5a3d7efdb4c285deaf386 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/f6244675833e
│                       │      │                  │      097c2429a40d1b206d95385bd42f 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95691 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95691 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.377Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:19.43Z 
│                       ├ [19] ╭ VulnerabilityID : CVE-2026-95692 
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
│                       │      ├ VendorSeverity   ╭ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 4.8 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-95692 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/257a3427aa0e
│                       │      │                  │      f8d9dd2ef5b3e2d1c021a221b116 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/510872388f5d
│                       │      │                  │      145cf870868b3d288a23822cb776 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/70a47ac78b6f
│                       │      │                  │      3be1b22fb1551bd0bfcff4f29613 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-95692 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-95692 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:39.53Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T19:17:54.88Z 
│                       ├ [20] ╭ VulnerabilityID : CVE-2026-107493 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:L 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec5
│                       │      │                  │      58e1808f59d35a8d79e541c4e7d7 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c06
│                       │      │                  │      0755b5494a6870922b7c6cdd7dd8 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d
│                       │      │                  │      40b1bf83334e4a2ec9daf5943a3d 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │      ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │      ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [21] ╭ VulnerabilityID : CVE-2026-88822 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88822 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/1a73dc590cba
│                       │      │                  │      d62d6f0329ea4779eadaa8d8fd75 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/7b4f5344aa04
│                       │      │                  │      01e7b777640050b5257ed2a70e88 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/911eee8eb755
│                       │      │                  │      0b95a206f1ad8cbdb986098982f3 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88822 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88822 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.623Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.693Z 
│                       ├ [22] ╭ VulnerabilityID : CVE-2026-88823 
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
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 3.7 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-88823 
│                       │      │                  ├ [1]: https://github.com/openssl/openssl/commit/159e1de0c448
│                       │      │                  │      d7b9f09ad768c8e141def4aa1eb4 
│                       │      │                  ├ [2]: https://github.com/openssl/openssl/commit/2f5fc833ff9b
│                       │      │                  │      5bfe00b32f8b5c74f73c5773c682 
│                       │      │                  ├ [3]: https://github.com/openssl/openssl/commit/6747b1a27881
│                       │      │                  │      6dd7db46438040a70b0b5e5e0a90 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-88823 
│                       │      │                  ├ [5]: https://openssl-library.org/news/secadv/20261110.txt 
│                       │      │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-88823 
│                       │      ├ PublishedDate   : 2026-11-10T19:21:34.847Z 
│                       │      ╰ LastModifiedDate: 2026-11-16T20:19:17.89Z 
│                       ├ [23] ╭ VulnerabilityID : CVE-2026-140044 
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
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:98165f762f82ec6e2873aa7c46949b8c6749ebead7cabd7f4201d
│                       │      │                   fb7ddc951e5 
│                       │      ╰ Severity        : UNKNOWN 
│                       ╰ [24] ╭ VulnerabilityID : CVE-2026-4738 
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
│                              │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                              ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                              ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
