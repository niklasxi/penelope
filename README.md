<div align="center">
  <img src="./penelope-transparent.png" width="160" height="160" alt="Penelope logo">
  <h1>Penelope</h1>
</div>

A Python shell handler for authorized security testing and CTFs. It handles interactive sessions, terminal resizing, logging and file transfers. Runs on Linux, macOS and FreeBSD with Python 3.6+.

## Get started

```sh
git clone https://github.com/niklasxi/penelope.git
cd penelope
python3 penelope.py -a
```

This starts a listener on port **4444** and displays sample connection commands. Run a displayed command on a system you are authorized to test.

## Quick commands

Run these from the cloned repository. Replace the example interface, host and user with yours.

Listen on a different port:

```sh
python3 penelope.py -p 5555 -a
```

Listen on a specific interface:

```sh
python3 penelope.py -i eth0 -p 5555 -a
```

Connect to a bind shell:

```sh
python3 penelope.py -c target -p 3333
```

Open a session using existing SSH access:

```sh
python3 penelope.py ssh user@target
```

Show all options:

```sh
python3 penelope.py --help
```

Session logs can contain credentials. Keep them private.

Original project by [brightio](https://github.com/brightio/penelope) · Fork by niklasxi · [GPL-3.0-or-later](LICENSE)
