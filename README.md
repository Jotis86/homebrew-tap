# Jotis86 Tap

Homebrew formulae for my command-line tools.

## naturgy

A JSON-first CLI for **your own** Naturgy España account: supplies, consumption, readings,
invoices, debt, cases and the virtual battery, over the Área Clientes "Omega" API. Every command
writes JSON to stdout.

```bash
brew install Jotis86/tap/naturgy
naturgy --version
naturgy auth login
naturgy supplies
```

Source: <https://github.com/Jotis86/naturgy_cli> · PyPI: <https://pypi.org/project/naturgy-cli/>

This is an unofficial client of an undocumented API. It is not affiliated with or endorsed by
Naturgy, and you should use it only with your own account.

## dgt

A JSON CLI for Spanish traffic data: incidents, low-emission zones and routes. No API key needed.

```bash
brew install Jotis86/tap/dgt
dgt viaje --ruta AP-9
```

Source: <https://github.com/Jotis86/dgt_cli> · PyPI: <https://pypi.org/project/dgt-cli/>

Unofficial, not affiliated with the DGT.

## correos

A read-only JSON CLI for Correos (Spain): parcel tracking, postcodes, post offices, Citypaq lockers
and mailboxes, with change alerts for your parcels. No account or API key needed.

```bash
brew install Jotis86/tap/correos
correos seguir PQ0TST0000000000000001X
correos oficinas 36201 --abierta-ahora
```

Source: <https://github.com/Jotis86/correos-cli> · PyPI: <https://pypi.org/project/correos-cli/>

Unofficial, not affiliated with Sociedad Estatal Correos y Telégrafos.

## oposiciones

A read-only JSON CLI for public-sector job openings in Spain, from the BOE and the PAG: search,
deadlines, calendar and favourites. No account or API key needed.

```bash
brew install Jotis86/tap/oposiciones
oposiciones nuevas
oposiciones buscar administrativo --abiertas
```

The first run downloads the data and takes 1-2 minutes.

Source: <https://github.com/Jotis86/oposiciones_cli> · PyPI: <https://pypi.org/project/oposiciones-cli/>

Unofficial, not affiliated with the BOE or the Punto de Acceso General.

## Other formulae

`brew install Jotis86/tap/<formula>`, or `brew tap Jotis86/tap` once and then
`brew install <formula>`.

## Documentation

`brew help`, `man brew`, or the [Homebrew documentation](https://docs.brew.sh).
