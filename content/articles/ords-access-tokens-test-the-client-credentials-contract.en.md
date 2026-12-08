An integration receives an access token successfully, then gets denied by the API. Another integration accepts an HTML login page as if it were a token response. These are different failures, and treating both as “OAuth is broken” makes diagnosis harder.

My original LinkedIn post used a hotel access card to explain tokens. Here is a concrete extension: build and test the client-side protocol contract before sending any real credentials. The exercise uses invented values and makes no network requests. It does not create an ORDS client or configure server privileges.

## Choose the identity before the code

ORDS documents client credentials for confidential server applications that can protect a secret. It is an application identity, not the identity of the person viewing an APEX page. Browser and native clients need a different design; Oracle documents authorization code with PKCE for public clients. [Oracle flow guidance](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/developing-REST-applications.html)

For this grant, the token request is a form-encoded POST authenticated with the client's Basic credentials. The later API request uses the returned Bearer token. Basic encoding is not encryption. [OAuth client authentication](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1)

In ORDS, `oauth/token` is relative to the REST-enabled schema root. Confirm the actual schema mapping and public route rather than assuming the database username is the URL alias. [Oracle endpoint documentation](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/developing-REST-applications.html)

## A complete, offline contract exercise

Requirements: Node.js 22 or later, no dependencies. Save the following as `ords-token-contract.cjs`. The `.test` hostname is illustrative. Both credentials and the response token are fictitious.

```javascript
const assert = require('node:assert/strict');

function tokenRequest(schemaRoot, clientId, clientSecret) {
  const root = new URL(schemaRoot);
  if (root.protocol !== 'https:' || root.username || root.password ||
      root.search || root.hash || !root.pathname.endsWith('/')) {
    throw new Error('Use a trusted HTTPS schema root ending in /');
  }
  for (const value of [clientId, clientSecret]) {
    if (typeof value !== 'string' || !value) throw new Error('Missing credential');
  }
  const form = value => new URLSearchParams({ v: value }).toString().slice(2);
  const basic = Buffer.from(`${form(clientId)}:${form(clientSecret)}`, 'utf8')
    .toString('base64');
  return {
    url: new URL('oauth/token', root).href,
    method: 'POST',
    headers: {
      Authorization: `Basic ${basic}`,
      'Content-Type': 'application/x-www-form-urlencoded',
      Accept: 'application/json'
    },
    body: new URLSearchParams({ grant_type: 'client_credentials' }).toString()
  };
}

function tokenResponse(status, contentType, text) {
  if (status !== 200) throw new Error(`Token HTTP ${status}`);
  if (contentType.split(';')[0].trim().toLowerCase() !== 'application/json') {
    throw new Error('Expected JSON token response');
  }
  let value;
  try { value = JSON.parse(text); }
  catch { throw new Error('Invalid token JSON'); }
  if (!value || Array.isArray(value) || typeof value !== 'object' ||
      typeof value.access_token !== 'string' ||
      !/^[A-Za-z0-9._~+/-]+=*$/.test(value.access_token) || /\s/.test(value.access_token) ||
      typeof value.token_type !== 'string' ||
      value.token_type.toLowerCase() !== 'bearer' ||
      !Number.isSafeInteger(value.expires_in) || value.expires_in <= 0) {
    throw new Error('Unexpected token contract');
  }
  return { authorization: `Bearer ${value.access_token}`, ttlSeconds: value.expires_in };
}

const root = 'https://api.example.test/ords/lab/';
const request = tokenRequest(root, 'demo:client', 'demo secret+');
assert.equal(request.url, root + 'oauth/token');
assert.equal(request.method, 'POST');
assert.equal(request.body, 'grant_type=client_credentials');
assert.equal(Buffer.from(request.headers.Authorization.slice(6), 'base64').toString(),
  'demo%3Aclient:demo+secret%2B');
assert.throws(() => tokenRequest('http://api.example.test/ords/lab/', 'id', 'secret'));
assert.throws(() => tokenRequest(root.slice(0, -1), 'id', 'secret'));

const fixture = { access_token: 'opaque_demo-token..', token_type: 'bearer', expires_in: 60 };
const parse = value => tokenResponse(200, 'application/json; charset=utf-8', JSON.stringify(value));
assert.deepEqual(parse(fixture), { authorization: 'Bearer opaque_demo-token..', ttlSeconds: 60 });
assert.throws(() => parse({ ...fixture, expires_in: 0 }));
assert.throws(() => parse({ ...fixture, token_type: 'mac' }));
assert.throws(() => parse({ ...fixture, access_token: 'bad' + String.fromCharCode(10) }));
assert.throws(() => parse({ ...fixture, access_token: 'bad\r\nheader' }));
assert.throws(() => tokenResponse(200, 'text/html', '<h1>Login</h1>'));
assert.throws(() => tokenResponse(200, 'application/json', '{'));
assert.throws(() => tokenResponse(401, 'application/json', 'private diagnostic'),
  { message: 'Token HTTP 401' });
console.log('14 assertions passed; no network requests made.');
console.log('POST ' + request.url);
console.log('Authorization: [redacted]; expected fixture lifetime: 60 seconds.');
```

