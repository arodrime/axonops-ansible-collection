# Air-gapped all-in-one AxonOps server

One playbook installs OpenSearch, axon-server, axon-dash and axon-reporting on a
single Debian 13 host that has no internet access. Every package is copied from
`files/` on the control node; the host downloads nothing.

- OpenSearch: single node, bound to `127.0.0.1:9200`, TLS with self-signed
  certificates generated on the control node.
- axon-server: reaches OpenSearch at `https://127.0.0.1:9200` as `admin`.
- axon-dash: listens on port 3000; axon-reporting runs next to it.

No Cassandra: axon-server keeps its data in OpenSearch.

## Control node requirements

- Ansible with the `axonops.axonops` collection and the collections it uses:
  `ansible.posix`, `community.crypto` and `community.general` (all included in
  the `ansible` package; with `ansible-core` alone, install them too).
- Java 11 or later, used to generate the OpenSearch certificates
  (`java -version`). Without Java, use the JDK shipped in the OpenSearch bundle:

  ```sh
  tar -xzf files/opensearch-3.9.0-linux-x64.tar.gz -C files --strip-components=1 opensearch-3.9.0/jdk
  ```

  and uncomment `opensearch_tlstool_java_home` in `group_vars/all/main.yml`.
  This JDK is built for Linux x86_64, like the bundle.

## Setup

1. Put the files listed in [files/README.md](files/README.md) in `files/`.
2. Edit `hosts.yml`: address, ssh user, port and key of the host.
3. Fill in `group_vars/all/secrets.yml`, then encrypt it:
   `ansible-vault encrypt group_vars/all/secrets.yml`.
4. Check `group_vars/all/main.yml` (organisation name, OpenSearch heap).

## Run

```sh
ansible-playbook -i hosts.yml axonops.yml --ask-vault-pass --check --diff
ansible-playbook -i hosts.yml axonops.yml --ask-vault-pass
```

On a new host the check run validates the inventory, the vault, the files and
sudo, then stops in the OpenSearch role (at `Enable disable-thp service`): a
check run creates nothing, so later tasks have nothing to work on. On an
installed host it runs to the end and shows what would change, until the next
reboot empties `/tmp` (see below). A second real run changes nothing.

## Checks on the host

```sh
systemctl status opensearch axon-server axon-dash axon-reporting
curl -sk -u admin:'<password>' https://127.0.0.1:9200/_cluster/health?pretty
curl -sI http://127.0.0.1:3000
```

The cluster health is `green` (or `yellow` once axon-server has created its
indices on this single node). The dashboard is at `http://<host>:3000`.

The `.deb` files are copied to `/tmp` on the host (a RAM tmpfs on Debian 13,
emptied at reboot), so the first run after a reboot copies them again and
reports changes there; the packages themselves are not reinstalled. Likewise
the OpenSearch bundle kept in `/var/tmp` is removed by systemd after 30 days
unused, and the next run then copies it again.
