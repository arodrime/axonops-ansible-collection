# Files to put here

Download these on a machine with internet access, then copy them to this
directory on the control node (the bastion). The playbook finds them by name and
takes the versions from the file names; keep one version of each.

| File | Download from |
|------|---------------|
| `opensearch-3.9.0-linux-x64.tar.gz` | https://artifacts.opensearch.org/releases/bundle/opensearch/3.9.0/opensearch-3.9.0-linux-x64.tar.gz |
| `opensearch-3.9.0-linux-x64.tar.gz.sha512` | https://artifacts.opensearch.org/releases/bundle/opensearch/3.9.0/opensearch-3.9.0-linux-x64.tar.gz.sha512 |
| `search-guard-tlstool-1.5.tar.gz` | https://repo1.maven.org/maven2/com/floragunn/search-guard-tlstool/1.5/search-guard-tlstool-1.5.tar.gz |
| `axon-server_<version>_amd64_<id>.deb` | https://packages.axonops.com/apt/pool/axonops-apt/ (see below) |
| `axon-dash_<version>_amd64_<id>.deb` | same |
| `axon-reporting_<version>_amd64_<id>.deb` | same |
| `deps/libfuse2t64_2.9.9-9_amd64.deb` | https://deb.debian.org/debian/pool/main/f/fuse/libfuse2t64_2.9.9-9_amd64.deb (needed by axon-dash on Debian 13) |

The AxonOps package names carry an id, so take the exact names from the
repository index. For the latest versions:

```sh
curl -s https://packages.axonops.com/apt/dists/axonops-apt/main/binary-amd64/Packages \
  | awk '/^Package:/{p=$2} /^Filename:/ && p ~ /^axon-(server|dash|reporting)$/ {print $2}' \
  | sort -V | awk -F/ '{split($NF,a,"_"); last[a[1]]=$0} END{for(k in last) print "https://packages.axonops.com/apt/" last[k]}'
```

Tested with axon-server 2.0.40, axon-dash 2.0.40, axon-reporting 1.0.6 and
OpenSearch 3.9.0:

```
https://packages.axonops.com/apt/pool/axonops-apt/axon-server_2.0.40_amd64_18125836d5ede858c835acd11e6b86b0.deb
https://packages.axonops.com/apt/pool/axonops-apt/axon-dash_2.0.40_amd64_c9c73c6f818a3c706ccc85a5bb60fca2.deb
https://packages.axonops.com/apt/pool/axonops-apt/axon-reporting_1.0.6_amd64_03eeaead92eee96a310f5c1c0794d831.deb
```

`axon-reporting` also needs `ca-certificates` and `tzdata`, and Ansible needs
`python3-apt` on the host; all three are on a standard Debian install. Check with
`dpkg -l ca-certificates tzdata python3-apt` on the host; when one is missing,
install it from the Debian mirror, or put its `.deb` in `deps/` (ca-certificates
and tzdata only: python3-apt is needed to install from `deps/`).
