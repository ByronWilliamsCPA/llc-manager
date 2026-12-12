---
title: "Known Vulnerabilities"
schema_type: common
status: published
owner: core-maintainer
purpose: "Log of accepted unfixed CVEs with 60-day reassessment commitment per global CLAUDE.md policy."
tags:
  - security
  - compliance
---

Every `pip-audit` or `safety` finding that cannot be immediately resolved must
be recorded here with a mandatory 60-day reassessment. Each entry tracks both
the original `Introduced` date (when the risk was first accepted) and
`Last reassessed` (when the acceptance rationale was most recently reviewed);
`Reassess by` is always within 60 days of `Last reassessed`. The OpenSSF
release gate blocks releases for any entry whose `Last reassessed` date is
older than 60 days (see global `~/.claude/CLAUDE.md` section on unfixed CVEs).

## Format

```markdown
### CVE-ID - Package (reassessment date YYYY-MM-DD)

| Field | Value |
|-------|-------|
| **CVE** | CVE-YYYY-NNNNN |
| **Package** | package-name<=version |
| **Severity** | Low / Medium / High / Critical (CVSS X.X) |
| **Status** | Accepted risk |
| **Introduced** | YYYY-MM-DD |
| **Last reassessed** | YYYY-MM-DD |
| **Reassess by** | YYYY-MM-DD (within 60 days of Last reassessed) |

**Description**: what the vulnerability is.

**Rationale for accepting**: why this is safe in our context (platform, usage pattern, transitive-only, etc).

**Mitigation in place**: compensating controls, if any.

**Resolution path**: what will unblock a fix (upstream patch, removal of transitive dep, etc).

**Tracking**: link to issue or PR.
```

---

## Active Entries

Reassessed 2026-12-12 (all entries below). The reassessment used Trivy 0.70.0
(vulnerability DB downloaded 2026-12-12), the Debian security tracker JSON
(`security-tracker.debian.org/tracker/data/json`, 2026-12-12) and the layer
contents of the candidate base image
`ghcr.io/byronwilliamscpa/dhi-python@sha256:7b81aa86...` (tag `3.12-debian13`,
built 2026-11-29, Python 3.12.16). That digest replaces the previous pin in the
`Dockerfile` in the same change. Retired entries moved to the Archive section.

### CVE-2025-69720 - ncurses base image packages (reassess by 2027-02-10)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2025-69720 |
| **Package** | libncursesw6, libtinfo6, ncurses-base, ncurses-bin 6.5+20250216-2+deb13u0+dhi5 (Debian 13 packages in the hardened Python base image) |
| **Severity** | High |
| **Status** | Accepted risk (no fix available) |
| **Introduced** | 2026-04-29 |
| **Last reassessed** | 2026-12-12 |
| **Reassess by** | 2027-02-10 (within 60 days of Last reassessed) |

**Description**: Buffer overflow vulnerability in ncurses that may lead to arbitrary code
execution or denial of service.

**Rationale for accepting**: These packages ship in the hardened Python base image and
Debian 13 has not released a patched version. The ncurses libraries are used for
terminal handling; our FastAPI application does not expose ncurses functionality to any
network-accessible code path. Exploitability requires local access or a code path that
uses ncurses terminal APIs, neither of which is present in the runtime container.

**Mitigation in place**:

- Container runs as non-root user (UID 65532).
- No terminal emulation in the runtime code path.
- `.trivyignore.yaml` entry prevents CI failure until Debian releases a patch.

**Resolution path**: upgrade the base image when Debian 13 releases a patched ncurses
package. Monitor the Debian security tracker and re-run `trivy image` at each
reassessment.

**Reassessment 2026-12-12**: Still unfixed. The Debian security tracker lists
`ncurses` CVE-2025-69720 as `open` in trixie (fixed only in sid, 6.6+20251231-1).
Trivy 0.70.0 against the newest `3.12-debian13` digest (ncurses
6.5+20250216-2+deb13u0+dhi5) still reports it against the four packages with no
fixed version, so the acceptance stands.

**Tracking**: Debian security tracker; no trixie patch available as of 2026-12-12.

---

