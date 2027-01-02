# Gitea

Runs [Gitea](https://about.gitea.com/) 29.0.0 with PostgreSQL 18.

## First run

The first start makes the owner's account before the site is reachable. Sign
in with `GITEA_ADMIN_USERNAME` (`admin`) and the generated
`GITEA_ADMIN_PASSWORD` from the environment settings, then put your own address
and password in your settings. Nobody else can register; the owner adds people
under Site Administration.

## Good to know

- Code is pushed and pulled over HTTPS. SSH is switched off, because only the
  web address is open from outside. With two-factor sign-in on, Git asks for an
  access token instead of the password.
- A new repository is public or private as its owner chooses. Everyone who has
  the address can read a public one without signing in.
- Gitea Actions needs a runner, which this template does not include.
- Repositories and uploads are in the `gitea-data` volume, the rest in
  `gitea-db`.
