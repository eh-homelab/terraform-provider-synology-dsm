**Before:** an account with two-factor authentication can't be used. Login fails with "two-factor authentication is required for this account", so the provider needs an administrator without 2FA.

**After:** `device_name` and `device_id` (or `SYNOLOGY_DSM_DEVICE_NAME` and `SYNOLOGY_DSM_DEVICE_ID`) sign the account in as a trusted device. You register the device once with a one-time code, and the docs have the command. For accounts without 2FA, the only change is that login is now a POST.

**How**

- `Login()` sends the device when one is set, so the re-login after error 119 works too.
- There is no `otp_code` attribute on purpose. A code works once, but one `terraform apply` signs in twice, for the plan and for the apply.
- Login was a GET, which put the password in the URL. The device ID would have ended up there too.
- The login response is no longer written to the debug log, because it carries the session and, on API v7, the device ID.
- A 403 now says to register a device, or to check the configured one.

**Testing**

- Unit tests, golangci-lint and the docs check pass. `terraform apply` works against a mock DSM that requires the trusted device.
- On a real NAS with DSM 7.1.1 and an administrator that has 2FA on, registering a device worked, and two `plan` runs signed in as that device with no code and read the account back.
- **Not tested on a real NAS:** an `apply`, other DSM versions, and a revoked device.
- The parameters come from acme.sh's `deploy/synology_dsm.sh` and from `py-synologydsm-api`, which Home Assistant uses and which also logs in with POST.

**Worth a look:** if `host` is an `http://` address that DSM redirects to HTTPS, a POST login doesn't survive the redirect, while the GET did. The provider's other POST calls already have that limit.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