### CVE-2026-76642 and three more - libuuid1 base image package (reassess by 2027-02-10)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-76642, CVE-2026-78408, CVE-2026-78409, CVE-2026-78410 |
| **Package** | libuuid1 2.41.5-0+deb13u1+dhi3 (Debian 13 package, built from `util-linux`, in the hardened Python runtime base image) |
| **Severity** | High |
| **Status** | Accepted risk (no fix available) |
| **Introduced** | 2026-10-15 |
| **Last reassessed** | 2026-12-12 |
| **Reassess by** | 2027-02-10 (within 60 days of Last reassessed) |

**Description**: Flaws in `util-linux` programs: a failed external mount helper
that is still used, `nsenter --join-cgroup` leaking root, `X-mount.subdir`
handling with detached trees, and restricted bind mounts that are not pinned.
Trivy attributes them to `libuuid1` because the library is built from the
`util-linux` source package.

**Rationale for accepting**: No patched package exists. The vulnerable code
lives in `mount` and `nsenter`; the distroless runtime image ships only the
`libuuid` shared library. The container has no shell or package manager, so
no one can reach those programs from inside it.

**Mitigation in place**:

- The vulnerable programs are not present in the runtime image.
- The runtime image is distroless and runs as non-root UID 65532.
- `.trivyignore.yaml` entries keep the scheduled scan focused on new findings.

**Resolution path**: take the next base image digest that carries a fixed
`util-linux` and remove the `.trivyignore.yaml` entries in the same change.

**Reassessment 2026-12-12**: Still unfixed. The Debian security tracker lists all
four CVEs for `util-linux` as `open` in trixie (fixed only in sid, 2.42.3-1 and
2.42.4-1). The newest `3.12-debian13` digest still carries libuuid1
2.41.5-0+deb13u1+dhi3 and Trivy 0.70.0 reports all four with no fixed version.
A listing of that image's layers (4011 entries) found no `mount`, `nsenter`,
`umount`, `findmnt`, `su`, `sh` or `bash` binary and no setuid or setgid file,
so the rationale holds for the new digest.

**Tracking**: Debian security tracker; no fixed version in trixie as of
2026-12-12.

---

### CVE-2026-113351 and four more - libexpat1 base image package (reassess by 2027-02-10)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-113351, CVE-2026-115506, CVE-2026-117610, CVE-2026-118370, CVE-2026-137992 |
| **Package** | libexpat1 2.9.0-1~deb13u1+dhi3 (Debian 13 package in the pinned hardened Python runtime base image) |
| **Severity** | High |
| **Status** | Accepted risk (no fix available) |
| **Introduced** | 2026-11-04 (CVE-2026-137992 first reported by the 2026-12-09 CI scan) |
| **Last reassessed** | 2026-12-12 |
| **Reassess by** | 2027-02-10 (within 60 days of Last reassessed) |

**Description**: Five Expat denial-of-service flaws: improper memory tracking
in `XML_ParserReset`, delayed entity amplification detection, a NULL pointer
dereference in external entity parsing, an integer overflow during XML
attribute parsing, and (CVE-2026-137992) duplicate XML attribute declarations.
All are triggered by parsing attacker-supplied XML. This entry replaces the
separate "first batch" entry (CVE-2026-66046 and four more), which was resolved
on 2026-12-12 (see the Archive).

**Rationale for accepting**: The Debian security tracker lists all five as
`open` in trixie; there is no fixed version. `libexpat1` is required by the
interpreter's `pyexpat` module and cannot be removed from the image. The
application parses no XML: `src/` contains no XML parsing code, the API
exchanges JSON and HTML fragments over HTTP, and the runtime image installs
only the `api` extra (no spreadsheet or XML libraries).

**Mitigation in place**:

- No application code path passes untrusted input to an XML parser.
- The runtime image is distroless (no shell, no package manager) and runs as
  non-root UID 65532.
- `.trivyignore.yaml` entries keep the scheduled scan focused on new findings.

**Resolution path**: take the next base image digest that carries a fixed
expat (or a Debian trixie security update reaching it) and remove the
`.trivyignore.yaml` entries in the same change.