Run it from the file's directory:

```shell
node ords-token-contract.cjs
```

Expected output: fourteen assertions passed, the illustrative token endpoint, and a redacted authorization summary with a 60-second fixture lifetime. All fourteen assertions passed in the local run; no Oracle session, token exchange or HTTP request was performed.

## Read what each check proves

The URL checks catch HTTP, URL credentials, a query or fragment, and a missing trailing slash. The final condition matters because resolving a relative path against a URL without its trailing slash replaces the final path segment. These are this exercise's stricter input rules, not a complete URL policy or a claim that every OAuth endpoint forbids queries. In a live integration, the approved destination must come from trusted server configuration; HTTPS alone does not make an arbitrary host trustworthy.

The Basic assertion includes a colon in the fake client ID and spaces plus a plus sign in the fake secret. Each credential is form-encoded before the two are joined and Base64-encoded, as specified for OAuth client-password authentication. The test compares the decoded result locally; never print a real authorization header to debug encoding. [RFC 6749, section 2.3.1](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1)

The response parser rejects a non-200 status before reading its body, accepts JSON with a charset parameter, and checks the fields it will actually use. It requires a positive safe-integer `expires_in`. That is a deliberately narrow local contract matching this fixture, not a claim that every OAuth provider must return that field in that representation. A different supported provider contract needs an explicit adapter, not a silent fallback to an invented one-hour lifetime.

The token is treated as opaque: no JWT decoding, no assumption about dot-separated claims, and no extraction of an APEX username. The syntax check permits the Bearer character set and rejects whitespace or line breaks before building a header. It cannot establish the token's authenticity, expiry or permissions; the resource server must validate it. [Bearer token syntax](https://datatracker.ietf.org/doc/html/rfc6750#section-2.1)

## A token is not an authorization test

For ORDS 26.3, client lifecycle APIs belong to `ORDS_SECURITY` or its administrative counterpart. The legacy `OAUTH` and `OAUTH_ADMIN` packages were deprecated in 24.3 and desupported from 25.3; do not copy an old registration script unchanged. [Oracle lifecycle note](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/OAUTH-reference.html)

Review the protected resource and required roles separately from successful token issuance. The current package reference documents `ORDS_SECURITY.GRANT_CLIENT_ROLE`; directly granted client roles and `p_privilege_names` serve distinct authorization paths. An empty privilege-name list alone does not prove denial. [ORDS_SECURITY reference](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/ords_security-pl-sql-package-reference.html)

Before live testing, have an administrator provision a dedicated lab schema, a protected read-only endpoint returning synthetic data, and a least-privilege confidential client using the installed release's supported APIs. Keep the client secret in server-side secret storage. This article intentionally does not install, alter or grant access on a database.

## Move from fixtures to an acceptance test

In that separately provisioned lab, test the endpoint without a token, with an invalid or expired token, with a valid client that lacks the required permission, and with the intended client. Check actual response status and resource access, not just token issuance. Record the deployment and proxy involved so you can reproduce the observed response.

A live HTTP adapter still needs TLS certificate validation, bounded timeouts, controlled redirect behavior, response-size limits and redacted diagnostics. Do not forward Basic credentials or Bearer headers to a redirect target automatically. Obtain a new token according to expiry policy instead of endlessly retrying the same rejected token. Do not assume this grant provides a refresh token.

Keep an expiry margin and coordinate concurrent refresh attempts if you introduce a cache; do not put tokens in URLs or browser storage for a confidential server integration. Changes to role grants or secrets need their own lifecycle tests. The fourteen checks above verify deterministic request construction and parsing only. They are a useful first layer, and a clearly bounded one.

## References

- [Oracle ORDS 26.3: OAuth flows and token endpoint](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/developing-REST-applications.html)
- [Oracle ORDS 26.3: ORDS_SECURITY package](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/ords_security-pl-sql-package-reference.html)
- [Oracle: legacy OAUTH package lifecycle](https://docs.oracle.com/en/database/oracle/oracle-rest-data-services/26.3/orddg/OAUTH-reference.html)
- [RFC 6749: client authentication](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1)
- [RFC 6750: Bearer header syntax and error semantics](https://datatracker.ietf.org/doc/html/rfc6750)
- [Node.js: assertions](https://nodejs.org/api/assert.html)
- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7506290089006915584/)
