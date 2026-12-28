## Changelog

6.0.8 - 2026-12-28
- Updated translations

6.0.7 - 2026-12-21
- Updated translations

6.0.6 - 2026-12-14
- Updated translations

6.0.5 - 2026-12-07
- Updated translations

6.0.4 - 2026-11-30
- Updated translations

6.0.3 - 2026-11-23
- Updated translations

6.0.2 - 2026-11-16
- Security improvements
- Answered requests with a missing or invalid Slack channel or display format with HTTP 400 from Matomo 6.1.0, instead of HTTP 200 with an error message

6.0.1 - 2026-10-05
- Support rotating the encryption key of the stored Slack OAuth token with the `core:rotate-encryption-keys` console command (available from the Matomo release that introduces it)

6.0.0 - 2026-08-10
- Compatibility with Matomo 6

5.1.0 - 2026-07-13
- Added code to encrypt sensitive values in database to improve security

5.0.4 - 2026-01-05
- Updated Api timeout to 5 seconds and changed log levels

5.0.3 - 2025-11-10
- Updated cover image for marketplace
- Updated screenshot to not include extra plugins

5.0.2 - 2025-10-27
- Update Slack alert message to mention Matomo instance along with idSite

5.0.1 - 2025-10-10
- Fix markReportAsSent method was missing

5.0.0 - 2025-09-29
- Initial release to send scheduled reports and Custom Alerts to a Slack channel 