**Reassessment 2026-12-12**: Still unfixed. The Debian security tracker shows
CVE-2026-113351, CVE-2026-115506, CVE-2026-117610 and CVE-2026-118370 as `open`
in trixie (fixed in sid 2.10.0-1), and CVE-2026-137992 as `open` with no fix in
any suite. Moving the base image to 2.9.0-1~deb13u1+dhi3 does not clear them;
Trivy 0.70.0 still reports all five as `affected`. CVE-2026-137992 was not
covered by any ignore entry, which is why the `Container Security Scan` job on
`main` failed on 2026-12-09.

**Tracking**: Debian security tracker; no fixed version in trixie as of
2026-12-12.

---

### CVE-2026-119373 and two more - libsqlite3-0 base image package (reassess by 2027-02-10)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-119373, CVE-2026-119374, CVE-2026-119379 |
| **Package** | libsqlite3-0 3.46.1-7+deb13u2+dhi4 (Debian 13 package in the pinned hardened Python runtime base image) |
| **Severity** | High |
| **Status** | Accepted risk (no fix available) |
| **Introduced** | 2026-11-04 |
| **Last reassessed** | 2026-12-12 |
| **Reassess by** | 2027-02-10 (within 60 days of Last reassessed) |

**Description**: SQLite flaws: a heap-based buffer overflow in FTS5 (denial of
service), arbitrary code execution via a corrupted FTS5 index, and arbitrary
code execution via crafted session changesets. Each requires SQLite to open or
process attacker-controlled database content. This entry is separate from the
earlier libsqlite3-0 entry (CVE-2026-11822 and CVE-2026-11824, archived).

**Rationale for accepting**: The Debian security tracker lists all three as
`open` in trixie; the fixes exist only in sid (3.54.1-1). `libsqlite3-0` is a
shared library shipped with the interpreter (for its `sqlite3` module). LLC
Manager persists all data in PostgreSQL: the database URLs in
`src/llc_manager/core/config.py` use `postgresql+asyncpg` and
`postgresql+psycopg`, and `src/` never imports `sqlite3`. No code path opens a
SQLite database, FTS5 index, or session changeset.

**Mitigation in place**:

- The application does not open or process SQLite data.
- The runtime image is distroless (no shell, no package manager) and runs as
  non-root UID 65532.
- `.trivyignore.yaml` entries keep the scheduled scan focused on new findings.

**Resolution path**: take the next base image digest that carries a fixed
SQLite (or a Debian trixie security update reaching it) and remove the
`.trivyignore.yaml` entries in the same change.

**Reassessment 2026-12-12**: Still unfixed. The newest `3.12-debian13` digest
carries libsqlite3-0 3.46.1-7+deb13u2+dhi4 and Trivy 0.70.0 reports all three
as `affected` with no fixed version. A search of `src/` on 2026-12-12 found no
`sqlite3` import or reference, so the rationale still holds.

**Tracking**: Debian security tracker; no fixed version in trixie as of
2026-12-12.

---

### CVE-2026-107494 and two more - openssl and libc6 base image packages, fix not yet mirrored (reassess by 2027-01-11)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-107494, CVE-2026-124709 (openssl), CVE-2026-136270 (glibc) |
| **Package** | libssl3t64, openssl, openssl-provider-legacy 3.5.9-1~deb13u1+dhi2; libc6 2.41-12+deb13u5+dhi1 (Debian 13 packages in the pinned hardened Python runtime base image) |
| **Severity** | High |
| **Status** | Accepted risk, temporary (fix exists in Debian, not yet in the mirrored base image) |
| **Introduced** | 2026-12-09 (first reported by the CI scan; CVE-2026-136270 by the 2026-12-12 scan) |
| **Last reassessed** | 2026-12-12 |
| **Reassess by** | 2027-01-11 (shortened from 60 days on purpose) |

**Description**: Two OpenSSL 3.5 denial-of-service flaws in QUIC handling
(unbounded frame queueing, stream-handling memory leak) and a glibc privilege
escalation in AT_SECURE (setuid) programs through the `OUTPUT_CHARSET`
environment variable.

