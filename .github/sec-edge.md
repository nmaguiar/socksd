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
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:9d15b45f48518abaca72be1a8d931271d08a049f74a13edc2360cb
│                       │     │                   0d9cb6e417 
│                       │     ╰ Severity        : UNKNOWN 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │     ├ PkgName         : busybox-binsh 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&di
│                       │     │                  │       stro=3.24.4 
│                       │     │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:bc084906fb3ef8b618b180e47c43536ae10d207d9d53641c50c23f
│                       │     │                   9ffb78cbb8 
│                       │     ╰ Severity        : UNKNOWN 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │     ├ PkgName         : libcrypto3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro=
│                       │     │                  │       3.24.4 
│                       │     │                  ╰ UID : 42d36a5505a16919 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:8add184d8d9bbd72c7b57fd3b22595165efe76af494d6e44dd0ec7
│                       │     │                   1cb5b211d3 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-401 
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f1
│                       │     │                  │      58fbb13bfbd572a33dbdbf290d2 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037e
│                       │     │                  │      7994a6d86c7e862d71ad59c52c7 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a332804
│                       │     │                  │      6741479482c51cec815839e1b05 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [3] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │     ├ PkgName         : libcrypto3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro=
│                       │     │                  │       3.24.4 
│                       │     │                  ╰ UID : 42d36a5505a16919 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:bc1653ad472998553e70a4c81ebbccac4817ab28b59235e37e5315
│                       │     │                   b1ecb2f92f 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs           ─ [0]: CWE-416 
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec55
│                       │     │                  │      8e1808f59d35a8d79e541c4e7d7 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c060
│                       │     │                  │      755b5494a6870922b7c6cdd7dd8 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d4
│                       │     │                  │      0b1bf83334e4a2ec9daf5943a3d 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [4] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : libssl3@3.5.9-r1 
│                       │     ├ PkgName         : libssl3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : acfa3e6ea87fad24 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:7e00a63772c0a4fa84ed1fce2e214e13b78a51eeb61023d4736c74
│                       │     │                   bd90a83b36 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-401 
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f1
│                       │     │                  │      58fbb13bfbd572a33dbdbf290d2 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037e
│                       │     │                  │      7994a6d86c7e862d71ad59c52c7 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a332804
│                       │     │                  │      6741479482c51cec815839e1b05 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [5] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : libssl3@3.5.9-r1 
│                       │     ├ PkgName         : libssl3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : acfa3e6ea87fad24 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:92be1db343477623616aca7aeb2aff7ba8c22be360a5cf55b79ed8
│                       │     │                   e618021860 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs           ─ [0]: CWE-416 
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec55
│                       │     │                  │      8e1808f59d35a8d79e541c4e7d7 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c060
│                       │     │                  │      755b5494a6870922b7c6cdd7dd8 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d4
│                       │     │                  │      0b1bf83334e4a2ec9daf5943a3d 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [6] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : openssl@3.5.9-r1 
│                       │     ├ PkgName         : openssl 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : e6d7a6210cf41dfc 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:bc9e6634ccc5e4b5f217de2335f5219a0f6f9d6309ac947def0371
│                       │     │                   ef7f84aa67 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-401 
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f1
│                       │     │                  │      58fbb13bfbd572a33dbdbf290d2 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037e
│                       │     │                  │      7994a6d86c7e862d71ad59c52c7 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a332804
│                       │     │                  │      6741479482c51cec815839e1b05 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [7] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : openssl@3.5.9-r1 
│                       │     ├ PkgName         : openssl 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : e6d7a6210cf41dfc 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:bf427d8257609b1c12b82bd25548194538f81784b1e9adf8ac88ed
│                       │     │                   9871c3f6e5 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs           ─ [0]: CWE-416 
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec55
│                       │     │                  │      8e1808f59d35a8d79e541c4e7d7 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c060
│                       │     │                  │      755b5494a6870922b7c6cdd7dd8 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d4
│                       │     │                  │      0b1bf83334e4a2ec9daf5943a3d 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [8] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : ssl_client@1.37.0-r31 
│                       │     ├ PkgName         : ssl_client 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&distr
│                       │     │                  │       o=3.24.4 
│                       │     │                  ╰ UID : 6f442197b414e09b 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                       │     │                  │         9cc0d84f26bced3b7ad 
│                       │     │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                       │     │                            a7281a1a70d62f8008c 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:9df6695933d2fb5d15ab019139187e31696f6c1949415af16dcf67
│                       │     │                   850c3454f3 
│                       │     ╰ Severity        : UNKNOWN 
│                       ╰ [9] ╭ VulnerabilityID : CVE-2026-4738 
│                             ├ PkgID           : zlib@1.3.2-r1 
│                             ├ PkgName         : zlib 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                             │                  ╰ UID : a36f4f741c6a4024 
│                             ├ InstalledVersion: 1.3.2-r1 
│                             ├ FixedVersion    : 1.4-r0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:dab5ada0ab76c8d97b2d44b98ec3b3f710650a1998285
│                             │                  │         9cc0d84f26bced3b7ad 
│                             │                  ╰ DiffID: sha256:f4e279698e0c2e0c4646b74459af53a25e45f386f484f
│                             │                            a7281a1a70d62f8008c 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:19ece2497f757c85d85a2101face0ff47f9a95e4d18a01e4b7b65f
│                             │                   0d48046536 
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
│                             │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                             ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                             ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
