# Proposal: `Trusted Proxies for Client IP Resolution`

Author: [`Hanna Czifrus`](https://github.com/czifrushanna)

Discussion: [`Add client IP for audit logs #18675`](https://github.com/goharbor/harbor/issues/18675), [`x-forwarded-for support for logging true user IP #20367`](https://github.com/goharbor/harbor/issues/20367), [`Real IP is not shown behind a reverse proxy in the logs #16449`](https://github.com/goharbor/harbor/issues/16449), [`Add option to store IP-Addresses and/or user-agents details in audit logs #19725`](https://github.com/goharbor/harbor/pull/19725)

## Abstract

Add a `trusted_proxies` setting that tells Harbor which load balancers and reverse proxies sit in front of it, by network or by hostname. Harbor only believes the `X-Forwarded-For` header when a request reaches it through one of those proxies, and resolves the client IP by walking the header from right to left, skipping trusted hops. The trusted networks drive both Harbor's bundled nginx (through `ngx_http_realip_module`) and harbor-core (through one shared resolver), so the nginx access log, the audit log (`audit_log_ext.source_ip`) and core's own log lines all record the same client IP, which the client cannot choose. Trusted hostnames, for proxies whose addresses change, are resolved by core only.

The proposal also defines what the recorded IP means and which proxies can safely be trusted (see [Security model](#security-model)), which is the open question that has kept client IP tracking out of Harbor so far.

## Background

Most production Harbor deployments run behind a load balancer or an ingress controller. In those deployments Harbor sees the proxy's address, not the client's:

- **nginx access log**: `log_format timed_combined` logs `$remote_addr`, and the nginx templates have no `set_real_ip_from` / `real_ip_header` directives, so every request is logged with the load balancer's IP ([#16449](https://github.com/goharbor/harbor/issues/16449), [#20367](https://github.com/goharbor/harbor/issues/20367)). The `realip` module this needs is available in `nginx-photon`: #16449 was closed after confirming that a hand-written `set_real_ip_from` works on Harbor 2.8.1. What is missing is configuration, not the image.
- **Audit log**: the [Enhance Audit Log](enhance_audit_log.md) proposal added `source_ip` to `audit_log_ext` as a reserved column, and explicitly listed client IP tracking as a non-goal:

  > Tracking the client IP address: usually `x-forwarded-for` contains the IP address of the client, in cloud native applications, the ingress, or loadbalancer will set this field to the IP of its pod, and result in the information inaccurate. maybe in future we could have a better solution to solve this problem, just keep the reserved column empty.

  The column has never been populated, and neither has the `IPAddress` field of `commonevent.Metadata`.
- **Failed login log**: `GetClientIP` in `src/server/middleware/security/basic_auth.go` (added in [#16424](https://github.com/goharbor/harbor/pull/16424) for [#16423](https://github.com/goharbor/harbor/issues/16423)) logs the raw value of the `X-Forwarded-For` header, or of the header named by the undocumented `TRUE_CLIENT_IP_HEADER` environment variable. It returns the whole list (e.g. `"203.0.113.7, 10.0.0.5"`), trusts it from any client, and writes it to the log as is, so a client can put any text in the "client IP" field.

There is steady demand for the client IP. [#18675](https://github.com/goharbor/harbor/issues/18675) collects the requests ([#20367](https://github.com/goharbor/harbor/issues/20367) and [#9969](https://github.com/goharbor/harbor/issues/9969) were marked as its duplicates), and [#19725](https://github.com/goharbor/harbor/pull/19725) would add IP address and user agent tracking to audit logs. #19725 takes the **first** `X-Forwarded-For` entry and is on hold: a maintainer requested changes "to avoid it from being accidentally merged before we are aligned about the expectation and limitation", because an IP that is not accurate "will only have negative effect to security". The first entry can be just as inaccurate as the Enhance Audit Log proposal warned, and it is also spoofable:

```
client sends:            X-Forwarded-For: 6.6.6.6
load balancer appends:   X-Forwarded-For: 6.6.6.6, 203.0.113.7
Harbor nginx (today):    X-Forwarded-For: 6.6.6.6, 203.0.113.7, 10.0.0.5
first entry:             6.6.6.6        <- chosen by the client
```

Two newer feature requests need a client IP Harbor can trust: robot account IP allowlists ([#23092](https://github.com/goharbor/harbor/issues/23092)) and context-aware administrative access ([#23140](https://github.com/goharbor/harbor/issues/23140)). The pushback on #23092 was that "Harbor only sees the source IP of the LoadBalancer or ingress gateway".

The only workaround today is to place a custom `*.server.conf` with `set_real_ip_from` into `common/config/nginx/conf.d/` by hand. It only fixes the nginx access log, and `prepare` deletes the generated config directory on every run, so it is lost on every `./prepare`, `install.sh` or upgrade.

The missing piece in all of the above is the same: Harbor has no notion of which proxies it can trust. This proposal adds it.

## Proposal

### Configuration

A new optional block in `harbor.yml`:

```yaml
# Uncomment trusted_proxies if Harbor runs behind load balancers or reverse proxies
# that set the X-Forwarded-For header, to record the real client IP in logs.
# Read "Running Harbor behind a load balancer" in the docs first: a wrong entry
# lets clients choose the IP that Harbor records.
# trusted_proxies:
#   # Networks (CIDR) or single IPs of the proxies in front of Harbor.
#   # Only list proxies that add the address they see to X-Forwarded-For,
#   # never a NAT hop. Any client in these networks can choose its recorded IP.
#   networks:
#     - 10.0.0.0/24
#     - 2001:db8::/64
#   # DNS names of proxies whose addresses change, such as a reverse proxy
#   # container on Harbor's docker network. A name must resolve to the address
#   # the proxy connects to Harbor from. For most cloud load balancers, the DNS
#   # name resolves to the address that clients connect to instead, so list
#   # those under networks. Used by harbor-core only, resolved every 30 seconds;
#   # the nginx access log keeps showing the proxy's address.
#   hostnames:
#     - edge-proxy
#   # The header the proxies put the client address in, read by Harbor's nginx.
#   # Defaults to X-Forwarded-For.
#   header: X-Forwarded-For
```

`prepare` validates the block and fails with an error for:

- entries in `networks` that are not valid IPs or CIDRs,
- `0.0.0.0/0` and `::/0` (trusting every address is the same as trusting the header from anyone),
- entries in `hostnames` that are not valid DNS names,

and prints a warning for networks broader than `/16` for IPv4 or `/48` for IPv6. A `/8` limit would not catch the workaround suggested in #16449, `172.0.0.0/8`, which also covers public addresses outside the private `172.16.0.0/12` range.

This is a `harbor.yml` (install-time) setting, not a system setting in the UI or the `properties` table: nginx needs it when `prepare` renders its config, and it describes the infrastructure around Harbor rather than application behavior.

### nginx

When `trusted_proxies.networks` is set, `prepare` renders into both `nginx.http.conf.jinja` and `nginx.https.conf.jinja` (http context):

```nginx
set_real_ip_from 10.0.0.0/24;
set_real_ip_from 2001:db8::/64;
real_ip_header   X-Forwarded-For;
real_ip_recursive on;
```

`real_ip_recursive on` makes nginx walk the header from right to left and stop at the first address that is not trusted, which is the same algorithm core uses (below). After that, `$remote_addr` is the client IP, so:

- the access log records the client IP with no change to `log_format`,
- `proxy_set_header X-Real-IP $remote_addr` forwards the client IP,
- `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for` appends the client IP as the rightmost entry of the header sent to core.

Only `networks` are rendered. `hostnames` are used by core only: nginx reads `set_real_ip_from` when its config is loaded, so it cannot follow addresses that change. For a proxy listed by hostname, core resolves the client, while the nginx access log shows the proxy's address. The bundled `nginx-photon` image is built from the Photon OS 5 `nginx` package, which is compiled with `--with-http_realip_module`, so no image change is needed. When the block is not set, the nginx config is unchanged.

### harbor-core

One shared resolver in core, used everywhere a client IP is needed:

```go
// ClientIP returns the address of the client that sent the request.
// X-Forwarded-For is only believed when the direct peer is a trusted proxy.
func ClientIP(r *http.Request) string {
	peer := addrOf(r.RemoteAddr)
	if !trusted(peer) {
		return peer.String()
	}
	client := peer
	hops := parseXFF(r.Header.Values("X-Forwarded-For")) // all values, in order
	for i := len(hops) - 1; i >= 0 && len(hops)-i <= maxHops; i-- {
		if !hops[i].IsValid() { // garbage entry: stop, do not skip past it
			break
		}
		client = hops[i]
		if !trusted(client) {
			break
		}
	}
	return client.String()
}
```

- The result is the first untrusted address from the right. If every address is trusted (for example a client inside a trusted network), it is the leftmost one, matching nginx's `real_ip_recursive`.
- Addresses are parsed with `net/netip`. Ports and IPv6 brackets are removed, IPv4-mapped IPv6 addresses are unmapped and IPv6 zones (`%eth0`) are dropped, both before comparing and before returning. An entry that does not parse ends the walk and the last valid address is used, so the result is always a normalized IP, never arbitrary text.
- At most `maxHops` (32) entries are examined from the right.
- The trusted set is built from two environment variables rendered by `prepare` into `templates/core/env.jinja`:
  - `TRUSTED_PROXY_NETWORKS`: the `trusted_proxies.networks` list, comma separated.
  - `TRUSTED_PROXY_HOSTNAMES`: hostnames whose resolved IPs are trusted. For docker-compose, the list starts with `proxy`, the bundled nginx service, followed by `trusted_proxies.hostnames`. Trusting `proxy` by name means users do not need to know the docker network's subnet. The names are resolved at startup and every 30 seconds. If a lookup fails, the previous result is kept; if there is none, nothing is trusted for that name.
- Core only reads `X-Forwarded-For`, never single-value headers such as `X-Real-IP` or `CF-Connecting-IP`, even when `trusted_proxies.header` names one (see Rationale).
- **Warning for untrusted peers.** If the peer is not trusted but the request carries `X-Forwarded-For`, the client IP middleware logs a warning in `core.log`. The header means that something in front of core forwards requests without being on the trust list. That is either a proxy that is missing from `trusted_proxies`, or a client that reaches core around the proxies and imitates one. Harbor's own components (registry, jobservice, Trivy adapter, exporter) and health checks call core directly without the header, so they should not trigger it. The implementation has to confirm this for each component.
  - The message names only the peer address, never the header's content, so a forged header cannot inject text into the log. For example: `request from 10.42.0.17 has X-Forwarded-For, but 10.42.0.17 is not a trusted proxy; recording 10.42.0.17 as the client IP. If it is a proxy in front of Harbor, add it to trusted_proxies`.
  - At most one warning is logged per minute, with the number of such requests since the previous warning, so a misconfigured or hostile peer cannot flood the log.
  - The warning comes from the middleware, once per request, not from `ClientIP`, which may be called more than once for the same request.
  - Nothing else changes: the request is not rejected, and the peer address is still recorded. Rejecting requests would turn a missing trust entry into an outage. Recording no IP would leave gaps exactly for the requests that need investigating.

The resolver is used by:

1. **Audit log**: a middleware stores the resolved IP in the request context (`lib.WithClientIPAddress`), and the audit log event handler copies it into `audit_log_ext.source_ip` and the forwarded syslog entry. Whether the IP is stored at all is decided where it is stored: the audit log handler checks the IP tracking switch (IP addresses are personal data). That switch belongs to the audit log IP and user agent feature from [#19725](https://github.com/goharbor/harbor/pull/19725), which will be resubmitted on top of this work. This proposal only decides *which* IP is recorded. The unused `IPAddress` field of `commonevent.Metadata` is removed, so there is one source for the value.
2. **Failed login log line**: `GetClientIP` in `basic_auth.go` is replaced by the resolver, so the log shows one resolved IP instead of the raw header.

### Client IP path: from `docker pull` to the audit log UI

This section follows one request through Harbor, using the code paths as of Harbor 2.15 plus the audit log feature from #19725 (marked *#19725*).

```
docker ──TCP──▶ load balancer ──▶ nginx (proxy) ──▶ harbor-core ─────────────────────▶ registry
        client IP   appends XFF     realip: $remote_addr   ClientIP() → request context
                                    access log ─▶ proxy.log    │
                                                               ▼ event (async, same context values)
                                                        audit log handler ─▶ audit_log_ext.source_ip ─▶ API ─▶ UI
                                                                         └─▶ syslog forward (sourceIP=)
```

1. **Client.** `docker pull harbor.example.com/library/app:1.0` sends `GET /v2/`, gets `401` with the token realm `/service/token`, sends `GET /service/token?scope=repository:library/app:pull` with the user's or robot's basic auth credentials, and then `GET /v2/library/app/manifests/1.0` and the blobs with the bearer token. `docker push` follows the same pattern, with blob uploads and a final `PUT /v2/library/app/manifests/1.0`. Each request takes steps 2 to 4.
2. **Load balancer.** It opens its own TCP connection to Harbor, so Harbor's peer is the load balancer. An HTTP load balancer appends the client's address: `X-Forwarded-For: 203.0.113.7`. A TCP (L4) load balancer adds no header and loses the client address unless it preserves the source address or speaks PROXY protocol (see Non-Goals).
3. **nginx (`proxy` container).** The peer `10.0.0.5` is in `set_real_ip_from`, so `real_ip_recursive` sets `$remote_addr` to `203.0.113.7`.
   - The access log line (`timed_combined`) is sent through the docker syslog driver to the `harbor-log` container and ends up in `/var/log/harbor/proxy.log` with the client IP.
   - The `/v2/` location proxies to `core:8080` with `X-Real-IP: 203.0.113.7` and `X-Forwarded-For: 203.0.113.7, 203.0.113.7`: the header it received plus the resolved client. A client-supplied entry such as `6.6.6.6` would stay on the left, where the walk in core never reaches it.
4. **harbor-core middleware chain** (`src/core/middlewares/middlewares.go`). The middlewares run in order: `url`, `mergeslash`, `trace`, `metric`, `requestid`, `session`, `csrf`, `orm`, then the client IP middleware (added in step 1 of [Implementation](#implementation), replacing *#19725*'s `clientinfo`). Core's peer is the `proxy` container, which is trusted, so the walk stops at the rightmost entry `203.0.113.7`, and the value goes into the request context. Next come `notification`, `transaction`, `artifactinfo` and `security`. If basic auth fails, `security` logs `failed to authenticate user` with the resolved client IP in `core.log`.
5. **Handler.** `/v2/` requests are served by `src/server/registry`, which proxies to the distribution registry (`registry:5000`). The registry only ever sees core as its client.
   - **Pull**: `getManifest` (`src/server/registry/manifest.go`) creates a `PullArtifactEventMetadata` after a successful `GET` (not `HEAD`) and adds it to the request's event list with `notification.AddEvent(req.Context(), e)`.
   - **Push**: the manifest `PUT` ends in the artifact controller's `Ensure` (`src/controller/artifact/controller.go`), which adds a `PushArtifactEventMetadata` the same way. Blob uploads create no events.
   - **Proxy cache pull**: `src/controller/proxy` fetches the manifest from the remote registry in a goroutine and calls `SendPullEvent` with `orm.Copy(ctx)`. `orm.Copy` keeps the request context's values, so the client IP is still there.
6. **Event dispatch.** After the handler returns successfully and the database transaction commits, the `notification` middleware publishes the collected events. `NotificationWatcher.Notify` (`src/pkg/notifier/notifier.go`) runs every subscribed handler in its own goroutine with `orm.Copy(ctx)`: a new ORM and no cancellation, but the same context values. The client IP survives this hop.
7. **Audit log handler** (`src/controller/event/handler/auditlog/auditlog.go`). It skips pulls when `pull_audit_log_disable` is set, and skips event types listed in `disabled_audit_log_event_types`. `ResolveToAuditLog` builds the `AuditLogExt`: operation `pull`, resource `library/app:1.0`, resource type `artifact`, username (or `anonymous`). If IP tracking is enabled, `setClientInfo` (*#19725*) copies the client IP from the context into `SourceIP`.
8. **Storage** (`src/pkg/auditext/manager.go`). If an audit log forward endpoint is configured, the entry is written to syslog with a `sourceIP=203.0.113.7` field. Unless `skip_audit_log_database` is set, it is inserted into `audit_log_ext`, whose `source_ip VARCHAR(50)` column has existed since the 2.13 schema. The audit log rotation job (*Clean Up → Log Rotation*) removes rows by age, IPs included.
9. **API.** `GET /api/v2.0/auditlog-exts` (system administrators) and `GET /api/v2.0/projects/{project_name}/auditlog-exts` (project administrators) return `source_ip` on every `AuditLogExt`.
10. **UI** (*#19725*). Administrators turn tracking on under *Configuration → System Settings*. The system *Logs* page and the project *Logs* tab share `audit-log.component`, which shows a *Source IP* column when `audit_log_track_ip_address` is enabled. Rows recorded before tracking was enabled have no value. Possible follow-ups in the UI: allow searching the audit log by source IP, and explain in a tooltip that the value is the address seen by the outermost trusted proxy.

With the load balancer under `networks`, the same resolved address therefore shows up in four places: `proxy.log` (nginx), `core.log` (failed logins), `audit_log_ext.source_ip` (API and UI) and the forwarded syslog entry.

### Resulting behavior

| Deployment | Trust configuration | Recorded client IP |
|---|---|---|
| docker-compose, no load balancer | not set | the real client (core trusts nginx, nginx's peer is the client) |
| docker-compose behind a load balancer | not set | the load balancer (same as today's nginx access log; safe default) |
| docker-compose behind a load balancer | load balancer networks | the real client, in nginx, audit log and core logs |
| docker-compose with a user's reverse proxy container in front of Harbor's nginx | the container's name in `hostnames` | the real client in the audit log and core logs; the nginx access log shows the proxy container |
| Kubernetes, `expose.type: ingress` | the ingress controller's headless Service in `TRUSTED_PROXY_HOSTNAMES` | the client as resolved by the ingress controller |
| a proxy in front of core is not listed, e.g. Kubernetes `expose.type: ingress` without the ingress controller's hostname | not set, or incomplete | the unlisted proxy's address, and core logs the untrusted peer warning at most once a minute |
| client forges `X-Forwarded-For` | any that follows the [Security model](#what-can-be-trusted) | ignored: the walk from the right stops at the first untrusted address, which a trusted proxy wrote, before it reaches the forged entry |
| a listed proxy passes the client's `X-Forwarded-For` through without adding to it | any | chosen by the client: a misconfiguration, see Security model |

## Security model

### What the recorded IP means

The recorded IP is the address that the outermost trusted proxy saw the request come from. Behind a VPN, NAT, carrier-grade NAT or a corporate proxy, that is the egress address of that network, the same address a web server or firewall log shows. It identifies a network path, not a person or a machine.

As long as the rules below hold, the client cannot choose the recorded value. When they do not hold, the failure goes in one of two directions:

- **Trust too narrow** (a real proxy is not listed): the proxy's address is recorded. This is wrong but safe, and it is today's behavior. If that proxy talks to core directly, core logs the untrusted peer warning (see harbor-core).
- **Trust too broad** (a client, or a hop that does not add to the header, is trusted): a client-chosen address can be recorded. The rules and validation exist to prevent this.

### What can be trusted

1. **A trusted proxy must add the address it saw to `X-Forwarded-For`**, either by appending it or by replacing the header. Do not list a proxy that passes the client's header through unchanged, such as a load balancer in TCP mode, an AWS Application Load Balancer with `routing.http.xff_header_processing.mode` set to `preserve`, or HAProxy in HTTP mode without `option forwardfor`. Behind such a proxy, the rightmost entry is whatever the client wrote.
2. **Never list a NAT hop.** NAT forwards the client's bytes, headers included, unchanged, so trusting its address trusts every client behind it. Examples: the Docker bridge gateway when Docker's userland proxy handles a connection (rootless Docker, `"iptables": false`, IPv6 clients reaching an IPv4-only container), Kubernetes node addresses when a Service with `externalTrafficPolicy: Cluster` source-NATs the traffic, and cloud NAT gateways.
3. **Use the narrowest description:** a single IP rather than a subnet, or a hostname for a proxy whose address changes. If a trusted network also contains clients, those clients can choose their recorded IP: their own address is trusted, so the walk continues into the entries they wrote.
4. **Core must not be reachable around the trusted proxies.** The trust list is only safe if nothing except the trusted proxies can connect to core from a trusted address. In docker-compose, core's port is not published, and the only trusted peer is the `proxy` container. In Kubernetes, if core trusts a whole pod network, any pod can choose the recorded IP. Use a hostname (see Rationale), or a NetworkPolicy that only admits the ingress controller and Harbor's own components to core. This rule is enforced by the network, not by Harbor. A client that bypasses the proxies from an untrusted address is recorded with its own address, and core logs the untrusted peer warning only if the request carries `X-Forwarded-For`.

### Resolver hardening

- Only `X-Forwarded-For` is read, for the reasons given in Rationale.
- The output is always a `netip.Addr` string: no ports, zones, brackets or free text reach the logs, the syslog forward or the UI.
- A malformed entry stops the walk, and at most 32 entries are examined. Go's HTTP server already limits headers to 1 MB.
- A failed hostname lookup keeps the last good result and never adds trust.

### Access decisions based on the client IP

This proposal records the client IP; it does not authorize anything with it. If a future feature makes access decisions on the IP, such as robot account IP allowlists ([#23092](https://github.com/goharbor/harbor/issues/23092)) or context-aware administrative access ([#23140](https://github.com/goharbor/harbor/issues/23140)), a trust configuration that breaks the rules above stops being a wrong log line and becomes an access-control bypass. Such features should use this resolver and repeat these rules in their documentation.

### Privacy

IP addresses are personal data. Recording them in the audit log stays opt-in (`audit_log_track_ip_address`, off by default, from #19725). Rows are removed by the existing audit log rotation, and the forwarded syslog entries follow the operator's log retention. Project audit logs are visible to project administrators, so when tracking is on they see the addresses of everyone who used their project, anonymous pulls included. The #19725 follow-up should say this in the setting's description, or show the column to system administrators only.

## Non-Goals

- **PROXY protocol.** Supporting TCP load balancers that send the PROXY protocol header (`listen ... proxy_protocol`) is left for a follow-up. A `proxy_protocol` listener rejects plain connections, including Harbor's own container `HEALTHCHECK` (`curl http://localhost:8080`) and load balancer health checks that do not speak it, so it needs a separate listener design.
- **The RFC 7239 `Forwarded` header** in core. Only `X-Forwarded-For` is parsed, which every common proxy and ingress controller can produce.
- **Recording the user agent**, and showing `source_ip` in the audit log UI. These belong to the audit log feature from [#19725](https://github.com/goharbor/harbor/pull/19725).
- **Access decisions based on the client IP.** See [Security model](#access-decisions-based-on-the-client-ip).
- **Other components' logs** (registry, jobservice, Trivy adapter). They only receive requests from other Harbor components.
- **Proving client identity.** The recorded IP identifies a network path, not a person or a machine (see [What the recorded IP means](#what-the-recorded-ip-means)).
- **Changing the setting at runtime.** Changes require running `prepare` and restarting, like other `harbor.yml` settings.

## Rationale

### Why a trust list, and why right to left

Any approach that reads `X-Forwarded-For` without knowing which hops are trusted lets the client choose its own IP. Reading the **first** entry (as in [#19725](https://github.com/goharbor/harbor/pull/19725)) and reading the raw header (as `GetClientIP` does today) are both spoofable, as shown in the Background section. Walking from the right and skipping trusted hops guarantees that every entry to the right of the result was appended by a proxy the operator vouched for.

This is the standard approach rather than a new one. It is what nginx (`real_ip_recursive`), Tomcat (`RemoteIpValve`), Rails (`trusted_proxies`), Express (`trust proxy`) and Gin (`SetTrustedProxies`) do. It is also the "rightmost trusted range" strategy of the Go library [realclientip-go](https://github.com/realclientip/realclientip-go), which is based on the analysis in [The perils of the "real" client IP](https://adam-p.ca/blog/2022/03/x-forwarded-for/). The implementation will reuse that library's test cases, or the library itself if it fits Harbor's dependency policy.

### Trust only needs to reach the next hop

Each layer only has to trust the layer directly in front of it, as long as that layer resolves the client itself and passes it on as the rightmost `X-Forwarded-For` entry. In docker-compose, nginx resolves the client against `trusted_proxies.networks`, and core only has to trust nginx, which it does by default. In Kubernetes, ingress controllers have their own trusted proxy settings (for example `use-forwarded-headers` and `proxy-real-ip-cidr` in ingress-nginx, or `forwardedHeaders.trustedIPs` in Traefik). There, the load balancer is trusted by the ingress controller, and core only has to trust the ingress controller. Trust in the load balancer is configured once, at the layer directly behind it.

### Why hostnames

In Kubernetes, core's peer is an ingress controller pod or Harbor's nginx pod, whose IPs change on every restart. Trusting the pod network lets any pod choose the recorded IP. A headless Service that selects exactly those pods resolves to their current IPs, so core can trust them by name, re-resolving every 30 seconds. A new pod's requests may be recorded with the pod's own IP for up to 30 seconds, which is the safe direction. During that window core also logs the untrusted peer warning, at most once a minute.

The same applies in docker-compose to a reverse proxy container on Harbor's network, whose address changes when it is recreated. A hostname only works if it resolves to the address the proxy connects from. For most cloud load balancers, the DNS name resolves to the address that clients connect to instead, so those belong under `networks`.

### Alternatives considered

| Alternative | Why not |
|---|---|
| **Only configure nginx `real_ip`** | Fixes the nginx access log, but not core: Helm `ingress` deployments do not use Harbor's nginx at all, and core would still have to decide which header to believe. |
| **Only document `TRUE_CLIENT_IP_HEADER`** | Choosing a header name does not establish trust; the IP stays spoofable. |
| **Trusted hop count** (`trusted_hops: N`, like Envoy's `xff_num_trusted_hops`) | Simple in Kubernetes, but spoofable whenever a path to Harbor has fewer hops than `N`, for example a client reaching nginx directly instead of through the load balancer, and silently wrong when the topology changes. Hostnames cover the Kubernetes case without these problems. |
| **Core reads `X-Real-IP` from nginx** | Correct with Harbor's own nginx, which overwrites the header, but not with ingress controllers or other proxies in front of core (see below). |
| **Trust the docker network's subnet in core** | Docker assigns the `harbor` network's subnet per host (the compose template does not pin one), so it would have to be detected from core's own interface. That trusts every container on the network (Trivy adapter, exporter, user-added sidecars), not just nginx. Resolving the `proxy` hostname trusts only nginx. |
| **Pin a subnet for the `harbor` network** | Can collide with users' existing networks or Docker address pools, and changes the network on upgrade. |
| **Make it a system setting in the UI** | nginx needs it when `prepare` renders its config; it is infrastructure, not application configuration. |

### Why core only reads `X-Forwarded-For`

A single-value header such as `X-Real-IP` or `CF-Connecting-IP` is only correct if every trusted proxy overwrites it. A proxy that passes it through forwards whatever the client wrote. Harbor's own nginx does overwrite `X-Real-IP`, with `proxy_set_header X-Real-IP $remote_addr` in every location that proxies to core, but core cannot know whether an ingress controller or another proxy in front of it does the same. `X-Forwarded-For` does not depend on that: a proxy that follows the convention adds the address it saw, so the rightmost entry from a trusted peer was always written by that peer. Custom headers are therefore resolved by nginx (`real_ip_header`), which then appends its result to `X-Forwarded-For`.

### One setting for nginx and core

Both layers apply the same algorithm to the same `networks` list, so the nginx access log, the audit log and core's log lines agree, and users configure trust in one place. `hostnames` are the exception: only core uses them (see [nginx](#nginx)). In docker-compose, passing `networks` to core as well gives the same result, because core already stops at the client nginx appended. It is still passed, so that the variable means the same thing in every deployment. In Helm `ingress` deployments, where core is not behind Harbor's nginx, core is the only layer that applies the list.

## Compatibility

- **Default behavior.** In docker-compose without `trusted_proxies`, the nginx config is unchanged. Core trusts only the bundled nginx, so it resolves the same address nginx logs today. In Helm deployments without trust configuration, core trusts nothing and records its peer, as today. With `expose.type: ingress`, that peer is the ingress controller, which sends `X-Forwarded-For`, so core logs the untrusted peer warning once a minute until trust is configured. The release notes should mention this.
- **Failed login log line.** Today it logs the raw `X-Forwarded-For` header, which behind a load balancer happens to contain the real client IP, unverified. After this change, without `trusted_proxies`, it logs the load balancer's IP. Users who rely on the current output need to configure `trusted_proxies`. This must be called out in the release notes.
- **`TRUE_CLIENT_IP_HEADER`.** It is undocumented, but it has existed since [#16424](https://github.com/goharbor/harbor/pull/16424). It stops working with this change, because any header it names is spoofable: if it is set, core ignores it and logs a warning at startup pointing to `trusted_proxies`. The warning is removed in the following release.
- **`harbor.yml` upgrades.** A `harbor.yml` migration template for the target version is added under `make/photon/prepare/migrations/`. It carries the `trusted_proxies` block over, which `prepare migrate` would otherwise drop.
- **Database.** No schema change: `audit_log_ext.source_ip` already exists. Its type is `VARCHAR(50)` (the Enhance Audit Log proposal specified `inet`); the resolver's output is at most 39 characters (a full IPv6 address, since mapped addresses are unmapped and zones are dropped), so it fits.
- **Helm.** Without chart changes, users of `expose.type: ingress` can set `TRUSTED_PROXY_NETWORKS` and `TRUSTED_PROXY_HOSTNAMES` through `core.extraEnvVars`. See Open issues for the deployments that use Harbor's nginx in Kubernetes.

## Implementation

The implementation is planned as separate pull requests, merged in this order so that no release records a spoofable client IP:

1. **Core resolver.** `ClientIP` with `TRUSTED_PROXY_NETWORKS` / `TRUSTED_PROXY_HOSTNAMES`, address normalization, the hop limit, the hostname refresh loop, and a middleware that stores the resolved IP in the request context and logs the rate-limited untrusted peer warning. `GetClientIP` in `basic_auth.go` switches to it, `TRUE_CLIENT_IP_HEADER` gets its deprecation warning, and the unused `commonevent.Metadata.IPAddress` field is removed. Table-driven unit tests: trusted/untrusted peer, forged and malformed headers, multiple header values, IPv4/IPv6/mapped/zoned addresses and ports, the hop limit, the untrusted peer warning (logged only when the header is present, rate limited, and never containing header content), and the test cases from realclientip-go.
2. **`harbor.yml` and prepare.** The `trusted_proxies` block and its validation, rendering into both nginx templates and `templates/core/env.jinja` (`TRUSTED_PROXY_HOSTNAMES` always starts with `proxy` for docker-compose), the `harbor.yml.tmpl` documentation, and the `harbor.yml` migration template.
3. **Audit log IP and user agent.** The feature from [#19725](https://github.com/goharbor/harbor/pull/19725), rebased onto `audit_log_ext`, reading the IP from the request context and checking the tracking switch where the IP is stored.
4. **harbor-helm.** Values for trusted networks and hostnames rendered into core's environment, the `real_ip` directives in the chart's nginx config, and a headless Service for Harbor's nginx.
5. **Documentation.** A "Running Harbor behind a load balancer" section in the Harbor docs, with the rules from [What can be trusted](#what-can-be-trusted), examples for common load balancers and ingress controllers, and the Kubernetes headless Service example.

## Open issues

- **Helm with Harbor's nginx** (`expose.type`: `clusterIP`, `nodePort`, `loadBalancer`). The chart's nginx configmap has no hook for custom config, so `real_ip` support needs a harbor-helm change. Core's peer there is the nginx *pod*, whose IP is not what the nginx Service name resolves to; the chart needs a headless Service for `TRUSTED_PROXY_HOSTNAMES`. Input from the harbor-helm maintainers is needed.
- **Helm with `ingress`.** Core has to trust the ingress controller's pods. A Service only selects pods in its own namespace, so the headless Service has to be created in the ingress controller's namespace, by the user or by the ingress controller's chart, not by harbor-helm. The documentation should include the manifest; whether the chart should validate or template anything here is open.
- **Kubernetes `LoadBalancer` Services with `externalTrafficPolicy: Cluster`** rewrite the source address before it reaches the pod. With an L4 load balancer that does not add `X-Forwarded-For`, the client IP is lost before Harbor sees it. Keeping it requires `externalTrafficPolicy: Local` or PROXY protocol. This is a documentation item, not something Harbor can fix; [harbor-helm#2413](https://github.com/goharbor/harbor-helm/issues/2413) asks for the chart value.
- **Overlap with the [Identity Aware Proxy authentication proposal (#233)](https://github.com/goharbor/community/pull/233)**, which has an optional "Allowed sources: List of hosts or IPs the auth proxy requests can be forwarded from." If both are accepted, they should share one trusted proxy list rather than adding two settings with the same meaning.