**Rationale for accepting**: Debian trixie has fixed all three (openssl
3.5.10-1~deb13u1, glibc 2.41-12+deb13u6; Debian security tracker status
`resolved`), but the newest `ghcr.io/byronwilliamscpa/dhi-python:3.12-debian13`
digest (built 2026-11-29) still carries openssl 3.5.9 and glibc deb13u5, so the
fix cannot be taken in this repository. The OpenSSL flaws need a QUIC endpoint,
which the application does not run (HTTP over TLS through Python `ssl` only, no
QUIC). The glibc flaw needs a setuid or setgid program; a listing of the new
base image's layers found none, the image has no shell, and the container runs
as non-root UID 65532.

**Mitigation in place**:

- No QUIC listener or client in the application.
- No setuid or setgid files, shell, `mount` or `su` in the runtime image.
- Short expiry: the `.trivyignore.yaml` entries lapse on 2027-01-11 so the scan
  fails again if the mirror has not been refreshed.

**Resolution path**: refresh the `dhi-python` mirror in
`ByronWilliamsCPA/container-images` once the upstream hardened image carries
openssl 3.5.10-1~deb13u1 and glibc 2.41-12+deb13u6, bump both `Dockerfile` digests
and delete these three `.trivyignore.yaml` entries and this entry in the same
change. This is the only accepted entry in this file for which a Debian fix
already exists; it is not a standing acceptance.

**Tracking**: Debian security tracker (openssl, glibc); container-images mirror
refresh pending (owner action).

---

## Archive

### CVE-2026-66046 and four more - libexpat1 base image package, first batch (resolved 2026-12-12)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-66046, CVE-2026-76956, CVE-2026-76957, CVE-2026-77214, CVE-2026-93990 |
| **Package** | libexpat1 2.8.3-1~deb13u1+dhi4 (previous pinned runtime base image) |
| **Severity** | High |
| **Status** | Resolved (fixed in the base image) |
| **Introduced** | 2026-10-15 |
| **Last reassessed** | 2026-12-12 |
| **Resolved** | 2026-12-12 |

**Resolution**: The reassess-by date (2026-12-14) was due. Debian trixie fixed
all five in `2.9.0-1~deb13u1` (DSA-6566-1); the Debian security tracker lists
each as `resolved` at that version. The runtime base digest in the `Dockerfile`
moved from `sha256:e9faf1be...` (libexpat1 2.8.3, built 2026-10-03) to
`sha256:7b81aa86...` (`3.12-debian13`, built 2026-11-29, libexpat1
2.9.0-1~deb13u1+dhi3). Trivy 0.70.0 reports none of the five against the new
digest, and the five `.trivyignore.yaml` entries were removed in the same
change. Four later Expat CVEs and CVE-2026-137992 are still open and tracked in
the active libexpat1 entry.

**Evidence**:

- Trivy 0.70.0 (DB 2026-12-12) on `dhi-python@sha256:e9faf1be...`: five CVEs
  `fixed` in 2.9.0-1~deb13u1; on `dhi-python@sha256:7b81aa86...`: not reported.
- Debian security tracker, source package `expat`, release trixie: `resolved`,
  fixed version `2.9.0-1~deb13u1`.

---

### CVE-2026-85091 and one more - zlib1g base image package (resolved 2026-12-12)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-85091, CVE-2026-76844 |
| **Package** | zlib1g 1:1.3.dfsg+really1.3.1-1+dhi4 (previous pinned runtime base image) |
| **Severity** | High |
| **Status** | Resolved (fixed in Debian and in the new base image; no longer reported) |
| **Introduced** | 2026-11-04 |
| **Last reassessed** | 2026-12-12 |
| **Resolved** | 2026-12-12 |

**Resolution**: The Debian security tracker now lists CVE-2026-85091 for `zlib`
as `resolved` in trixie at `1:1.3.dfsg+really1.3.1-1+deb13u1`. The new base
digest (`sha256:7b81aa86...`) carries zlib1g
`1:1.3.dfsg+really1.3.1-1+deb13u1+dhi0`. Trivy 0.70.0 (DB 2026-12-12) reports no
finding against zlib1g in either the new or the previous digest. CVE-2026-76844
(a `webpack-dev-middleware` advisory that Trivy had attributed to `zlib1g`) is
not in the Debian tracker under any source package and is no longer reported, so
the mis-mapping was corrected upstream. Both `.trivyignore.yaml` entries were
removed.

