# webtrees

Runs [webtrees](https://webtrees.net/) 2.2.9 with MariaDB 11.8, in the image
[the webtrees site lists for Docker](https://github.com/NathanVaughn/webtrees-docker).

## First run

The first start goes through the setup wizard before the site is reachable.
Sign in with `WT_USER` (`admin`) and the generated `WT_PASS` from the
environment settings, put your own address and password in your account, then
make a family tree or import a GEDCOM file in the control panel.

## Good to know

- webtrees shows a tree to everyone who has the address, with living people
  hidden. To keep it to members only, choose "Show to members"
  under "Show the family tree" in the tree's privacy settings.
- Visitors cannot ask for an account; the owner adds people in the control
  panel.
- Mail is not set up. Add a mail server in the control panel to send any.
- Photos and GEDCOM files are in the `webtrees-data` volume, the rest in
  `webtrees-db`.
