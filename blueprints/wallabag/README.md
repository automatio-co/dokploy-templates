# wallabag

Runs [wallabag](https://wallabag.org/) 2.6.19 with MariaDB 11.8.

## First run

The first start makes the database and the owner's account before the site is
reachable; it takes a minute or two. Sign in with `WALLABAG_ADMIN_USERNAME`
(`admin`) and the generated `WALLABAG_ADMIN_PASSWORD` from the environment
settings, then put your own address and password in the configuration page.

## Good to know

- Nobody can sign up; the owner adds people.
- For the phone apps, browser extensions and e-readers, make a client under
  "API clients management".
- Mail is not set up. To send any, put your server in
  `SYMFONY__ENV__MAILER_DSN` (for example `smtp://user:password@host:587`) and
  your sender in `SYMFONY__ENV__FROM_EMAIL`.
- Articles are in the `wallabag-db` volume and pictures in `wallabag-images`.
  `wallabag-data` holds the key for the site passwords you save in wallabag.