**Evidence**:

- Trivy 0.70.0 (DB 2026-12-12) on both digests: no zlib1g findings.
- Debian security tracker, source package `zlib`, CVE-2026-85091 in trixie:
  `resolved`, fixed version `1:1.3.dfsg+really1.3.1-1+deb13u1`.

---

### CVE-2025-53000 - nbconvert (resolved 2026-12-12)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2025-53000 |
| **GHSA** | GHSA-xm59-rqc7-hhvf |
| **Package** | nbconvert<=7.16.6 (transitive dep of `jupyter`) |
| **Severity** | High (CVSS 8.5) |
| **Status** | Resolved (patched version locked) |
| **Introduced** | 2026-01-18 |
| **Last reassessed** | 2026-12-12 |
| **Resolved** | 2026-12-12 |

**Resolution**: The reassess-by date (2026-06-19) had passed without
reassessment. OSV lists the fix in nbconvert 7.17.0 and `uv.lock` pins
nbconvert 7.17.2, so the package is no longer affected. OSV-Scanner reports no
finding for it against the current lockfile.

**Evidence**: <https://api.osv.dev/v1/vulns/GHSA-xm59-rqc7-hhvf> (fixed 7.17.0).

---

### CVE-2026-3219 - pip (resolved 2026-12-12)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-3219 |
| **GHSA** | GHSA-58qw-9mgm-455v |
| **Package** | pip==26.0.1 |
| **Severity** | Medium |
| **Status** | Resolved (patched version locked) |
| **Introduced** | 2026-04-28 |
| **Last reassessed** | 2026-12-12 |
| **Resolved** | 2026-12-12 |

**Resolution**: The reassess-by date (2026-06-27) had passed without
reassessment. OSV lists the fix in pip 26.1; `uv.lock` pins pip 26.3 and the
base image ships `python3-pip` 26.3. OSV-Scanner reports no finding against
the current lockfile.

**Evidence**: <https://api.osv.dev/v1/vulns/GHSA-58qw-9mgm-455v> (fixed 26.1).

---

### PYSEC-2022-42969 - py (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **ID** | PYSEC-2022-42969 |
| **CVE** | CVE-2022-42969 |
| **GHSA** | GHSA-w596-4wvx-j9j6 |
| **Package** | py==1.11.0 (unmaintained; transitive dep of interrogate) |
| **Severity** | Medium |
| **Status** | Resolved (advisory withdrawn upstream) |
| **Introduced** | 2026-01-18 |
| **Last reassessed** | 2026-04-20 |
| **Resolved** | 2026-11-06 |

**Description**: ReDoS in `py.path.svnwc.SvnWCCommandPath` when processing
malicious SVN output. See <https://github.com/pytest-dev/py/issues/287>.

**Rationale for accepting (historical)**: We do not use Subversion anywhere in
the codebase or CI. The vulnerable code path is `py.path.svnwc.SvnWCCommandPath`,
which only executes when `py.path` is used to inspect an SVN working copy. Our
project uses git exclusively.

**Resolution**: Resolved 2026-11-06 because the advisories were withdrawn, not
because the package changed (`py==1.11.0` is still locked). OSV withdrew
PYSEC-2022-42969 on 2026-06-09 and GHSA-w596-4wvx-j9j6 on 2025-08-01. With the
advisories withdrawn, OSV-Scanner no longer matches this finding, so the
`CVE-2022-42969` ignore in `osv-scanner.toml` became an unused ignore, which
OSV-Scanner reports as an error (exit code 1). The ignore was removed and this
entry retired. The reassess-by date of 2026-06-19 had passed without
reassessment, which this retirement also closes out.

**Evidence**:

- <https://api.osv.dev/v1/vulns/PYSEC-2022-42969> (`withdrawn`: 2026-06-09)
- <https://api.osv.dev/v1/vulns/GHSA-w596-4wvx-j9j6> (`withdrawn`: 2025-08-01)

---

