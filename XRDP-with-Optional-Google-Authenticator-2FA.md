## Disclaimer
I'm just a dude on the internet, I have no qualifications on how PAM works OR how secure/insecure this may be.

## Setup
Custom script to check if the .google_authenticator file is present (`/usr/local/bin/pam_verify`).
- Exits 1 when .google_authenticator is present for the PAM_USER or root, otherwise exits 0.
```
#!/usr/bin/env bash
if { [ "${PAM_USER}" = "root" ] && [ -f "/root/.google_authenticator" ]; } || [ -f "/home/${PAM_USER}/.google_authenticator" ]; then
        exit 1
fi
```

PAM configuration for xrdp-sesman (`/etc/pam.d/xrdp-sesman`)
```
#%PAM-1.0
#auth        include     system-remote-login
account     include     system-remote-login
password    include     system-remote-login
session     include     system-remote-login

auth    [success=1 default=ignore]    pam_exec.so                    /usr/local/bin/pam_verify
auth    required                      pam_google_authenticator.so    forward_pass
auth    required                      pam_unix.so                    try_first_pass nullok
```

## Explanation
We are using the custom script `pam_verify` to decide whether to use or skip the pam_google_authenticator.so module.

When a user without .google_authenticator attempts to auth, pam_verify successfully exits 0, pam_exec.so looks at this success and skips the next module (pam_google_authenticator.so) and continues to process pam_unix.so. Since the previous module may or may not be available, we are using `try_first_pass` instead of `use_first_pass`.

When a user with .google_authenticator attempts to auth, pam_verify exits 1, and pam_exec.so uses the default action (`ignore`) and continues to process pam_google_authenticator.so. Since XRDP can't accept a separate entry for password/token, `forward_pass` is used to accept the password+OTP together in the same way as all the other tutorials online.