# FTLS Server

A Rust server that accepts FTLS connections over TLS and relays TCP connections to destinations requested by the
client. The generated binary is named `server`; the reference SOCKS5 client is in the sibling `vpn-client`
repository and runs separately.

> [!WARNING]
> **This version is not ready to be exposed to the Internet or used in production with untrusted clients.** The server
> does not authenticate or authorize clients and allows them to request TCP connections to arbitrary destinations.
> In addition, the TLS handshake is awaited inside the accept loop, with no timeout or server-side connection limit.
> An untrusted client could use it as an open proxy or affect availability. Read [Security and production
> readiness](#security-and-production-readiness) before deploying it.

## Status and scope

The documented scope of this version is:

- **SOCKS transport:** accepts a destination request and relays TCP. Hostnames are resolved on the server, which
  currently selects an IPv4 address. The reference client implements unauthenticated SOCKS5 `CONNECT`; it does not
  implement `BIND` or `UDP ASSOCIATE`.
- **IP/TUN transport:** an experimental path exists in the server, but it should not be considered a complete IP VPN
  or production-ready. It depends on Linux (`/proc/sys/net/ipv4/ip_forward`), requires privileges to create a TUN
  device, and does not configure host routes, NAT, or firewall rules by itself.
- **Encryption:** TLS protects the client-to-server connection. It does not automatically encrypt traffic from the
  server to the destination; that protection depends on the application protocol in use (for example, HTTPS).
- **Interoperability:** the client and server use `ftls-lib` from Git. Keep both projects synchronized and validated
  when publishing a release.

No platform/architecture support matrix or minimum Rust version (`rust-version`) has been declared yet. The deployment
instructions in this document assume Linux and must be verified on the target operating system and architecture
before distributing a release.

## Requirements

- Stable Rust and Cargo with support for the Rust 2024 edition.
- `Cargo.lock` checked in alongside the release source; it contains the crate resolution and the Git revision of
  `ftls-lib`.
- OpenSSL, Python 3, and `curl` to run the local test.
- For production: a valid TLS certificate for the published DNS name, protected private-key storage, explicit network
  rules, and a way to supervise and restart the process.

## Build and validate

From the root of this repository:

```sh
cargo fmt --all -- --check
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
cargo build --locked --release
```

The executable is generated at `target/release/server` (or under the directory configured by `CARGO_TARGET_DIR`). Use
`--locked` in CI and releases so the build fails if the manifest and `Cargo.lock` do not match. Verify tests and builds
on every target platform; compiling on one machine does not certify other platforms.

Before publishing an artifact, record at least the source revision, the `ftls-lib` revision, the Rust version, the
build target, test results, the binary's SHA-256 hash, and a dependency inventory. Do not publish keys, private
certificates, or sensitive test data in the artifact or repository.

## Command-line options

The server requires the following three arguments:

| Option | Required | Description |
| --- | --- | --- |
| `--cert <PATH>` | Yes | Server certificate(s) in PEM format; include the chain required by clients. |
| `--key <PATH>` | Yes | PEM private key corresponding to the certificate. |
| `--server-addr <IP:PORT>` | Yes | Local address on which to open the TCP/TLS listener. |

Run `./target/release/server --help` to confirm the options supported by the built binary. These arguments have no
default values.

## Local end-to-end test

This test creates a temporary CA and server certificate, starts a local HTTP destination, routes the connection
through the FTLS server, and checks the response through the SOCKS5 proxy. **This is for development only**; it listens
only on loopback and is not a substitute for production configuration.

### 1. Create temporary files

```sh
mkdir -p /tmp/ftls-test/www
printf 'FTLS tunnel OK\n' > /tmp/ftls-test/www/index.html

openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
  -keyout /tmp/ftls-test/ca-key.pem \
  -out /tmp/ftls-test/ca.pem \
  -subj '/CN=ftls-test-ca' \
  -addext 'basicConstraints=critical,CA:TRUE' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'

openssl req -new -newkey rsa:2048 -nodes \
  -keyout /tmp/ftls-test/server-key.pem \
  -out /tmp/ftls-test/server.csr \
  -subj '/CN=localhost' \
  -addext 'basicConstraints=critical,CA:FALSE' \
  -addext 'keyUsage=critical,digitalSignature,keyEncipherment' \
  -addext 'extendedKeyUsage=serverAuth' \
  -addext 'subjectAltName=DNS:localhost'

openssl x509 -req -in /tmp/ftls-test/server.csr \
  -CA /tmp/ftls-test/ca.pem -CAkey /tmp/ftls-test/ca-key.pem \
  -CAcreateserial -out /tmp/ftls-test/server-cert.pem \
  -days 1 -sha256 -copy_extensions copy
```

### 2. Start a test HTTP destination

In one terminal:

```sh
python3 -m http.server 18080 --bind 127.0.0.1 --directory /tmp/ftls-test/www
```

### 3. Start the FTLS server

From this repository, in another terminal:

```sh
RUST_LOG=info cargo run -- --cert /tmp/ftls-test/server-cert.pem \
  --key /tmp/ftls-test/server-key.pem \
  --server-addr 127.0.0.1:18443
```

### 4. Start the SOCKS5 client

From the `vpn-client` repository, in another terminal:

```sh
RUST_LOG=info cargo run -- --server-domain localhost --server-port 18443 \
  --server-cert /tmp/ftls-test/ca.pem --bind 127.0.0.1 --port 11080
```

The client's `--server-cert` option takes a PEM file containing trusted CAs. When specified, it **replaces** the
built-in public root list; it is not combined with it.

### 5. Verify the tunnel

In a fourth terminal:

```sh
curl --fail --show-error --verbose --max-time 10 \
  --socks5 127.0.0.1:11080 http://127.0.0.1:18080/
```

The expected result includes `HTTP/1.0 200 OK` and the body `FTLS tunnel OK`. Stop all four processes when finished.
If the test fails, confirm that the processes are running, the ports are not already in use, and the certificate
includes `DNS:localhost` and is signed by the CA provided to the client.

## Linux deployment reference

### Certificates and secrets

1. Publish the server's DNS name and issue a server certificate with that name in `subjectAltName`.
2. Set `--cert` to the server certificate and any required intermediate certificates in PEM format; set `--key` to
   the corresponding private key.
3. On the client, use the default public roots when the server's chain is issued by a public CA. For a private CA,
   provide its root certificate with `--server-cert` and verify its fingerprint through an independent channel.
4. Protect the private key with restrictive permissions (for example, owned by the service account and mode `0600`),
   do not include it in public images, and define a renewal process. The server loads the certificate at startup;
   restart it after renewal.

### Build and startup

Build in a controlled release environment:

```sh
cargo build --locked --release
```

Install the binary in a system-managed path and run it as an unprivileged user for SOCKS use (use a port above
`1024`):

```sh
RUST_LOG=info /opt/ftls-server/bin/server \
  --cert /etc/ftls-server/tls/fullchain.pem \
  --key /etc/ftls-server/tls/privkey.pem \
  --server-addr 0.0.0.0:8443
```

Replace `0.0.0.0` with the intended interface if the server should not listen on all IPv4 interfaces. If a load
balancer or proxy is placed in front, it must operate as a TCP/TLS passthrough: terminating TLS at the intermediary
is incompatible with a server that expects to receive the FTLS TLS handshake directly.

Configure a supervisor (for example, `systemd`) to restart the process after failures, start it with the approved
configuration, and keep it unprivileged. The SOCKS service does not need access to TUN devices. IP/TUN transport is
experimental and must not be enabled as a production service using the example above.

### Networking and operations

- Do not expose the server port to an open network. Until client authentication and authorization are implemented,
  restrict inbound access through a private network or a client IP allowlist in a firewall. This mitigates exposure;
  it is not protocol-level authentication.
- Also apply an **egress** policy on the host/network: the server accepts TCP destinations supplied by the client and
  has no destination allowlist. Restrict destinations and ports to only those required.
- The reference client binds only to `127.0.0.1` by default and rejects non-loopback addresses because it has no SOCKS
  authentication. Do not remove this protection by exposing the proxy to a LAN or the Internet; any local process
  could use it.
- The client supports up to 128 concurrent SOCKS connections and applies a 30-second timeout to the SOCKS handshake
  and initial connection to the server. These are client-side limits; they do not limit server resources.
- Logs are written to the process's standard output/error. `RUST_LOG=info` enables informational logging on the
  server; `RUST_LOG=debug` may provide additional diagnostic details. Avoid `trace` in production: it logs TUN packet
  contents on the experimental IP path.
- No health/readiness endpoint or metrics export is documented. An open TCP port only proves that a listener exists;
  it does not prove that TLS, FTLS, DNS, or destination access works. Use an authorized end-to-end synthetic check.
- Graceful connection draining and hot certificate reload are not implemented. Plan for restarts and their impact on
  active connections.

## Security and production readiness

### Blockers before exposing the service to untrusted clients

Do not consider this suitable for public production until at least the following items have been addressed, tested,
and documented:

1. **Client authentication/authorization:** `with_no_client_auth()` currently accepts any TLS client that completes
   a valid handshake. The protocol does not require a client identity.
2. **Destination and abuse controls:** the server connects to arbitrary TCP destinations, without an allowlist or
   quotas. Add destination/port policies, bandwidth/connection limits, and abuse controls.
3. **Availability:** the TLS handshake is awaited sequentially in the `accept` loop, without a timeout. A slow peer can
   block acceptance of subsequent connections. Add a timeout, bounded concurrent admission, and load/DoS testing
   before exposing the service to the Internet.
4. **Service lifecycle:** define graceful shutdown, draining, resource limits, health/readiness checks, and metrics or
   alerts to operate and diagnose the service.
5. **IP transport validation:** independently document and test permissions, routes, forwarding, NAT, firewall rules,
   leak prevention, and recovery of host state; the current code does not configure a complete networking solution.
6. **Release testing:** run unit tests, client-server integration tests, TLS/certificate tests, allowed and denied
   destination tests, DNS failure tests, resource-limit tests, and tests on every supported target.

TLS authenticates the **server to the client** through certificate validation; this is not equivalent to client
authentication. The reference client offers `X25519MLKEM768` first, but post-quantum negotiation depends on the group
actually negotiated by both ends. Do not claim guaranteed post-quantum protection without verifying negotiation on
both the server and client for each release.

### Privacy and data handling

The server operator can observe client IP addresses, requested destinations, and connection metadata; requested
hostnames are resolved on the server. FTLS does not encrypt traffic between the server and the destination unless the
destination protocol does so. Define minimal log retention, access controls, incident response, and privacy notices
before operating the service.

## Release checklist

- [ ] Confirm that `Cargo.lock` is checked in and that `cargo test --locked`, `cargo clippy --locked --all-targets -- -D warnings`, and `cargo build --locked --release` pass in CI.
- [ ] Pin and test the Rust version/toolchain and all actually supported targets; declare `rust-version` once the minimum is established.
- [ ] Address the blockers in [Security and production readiness](#security-and-production-readiness), or clearly label the artifact as experimental and unsuitable for untrusted networks.
- [ ] Confirm the terms in [LICENSE](LICENSE), including the `None` Additional Use Grant, the per-version Change Date, and the `GPL-2.0-or-later` Change License. Do not make production use before the applicable Change Date without separate authorization.
- [ ] Scan dependencies, generate an SBOM, record artifact provenance and hashes, and define the vulnerability response and dependency update processes.
- [ ] Validate certificates, renewal, ingress/egress firewall rules, operations, alerts, and recovery in a staging environment equivalent to production.
- [ ] Publish release notes with protocol-breaking changes and the exact compatible revisions of the client and `ftls-lib`.

## License and vulnerability reporting

This project is licensed under the Business Source License 1.1 (`BUSL-1.1`); see [LICENSE](LICENSE) for the complete
terms. Its Additional Use Grant is `None`, so production use is not granted under this license before the applicable
Change Date. Each version changes to `GPL-2.0-or-later` on the fourth anniversary of its first publicly available
distribution. Track that date separately for every version; any separate commercial permission must be obtained from
the Licensor, if available.

There is also no `SECURITY.md` policy or private reporting channel documented in this repository. Before a public
release, establish a security contact and a process for receiving, triaging, and coordinating disclosure of reports;
do not publish vulnerability details without coordinating a fix.
