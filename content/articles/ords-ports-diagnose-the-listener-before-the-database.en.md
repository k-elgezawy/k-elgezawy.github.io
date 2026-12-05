Changing ORDS from port 8080 to 9090 can fix a local collision and still leave the browser unable to reach the application. A port is only one part of the route: the listening interface, protocol, context path and any reverse proxy must agree too.

This expands [my original explanation of ORDS ports](https://www.linkedin.com/feed/update/urn:li:activity:7506284018951192576/) into a small diagnostic lab. The ORDS and network commands are examples, not commands executed against an Oracle environment for this article. The final URL-parsing exercise was run locally without network access.

## Separate three connections

For a hypothetical deployment, the browser connects to `https://app.example/ords/` on port 443. A reverse proxy might forward that request to an ORDS HTTP listener on port 9090. ORDS then uses a separately configured database connection, perhaps on port 1521. These are three connections, not three spellings of the same port.

The scheme matters. `http://app.example/ords/` implies port 80; it does not imply HTTPS merely because the host is a production server. The `/ords/` part is a path, not a TCP port. Changing the HTTP listener does not require changing the database listener.

## Start with one isolated standalone configuration

This Windows PowerShell example uses ORDS 26.3's documented CLI settings. It assumes ORDS is on PATH and a separate local lab configuration already has a working connection to your own disposable development database. It is not an installation script. Keep that configuration separate from any shared or production instance, and preserve its previous settings before editing it.

Use a lab where only HTTP is configured for this exercise; existing HTTPS and proxy settings require their own review. Stop the lab's previous ORDS process using its normal shutdown method before changing its listener. Then run:

```powershell
$ordsLabConfig = 'C:\labs\ords-ports\config'
if (-not (Test-Path -LiteralPath $ordsLabConfig -PathType Container)) {
    throw 'Use an existing, separately provisioned local lab configuration.'
}
ords --config $ordsLabConfig config set standalone.binds 127.0.0.1
if ($LASTEXITCODE -ne 0) { throw 'Bind configuration failed.' }
ords --config $ordsLabConfig config set standalone.http.port 9090
if ($LASTEXITCODE -ne 0) { throw 'Port configuration failed.' }
ords --config $ordsLabConfig config set standalone.context.path /ords
if ($LASTEXITCODE -ne 0) { throw 'Context configuration failed.' }
ords --config $ordsLabConfig config list
if ($LASTEXITCODE -ne 0) { throw 'Configuration review failed.' }
ords --config $ordsLabConfig serve
```

The intended listener is `127.0.0.1:9090`, with context `/ords`. The foreground terminal remains occupied while serving. Check startup output as well as the configuration listing. `standalone.binds`, `standalone.http.port` and `standalone.context.path` are global settings for that configuration, not settings for just one APEX application. [Oracle's setting reference](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/about-REST-configuration-files.html).

Oracle documents a default bind address of `0.0.0.0`, which covers all IPv4 interfaces; this lab deliberately chooses loopback. A remote workstation cannot use its own `127.0.0.1` to reach this server. Similarly, loopback inside a container refers to that container, not automatically to its host.

These standalone listener controls do not configure Tomcat or WebLogic connectors. Identify the deployment model before changing a setting. [Oracle's deployment guide](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/deploying-and-monitoring-oracle-rest-data-services.html).

## Verify the listener before testing the application

In a second PowerShell terminal on the same lab computer:

```powershell
Get-NetTCPConnection -LocalPort 9090 -State Listen |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

Look for the expected address, port and `Listen` state. `OwningProcess` identifies the process to inspect; do not assume every listener on 9090 is ORDS. If the query returns no matching object, inspect startup errors and the actual interface and port. A permissions or cmdlet error is a different result from “nothing is listening.” [Microsoft's reference](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection?view=windowsserver2025-ps).

If another program owns the address and port, choose an unused port for the lab or stop only the lab process you have identified. Changing database credentials, enlarging a pool or rebuilding an APEX page will not resolve that listening-socket conflict.

## Then inspect the HTTP response

On Windows, use `curl.exe` explicitly so that Windows PowerShell's `curl` alias does not select a different command:

```powershell
curl.exe --noproxy "*" --connect-timeout 3 --max-time 10 --silent --show-error --dump-header - --output NUL http://127.0.0.1:9090/ords/
```

This sends a GET only to the local lab, prints response headers, discards the response body and uses bounded timeouts. `--noproxy "*"` keeps this local diagnostic from using an environment-configured proxy. It does not change any system proxy setting. The command intentionally does not follow redirects, so inspect `Location` if present. [curl's option reference](https://curl.se/docs/manpage.html).

A 301 or 302 can be a redirect to the actual entry point; a 404 can indicate the wrong context or resource; a 503 can point to an unavailable backend. A response proves that an HTTP server answered, not that it is the intended ORDS instance or that the application and database are healthy. Correlate it with the listener's process and ORDS startup/access logs. Test a known lab application path next. A TCP connection failure occurs earlier than these HTTP decisions.

An unstyled APEX login page deserves a separate static-resource check. Oracle documents `standalone.static.path` for the matching APEX images directory and a separate static context, normally `/i`. Reaching `/ords/` alone does not prove that browser requests for scripts and styles reach the right files.

## A complete offline exercise: which port is really in the URL?

Do not split a URL on every colon: schemes and IPv6 addresses also contain colons. Save this as `ports.cjs` and run `node ports.cjs`. It uses Node's built-in WHATWG URL parser and assertions; it never contacts any of the addresses.

```javascript
const assert = require('node:assert/strict');
const { URL } = require('node:url');

const cases = [
  ['http://localhost:9090/ords/', 9090],
  ['http://localhost/ords/', 80],
  ['https://app.example/ords/', 443],
  ['https://app.example:443/ords/', 443],
  ['http://[::1]:9090/ords/', 9090]
];

const rows = cases.map(([input, expectedPort]) => {
  const u = new URL(input);
  const defaults = { 'http:': 80, 'https:': 443 };
  if (!(u.protocol in defaults)) throw new Error('HTTP(S) only');
  const effectivePort = u.port ? Number(u.port) : defaults[u.protocol];
  assert.equal(effectivePort, expectedPort);
  return {
    input,
    hostname: u.hostname,
    effectivePort,
    path: u.pathname,
    origin: u.origin
  };
});

assert.equal(rows[2].origin, rows[3].origin);
assert.notEqual(rows[0].origin, rows[1].origin);
console.table(rows);
console.log('5 port checks and 2 origin checks passed; no network requests.');
```

Expected effective ports, in order: 9090, 80, 443, 443, 9090. The third and fourth URLs have the same origin: an explicit default HTTPS port normalizes to the default. The first two have different origins despite the same hostname. The run ends with the seven-check success message shown in the code. [Node's URL reference](https://nodejs.org/api/url.html#urlport).

The parser cannot tell you which address DNS resolves to, whether an IPv4 or IPv6 socket exists, or whether a proxy forwards traffic correctly. URL correctness and network reachability are separate checks.

## Keep the public route and internal listener distinct

With a reverse proxy, changing the backend port also requires reviewing the proxy's upstream target, reachability and health-check path. Inspect redirects for an unintended internal hostname, port or scheme. If the proxy and ORDS are on different computers, an ORDS loopback bind cannot be reached by that proxy; use an intentionally restricted network design instead of copying this local-only setting.

The boundary also needs correct TLS handling and trusted forwarding metadata. Do not treat a forwarded header from an arbitrary client as proof that the original request used HTTPS. A complete production proxy configuration depends on that deployment's trust boundaries and is beyond this local lab.

The practical troubleshooting order is URL and scheme, listening process, HTTP response, then application/database behavior. Record the ORDS version, configuration directory and startup command with the result: a correct settings file is not evidence that the running process used that file. Moving a port is a routing change, not a substitute for authentication, authorization or transport protection.

## References

- [Oracle ORDS 26.3: standalone settings and their scope](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/about-REST-configuration-files.html)
- [Oracle ORDS 26.3: serve commands and deployment models](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/ordig/deploying-and-monitoring-oracle-rest-data-services.html)
- [Microsoft: Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection?view=windowsserver2025-ps)
- [curl: command-line options](https://curl.se/docs/manpage.html)
- [Node.js: URL port and origin](https://nodejs.org/api/url.html#urlport)
- [Original LinkedIn post by Karim El-Gezawy](https://www.linkedin.com/feed/update/urn:li:activity:7506284018951192576/)
