# OpenIDConnect

Garuda-maintained fork of [DockYard OpenIDConnect](https://github.com/dockyard/openid_connect),
a client library for OpenID Connect providers. The fork uses Finch for HTTP;
[mix.exs](mix.exs) defines its dependencies and supported Elixir version.

## Installation

Consume the public Garuda mirror at a release tag:

```elixir
def deps do
  [{:openid_connect, github: "garuda-tunnel/openid_connect", tag: "v2.0.0"}]
end
```

The upstream Hex package is a separate distribution. Development of this fork
happens in a private repository.

## Authorization code flow

Configuration is supplied by the application. Load the client secret from
runtime configuration; never embed it in source or log it.

```elixir
config = %{
  discovery_document_uri: "https://idp.example.net/.well-known/openid-configuration",
  client_id: System.fetch_env!("OIDC_CLIENT_ID"),
  client_secret: System.fetch_env!("OIDC_CLIENT_SECRET"),
  redirect_uri: "https://app.example.net/session",
  response_type: "code",
  scope: "openid email profile"
}

# Generate and retain state/nonce in the initiating user's session first.
{:ok, uri} = OpenIDConnect.authorization_uri(config, %{state: state, nonce: nonce})
```

`authorization_uri/2` returns `{:ok, uri}` or an error, not a bare URI.
Redirect the browser to `uri`. On callback, validate the returned `state`
against the initiating session before exchanging the code:

```elixir
{:ok, tokens} = OpenIDConnect.fetch_tokens(config, %{code: params["code"]})
{:ok, claims} = OpenIDConnect.verify(config, tokens["id_token"])
```

These snippets show successful calls. Handle returned errors in the
application without logging credentials or tokens. `fetch_tokens/2`
requires a parameter map; passing `params["code"]` alone is invalid.

## Verification boundary

[OpenIDConnect.verify/2](lib/openid_connect.ex) verifies a JWS signature
against the discovered keys and checks `exp` and `aud`. The default expiry
leeway is 30 seconds. It does not decrypt an encrypted JWT.

The application must validate the issuer and expected nonce, bind the
callback to the initiating session, and enforce its accepted signing
algorithms. The current verifier takes the algorithm from the token header;
it does not implement an application-specific algorithm allowlist. Use only
trusted discovery URLs and provider metadata.

After these checks, identify the account by issuer and stable subject
(`iss`, `sub`). Email and display names are mutable attributes. Session
creation and storage belong to the application.

## Other API calls

- `OpenIDConnect.fetch_userinfo(config, access_token)` fetches the provider's
  userinfo response.
- `OpenIDConnect.end_session_uri(config, params)` returns the logout URI or
  `{:error, :endpoint_not_set}` when the provider has no logout endpoint.

See [lib/openid_connect.ex](lib/openid_connect.ex) for function contracts and
[test/](test/) for examples. Run `mix deps.get` and `mix test` from the
repository root using a supported Elixir/OTP toolchain.

## Attribution and license

Originally developed by DockYard and contributors, including Brian Cardarella.
See [LICENSE.md](LICENSE.md) for the MIT license and copyright notice.
