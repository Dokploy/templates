# MockServer

Runs [MockServer](https://github.com/mock-server/mockserver) `9.4.0` — an HTTP(S) mock server and proxy for testing APIs. Create expectations through the REST control API or the live dashboard, then point your application at the same domain to receive the mocked responses.

## First run

1. Deploy and open `https://<your-domain>/mockserver/dashboard` for the live dashboard of requests, expectations and logs.
2. Create an expectation, for example with a `PUT` request to `/mockserver/expectation`, then call the mocked path on the same domain.

## Security

**MockServer has no built-in authentication.** Anyone who can reach the domain can create or reset expectations and read recorded requests. Do not expose this template on the public internet without an authenticating reverse proxy, VPN or equivalent access control in front of it.

## Data

Expectations and recorded requests are held in memory and are lost on redeploy; there is no volume. Seed expectations from your test setup if you need them to survive restarts.