### CVE-2026-27135 - libnghttp2-14 base image package (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-27135 |
| **Package** | libnghttp2-14 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-04-29 |
| **Last reassessed** | 2026-04-29 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-27135 is reported: Debian trixie lists nghttp2 fixed in 1.64.0-1.1+deb13u1 (DSA-6266-1). The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-4878 - libcap2 base image package (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-4878 |
| **Package** | libcap2 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-05-07 |
| **Last reassessed** | 2026-05-07 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-4878 is reported: Debian trixie lists libcap2 fixed in 1:2.75-10+deb13u1. The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-29111 - systemd base image packages (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-29111 |
| **Package** | systemd (libsystemd0, libudev1) |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-04-29 |
| **Last reassessed** | 2026-04-29 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-29111 is reported: Debian trixie lists systemd fixed in 257.13-1~deb13u1. The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-5773 - libcurl SMB transfer (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-5773 |
| **Package** | curl, libcurl4t64 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-05-25 |
| **Last reassessed** | 2026-05-25 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-5773 is reported: Debian trixie lists curl fixed in 8.14.1-2+deb13u5; the hardened runtime image has no curl. The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-6276 - libcurl cookie leak (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-6276 |
| **Package** | curl, libcurl4t64 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-05-25 |
| **Last reassessed** | 2026-05-25 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-6276 is reported: Debian trixie lists curl fixed in 8.14.1-2+deb13u5; the hardened runtime image has no curl. The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-40356 - krb5 integer overflow DoS (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-40356 |
| **Package** | libgssapi-krb5-2 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-05-25 |
| **Last reassessed** | 2026-05-25 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-40356 is reported: Debian trixie lists krb5 fixed in 1.21.3-5+deb13u1 (DSA-6293-1). The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-7598 - libssh2 integer overflow (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-7598 |
| **Package** | libssh2-1t64 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-05-25 |
| **Last reassessed** | 2026-05-25 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-7598 is reported: Debian trixie lists libssh2 fixed in 1.11.1-1+deb13u1 (DSA-6365-1). The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-11822, CVE-2026-11824 - libsqlite3-0 base image package (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-11822, CVE-2026-11824 |
| **Package** | libsqlite3-0 |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-06-18 |
| **Last reassessed** | 2026-06-18 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-11822, CVE-2026-11824 is reported: the installed libsqlite3-0 3.46.1-7+deb13u2 is the Debian trixie version that carries the fix for both CVEs. The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### CVE-2026-48962 - perl-base IO::Compress (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-48962 |
| **Package** | perl-base (IO::Compress) |
| **Severity** | High |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-06-18 |
| **Last reassessed** | 2026-06-18 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-48962 is reported: the hardened runtime image has no perl-base package; Debian trixie lists libio-compress-perl fixed in 2.213-1+deb13u1. The
`.trivyignore.yaml` entry was removed when the ignore file was converted to the
YAML format with expiry dates.

---

### perl-base bundled Perl and Archive::Tar CVEs (resolved 2026-11-06)

| Field | Value |
|-------|-------|
| **CVE** | CVE-2026-42496, CVE-2026-8376, CVE-2026-42497, CVE-2026-9538 |
| **Package** | perl-base (Perl and Archive::Tar CVEs) |
| **Severity** | Critical (CVE-2026-42496, CVE-2026-8376), High (CVE-2026-42497, CVE-2026-9538) |
| **Status** | Resolved (no longer reported by Trivy) |
| **Introduced** | 2026-05-28 |
| **Last reassessed** | 2026-05-28 |
| **Resolved** | 2026-11-06 |

**Resolution**: The entry's reassess-by date had passed. On 2026-11-06 the image
built from `main` was scanned with Trivy 0.52.2 (vulnerability DB updated
2026-11-06) with no ignore file, and none of CVE-2026-42496, CVE-2026-8376, CVE-2026-42497, CVE-2026-9538 is reported. The hardened
runtime image has no perl-base package (checked with a full Trivy package
listing). Debian trixie lists perl fixed in 5.40.1-6+deb13u1 for CVE-2026-42496,
CVE-2026-8376 and CVE-2026-42497, and CVE-2026-9538 is not applicable without
Perl in the image. The `.trivyignore.yaml` entries were removed when the ignore
file was converted to the YAML format with expiry dates.
