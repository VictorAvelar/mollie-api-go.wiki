# Welcome to Mollie's Go library wiki

## Requirements

To use the Mollie API client, the following things are required:

1. Get yourself a free [Mollie account](https://www.mollie.com/signup). No sign up costs.
    - Now you're ready to use the Mollie API client in test mode.
2. Follow a [few steps](https://www.mollie.com/dashboard/?modal=onboarding) to enable payment methods in live mode, and let us handle the rest.
3. Up-to-date OpenSSL (or other SSL/TLS toolkit)

_For leveraging [Mollie Connect](https://docs.mollie.com/oauth/overview) (advanced use cases only), it is recommended to be familiar with the [OAuth2 protocol](https://datatracker.ietf.org/doc/html/rfc6749)._

## Supported versions

Even though go offers full backwards compatibility, this library will only be concerned about the versions tested and
declared inside the [main workflow](https://github.com/VictorAvelar/mollie-api-go/blob/master/.github/workflows/main.yml) file.

| Version | Supported          |
| ------- | ------------------ |
| < 1.16.x  | :warning:          |
| 1.17.x  | :white_check_mark: |
| 1.18.x  | :white_check_mark: |
| 1.19.x  | :white_check_mark: |
| 1.20.x  | :white_check_mark: |
| master  | :x:                |
