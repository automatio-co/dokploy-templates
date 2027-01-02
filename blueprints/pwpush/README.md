# Password Pusher

Runs the open-source [Password Pusher](https://github.com/pglombardo/PasswordPusher)
2.21.0 with SQLite.

## First run

The first start makes the owner's account before the site is reachable. Sign
in with `PWPUSH_ADMIN_EMAIL` (`admin@example.com`) and the generated
`PWPUSH_ADMIN_PASSWORD` from the environment settings, then put your own
address and password in your account. No boot code from the logs is needed.

## Good to know

- Only people with an account can push. Everyone who has a link can open it
  until it expires. Set `PWP__ALLOW_ANONYMOUS` to `true` to let anyone push.
- Sign-up is closed (`PWP__DISABLE_SIGNUPS`). Mail is not set up, so people
  cannot reset a password by mail until you add its
  `PWP__MAIL__` settings to the `pwpush` service.
- What people push is encrypted with `PWPUSH_MASTER_KEY`, which is made for
  this server. Keep it with your backup: without it the pushes cannot be read.
- The database and files are in the `pwpush-storage` volume.
