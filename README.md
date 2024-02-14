# Reference

- https://github.com/rust-secure-code/cargo-auditable

# Usage


```
cargo install cargo-auditable cargo-audit

cargo auditable build --release
```

Then, use the binary at `./target/release/hello-rust` for library scan.

At 2024-02-14, `vuls scan` and `vuls report` outputs the following vulns:

```
+---------------------|------|--------|-----|-----------|---------|-------------+
|       CVE-ID        | CVSS | ATTACK | POC |   ALERT   |  FIXED  |  PACKAGES   |
+---------------------|------|--------|-----|-----------|---------|-------------+
| CVE-2018-20991      | 10.0 |  AV:N  |     |           |   fixed | smallvec    |
+---------------------|------|--------|-----|-----------|---------|-------------+
| CVE-2018-25023      |  8.9 |  AV:N  | POC |           |   fixed | smallvec    |
+---------------------|------|--------|-----|-----------|---------|-------------+
| GHSA-66p5-j55p-32r9 |  6.9 |        |     |           |   fixed | smallvec    |
+---------------------|------|--------|-----|-----------|---------|-------------+
| GHSA-v363-rrf2-5fmj |  3.9 |        |     |           |   fixed | ferris-says |
+---------------------|------|--------|-----|-----------|---------|-------------+
```

