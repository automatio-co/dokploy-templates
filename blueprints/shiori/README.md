# Shiori

Runs [Shiori](https://github.com/go-shiori/shiori) with SQLite.

## First run

Shiori creates its first account with a name and password that stand in its
manual. The first start changes both before the site is reachable. Sign in
with `SHIORI_ADMIN_USERNAME` (`admin`) and the generated
`SHIORI_ADMIN_PASSWORD` from the environment settings.

## Version

The image is `v1.8.0-5-g9a9a426`, published by the makers: release 1.8.0 plus
five changes, one of which stops an ordinary user from making himself an
owner. Move to the next release once it is out.

## Good to know

- A bookmark is private unless "Make bookmark publicly available" is on.
- The database, page copies and pictures are in the `shiori-data` volume.
