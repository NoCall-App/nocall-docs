<p align="center"><a href="https://nocall.io"><img src="https://nocall.io/branding/nocall-n-64.png" alt="NoCall logo" width="64" height="64"></a></p>

# NoCall documentation: phone number lookup, spam call checker and API

**English** · [Español](README.es.md)

[NoCall](https://nocall.io/en) tells you who is calling. Search a phone number to see community reports, its risk score and comments, or check a suspicious text message, link, QR code or email. The same checks are available to developers through a REST API.

This repository is a readable copy of the [official NoCall documentation](https://nocall.io/en/documentation): a guide for every tool, plus the API reference.

**[Look up a number](https://nocall.io/en)** · **[App Store](https://apps.apple.com/es/app/id6758396832)** · **[Google Play](https://play.google.com/store/apps/details?id=com.bytewall.nocall)** · **[API reference](docs/api/api.md)**

## What you can do with NoCall

- **Find out who called you:** [look up an unknown number](docs/calls-numbers/who-is-calling-me.md) and read what other people reported.
- **Check a suspicious text:** [see whether an SMS looks like a scam](docs/sms-messages/check-if-a-text-message-is-a-scam.md).
- **Spot missed-call scams:** [run a wangiri check](docs/calls-numbers/wangiri-check-is-this-missed-call-a-scam.md) before calling back.
- **Block spam calls:** the iPhone and Android app identifies known spam calls, and Pro blocks them automatically.
- **Build it into your product:** call the [NoCall API](docs/get-started/api-quickstart.md) from your server.

## API quick example

Create an API key in your NoCall account, then look up a number:

```bash
REQUEST_ID="$(uuidgen)" &&
curl --request POST 'https://api.nocall.io/v2/who-calls' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+12025550123","country":"US"}'
```

Each completed call costs 1 credit. Keep the key on your server and never commit it to a repository. Python and JavaScript examples are in each guide, and the machine-readable spec is at [api.nocall.io/v1/data/openapi.json](https://api.nocall.io/v1/data/openapi.json).

## All guides

### Get started

- [Quickstart](docs/get-started/quickstart.md)
- [API quickstart](docs/get-started/api-quickstart.md)

### API

- [API reference](docs/api/api.md)

### Calls & numbers

- [Who is calling me?](docs/calls-numbers/who-is-calling-me.md)
- [Has my number been leaked?](docs/calls-numbers/has-my-number-been-leaked.md)
- [Phone intelligence](docs/calls-numbers/phone-intelligence.md)
- [Phone risk](docs/calls-numbers/phone-risk.md)
- [Carrier lookup](docs/calls-numbers/carrier-lookup.md)
- [Verified business reverse lookup](docs/calls-numbers/verified-business-reverse-lookup.md)
- [Phone number formats](docs/calls-numbers/phone-number-formats.md)
- [How much does it cost to call back?](docs/calls-numbers/how-much-does-it-cost-to-call-back.md)
- [Where is this area code from?](docs/calls-numbers/where-is-this-area-code-from.md)
- [Phone number validator and formatter](docs/calls-numbers/phone-number-validator-and-formatter.md)
- [Is it a mobile or a landline?](docs/calls-numbers/is-it-a-mobile-or-a-landline.md)
- [Is it a premium-rate number?](docs/calls-numbers/is-it-a-premium-rate-number.md)
- [Wangiri check: is this missed call a scam?](docs/calls-numbers/wangiri-check-is-this-missed-call-a-scam.md)
- [Is this sales call legal?](docs/calls-numbers/is-this-sales-call-legal.md)
- [Research a number with AI](docs/calls-numbers/research-a-number-with-ai.md)
- [Asked to dial a code?](docs/calls-numbers/asked-to-dial-a-code.md)
- [Is this call a scam?](docs/calls-numbers/is-this-call-a-scam.md)

### SMS & messages

- [Check if a text message is a scam](docs/sms-messages/check-if-a-text-message-is-a-scam.md)
- [Is this text from a brand real?](docs/sms-messages/is-this-text-from-a-brand-real.md)
- [Who sent me this text?](docs/sms-messages/who-sent-me-this-text.md)
- [Asked for a code sent by SMS?](docs/sms-messages/asked-for-a-code-sent-by-sms.md)
- [Where to report a scam text](docs/sms-messages/where-to-report-a-scam-text.md)
- [Remove your data from a text](docs/sms-messages/remove-your-data-from-a-text.md)
- [Should I call the number in this message?](docs/sms-messages/should-i-call-the-number-in-this-message.md)
- [SMS scam campaigns](docs/sms-messages/sms-scam-campaigns.md)
- [SMS spam filter](docs/sms-messages/sms-spam-filter.md)
- [What is smishing?](docs/sms-messages/what-is-smishing.md)

### Directories

- [Prefixes](docs/directories/prefixes.md)
- [Operators](docs/directories/operators.md)
- [International codes](docs/directories/international-codes.md)
- [Spam numbers](docs/directories/spam-numbers.md)
- [Insights](docs/directories/insights.md)

### Links, websites & email

- [Check a link](docs/links-websites-email/check-a-link.md)
- [Is this website legit?](docs/links-websites-email/is-this-website-legit.md)
- [How old is this website?](docs/links-websites-email/how-old-is-this-website.md)
- [Domain popularity check](docs/links-websites-email/domain-popularity-check.md)
- [SSL certificate check](docs/links-websites-email/ssl-certificate-check.md)
- [IP address lookup](docs/links-websites-email/ip-address-lookup.md)
- [Safety tools](docs/links-websites-email/safety-tools.md)
- [Is this QR code safe?](docs/links-websites-email/is-this-qr-code-safe.md)
- [Is this email real?](docs/links-websites-email/is-this-email-real.md)

### Email & domains

- [MX record lookup](docs/email-domains/mx-record-lookup.md)
- [SPF record checker](docs/email-domains/spf-record-checker.md)
- [DMARC checker](docs/email-domains/dmarc-checker.md)
- [DKIM checker](docs/email-domains/dkim-checker.md)
- [Email address checker](docs/email-domains/email-address-checker.md)

## Good to know

Results combine community reports and automated analysis. They can be incomplete or out of date, and they are not a verified accusation against the owner of a number.

## Support

- Website: [nocall.io](https://nocall.io)
- Questions: [FAQ](https://nocall.io/en/faq)
- Email: [support@nocall.io](mailto:support@nocall.io)

The version on [nocall.io](https://nocall.io/en/documentation) is the official one and may be newer than this copy.

© Byteguard Sociedad Limitada. All rights reserved.
