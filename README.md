<!-- Generated from the madvognen.dk code after every release. Do not edit: changes are overwritten. -->

# Madvognen API

The public part of the JSON API behind [madvognen.dk](https://madvognen.dk): the endpoints anyone can call, and
the ones a logged-in customer uses to manage recipients, order lunch and pay.

- [API reference](api.md)
- [OpenAPI 3.1 document](openapi.json): import into Postman, Insomnia or a client generator

## Basics

- Base URL: `https://madvognen.dk/api`. JSON in, JSON out. Amounts are in DKK unless a field says øre.
- This is the API **of the madvognen.dk web app**, documented for transparency. It has no API keys or
  tokens: it uses the site's session cookie and CSRF protection (`X-CSRF-TOKEN` / `X-XSRF-TOKEN`), and
  cross-origin requests from other sites are not allowed.
- `POST /api/auth/login` (phone + PIN) starts the session.
- Customer endpoints only ever act on the logged-in customer's own recipients, orders and wallet.
- Login, PIN reset and registration are rate-limited; expect `429` when you go too fast.

This repository is updated automatically after every release of madvognen.dk.
