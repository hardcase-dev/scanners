# scanners

Compressed copies of open-source scanners that HardCase's `hardcase setup` can install. Nothing else is here: no HardCase code.

Each release is one upstream version, tagged `<tool>-v<version>`. It holds:

- each upstream program, gzip-compressed with no name or time in it;
- the tool's own `LICENSE`;
- for opengrep (LGPL-2.1), the matching source code for that version.

| Tool | Upstream | License |
|---|---|---|
| osv-scanner | https://github.com/google/osv-scanner | Apache-2.0 |
| opengrep | https://github.com/opengrep/opengrep | LGPL-2.1 |

## These are the upstream files

Unpacked, each copy is byte for byte the file from the tool's own GitHub release. `hardcase setup` checks that: it installs a copy only if it unpacks to the exact size and SHA-256 recorded for the upstream file. Otherwise it downloads the upstream file instead.

You can check one yourself. Unpack it, then compare its SHA-256 with the digest GitHub shows for the same file on the upstream release page:

```
gunzip -k osv-scanner_linux_amd64.gz
sha256sum osv-scanner_linux_amd64
```

These copies are not endorsed by, or affiliated with, the upstream projects. Report a problem with a copy to HardCase, and a problem with a tool to that tool's project.
