# Phone Integration By NETGSM

Phone Integration By NETGSM is an Invision Community application by Deschutes Design Group LLC that adds SMS phone verification and text messaging through the [NETGSM](https://www.netgsm.com.tr) SMS API. When it is enabled, new members verify their account with a code sent to their phone instead of the default email validation. The application can also send password reset links and birthday messages by SMS, and lets administrators send text messages to members.

## Features

- Phone verification at registration: members enter their phone number, receive a six-digit code by SMS, and confirm it to validate their account. This replaces Invision Community's email validation.
- Phone number validation and international formatting with libphonenumber, with a configurable default country.
- A phone number page in the member's account settings, and a phone number field on the AdminCP member edit form.
- Optional password reset by SMS: members can request a password reset link sent to their verified phone number, or choose to reset by email instead.
- Optional re-verification of the phone number after a member changes their password.
- Optional daily birthday text message to members with a verified phone number.
- AdminCP **Registrations** list to view, verify, unverify, and delete phone registrations.
- AdminCP **Messages** log of every text message sent, with the option to send a new message to selected members or to all members with a saved phone number.
- Per-phone-number rate limiting of SMS sends when the community uses Redis.
- NETGSM credentials are stored encrypted.

## Requirements

- Invision Community 4 (the app uses the 4.x application and hook system).
- PHP 8.0 or later.
- A [NETGSM](https://www.netgsm.com.tr) account with SMS API access: your usercode, password, and an approved sender name (message header).
- Optional: Redis configured as the Invision Community data storage method, with "Use Redis to reduce MySQL overhead" enabled, for rate limiting.

## Installation

1. Get the application from Deschutes Design Group LLC.
2. In the AdminCP, go to **System > Site Features > Applications** and install the application's `.tar` file.

## Configuration

In the AdminCP, go to **NETGSM > System > Settings**:

- **System**
  - **NETGSM Settings**: Usercode, Password, Sender Name, and the default country used when parsing phone numbers.
  - **Rate Limiter**: the number of SMS API calls allowed per phone number per minute (default 100). Requires Redis.
- **Registration**: enable phone verification at registration, and set the verification text message. `{code}` is replaced with the verification code.
- **Birthday Text**: enable the birthday text and set its message. Requires registration verification to be enabled.
- **Password**
  - **Change Password**: require members to verify their phone number again after changing their password in the account settings.
  - **Lost Password**: enable password reset by SMS and set the message. `{url}` is replaced with the reset link. Requires registration verification to be enabled.

Phone registrations are managed under **NETGSM > System > Registrations**, and sent messages under **NETGSM > System > Messages**.

## Support

For support, visit [https://deschutesdesigngroup.com](https://deschutesdesigngroup.com).

## License

This is source-available software, free to use. You may install and run it on your own sites and contribute improvements back through issues and pull requests. You may not copy, redistribute, resell, or use any part of it in other works without written permission from Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md) for the full terms.
