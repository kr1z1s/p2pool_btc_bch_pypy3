# p2pool BTC / BCH (Python 3 / PyPy 3)

Python 3 port of the P2Pool share-chain mining pool engine for **Bitcoin (BTC)** and **Bitcoin Cash (BCH)**. Both networks are supported by the same source tree; the active coin is selected with `--net`.

This repository is the cleaned initial revision of our p2pool BTC/BCH code base. It contains the pool engine, share-chain protocol, Stratum server, web/API endpoints, network profiles and the bundled c2pool web dashboard (`web-static/`). Runtime data (`data/`), node wallets and private deployment configuration are not included.

## Supported networks

| Network | `--net` | Sharechain P2P | Stratum / web | Notes |
|---|---|---:|---:|---|
| Bitcoin | `bitcoin` | 9335 | 9334 | SegWit; V36 share type enabled, taproot payout addresses supported after V36 activation |
| Bitcoin Cash | `bitcoincash` | 9349 | 9338 | V35 share chain by default; V36 switchover is held by a 101% threshold in this revision |

### Bitcoin Cash V36 switchover note

`p2pool/networks/bitcoincash.py` sets:

```python
V36_SWITCHOVER_THRESHOLD_PERCENT = 101
```

This intentionally prevents the BCH share chain from upgrading to the V36 share format while the format is being reconciled with other implementations. After reconciliation, set it to `95` (or remove the setting to use the normal 95% threshold) and restart the BCH pool. BTC uses the normal 95% threshold.

## Requirements

- Linux x86_64 (the engine is pure Python and should also run on other POSIX systems).
- **Python 3.10+**, with **PyPy 3.10** recommended for production (the tested runtime is PyPy 3.10.16, Twisted 26.10.0).
- A fully synced daemon for the chosen coin:
  - Bitcoin Core (`bitcoind`) for BTC — mainnet RPC port 8332, P2P 8333.
  - Bitcoin Cash Node (`bitcoind`) for BCH — mainnet RPC port 8332, P2P 8333.
- An RPC account in the daemon configuration. The daemon must allow `getblocktemplate` and normal RPC calls; `txindex` is not required.

### Install the Python dependencies

Example for an Ubuntu/Debian host using a standalone PyPy 3.10 build:

```bash
sudo apt-get update
sudo apt-get install -y gcc make git libssl-dev pkg-config
# Install PyPy 3.10 (or use your distribution's pypy3 if it is Python 3.10+)
# Example: unpack a pypy3.10-v7.3.x-linux64 archive and put it on PATH.
pypy3 -m ensurepip
pypy3 -m pip install --upgrade pip
pypy3 -m pip install -r requirements.txt
```

`requirements.txt` lists `Twisted`, `argparse` and `pyOpenSSL`. The vendored `SOAPpy`, `wstools` and `nattraverso` directories are used directly from this tree; no extra installation is needed.

Quick syntax check:

```bash
pypy3 -m compileall -q p2pool
```

## Native libraries and coin PoW

| Coin | `--net` | PoW hash | Native PoW library |
|---|---|---|---|
| Bitcoin | `bitcoin` | SHA-256d (pure Python `p2pool.bitcoin.data.hash256`) | none |
| Bitcoin Cash | `bitcoincash` | SHA-256d (pure Python `p2pool.bitcoin.data.hash256`) | none |

No coin-specific PoW `.so` is needed for Bitcoin or Bitcoin Cash. The only
native build in this repository is the optional fast-crypto helper
`p2pool/util/p2pool_fast.c` → `p2pool/util/libp2pool_fast.so`
(SHA-256d / Merkle / tx-parse acceleration, not PoW):

```bash
./build_native.sh
```

Requirements: `gcc`, `make`, `libssl-dev`. `*.so` outputs are git-ignored and
must be rebuilt on each machine. Details: [`p2pool/util/README.md`](p2pool/util/README.md).

## Daemon configuration

### Bitcoin Core (`bitcoind`)

`~/.bitcoin/bitcoin.conf` (or a path passed with `--bitcoind-config-path`):

```ini
server=1
rpcuser=poolrpc
rpcpassword=change-this-to-a-long-random-password
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8332
port=8333
```

Start `bitcoind` and wait until it is fully synced:

```bash
bitcoind -daemon
bitcoin-cli getblockchaininfo
```

### Bitcoin Cash Node (`bitcoind`)

`~/.bitcoin/bitcoin.conf` (BCHN uses the same config location/name by default):

```ini
server=1
rpcuser=poolrpc
rpcpassword=change-this-to-a-long-random-password
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8332
port=8333
```

Start BCHN `bitcoind` and verify `getblockchaininfo`.

> Do not expose the daemon RPC port to the internet. Use a long random RPC password and firewall rules.

## Launching the pools

Run each network as its own process with a separate `--datadir`. The examples below use a dedicated unprivileged user and the daemon config file for RPC credentials.

### Bitcoin

```bash
pypy3 run_p2pool.py \
  --net bitcoin \
  -a bc1qyourpayoutaddress \
  --give-author 0 \
  --fee 1 \
  --no-bugreport \
  --disable-upnp \
  --datadir /var/lib/p2pool-btc \
  --bitcoind-config-path /home/pool/.bitcoin/bitcoin.conf \
  --p2pool-port 9335 \
  --worker-port 0.0.0.0:9334
```

- Stratum endpoint: `stratum+tcp://YOUR_HOST:9334`
- c2pool dashboard and JSON API: `http://YOUR_HOST:9334/static/dashboard.html` (JSON: `/local_stats`, `/global_stats`, `/stratum_stats`, `/merged_stats`).

### Bitcoin Cash

```bash
pypy3 run_p2pool.py \
  --net bitcoincash \
  -a bitcoincash:qyourpayoutaddress \
  --give-author 0 \
  --fee 1 \
  --no-bugreport \
  --disable-upnp \
  --datadir /var/lib/p2pool-bch \
  --bitcoind-config-path /home/pool/.bitcoin/bitcoin.conf \
  --p2pool-port 9349 \
  --worker-port 0.0.0.0:9338
```

- Stratum endpoint: `stratum+tcp://YOUR_HOST:9338`
- c2pool dashboard and JSON API: `http://YOUR_HOST:9338/static/dashboard.html`.

### Miner configuration

Point the miner at the Stratum endpoint and use the payout address as the Stratum username. A worker suffix may be appended after a dot, for example `bc1qyourpayoutaddress.rig1`. The password can be anything (`x`).

For a pool operator charging a fee, `--fee 1` means 1% of the reward credited to the miner address; miners still mine to their own addresses.

### Multiple instances / private peers

Run BTC and BCH in separate `--datadir` directories and do not share the same ports. To connect a private node to another p2pool node, add:

```bash
-n OTHER_HOST:9335    # for BTC (use 9349 for BCH)
```

Enable `PERSIST = True` in the network profile for production share-chain persistence (already enabled for BTC and BCH). First startup may take time while the share chain is downloaded from peers.

## Running as a service

A minimal `systemd` unit (adjust paths, user and coin):

```ini
[Unit]
Description=P2Pool BTC
After=network-online.target
Wants=network-online.target

[Service]
User=p2pool
Group=p2pool
WorkingDirectory=/opt/p2pool-btc-bch
ExecStart=/usr/local/bin/pypy3 run_p2pool.py --net bitcoin -a bc1qyourpayoutaddress --give-author 0 --fee 1 --no-bugreport --disable-upnp --datadir /var/lib/p2pool-btc --bitcoind-config-path /home/pool/.bitcoin/bitcoin.conf --p2pool-port 9335 --worker-port 0.0.0.0:9334
Restart=on-failure
RestartSec=10
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now p2pool-btc
sudo journalctl -u p2pool-btc -f
```

Open the Stratum/worker port and, if you want public share-chain peers, the p2pool P2P port in the firewall. Do not open the daemon RPC port.

## Command-line options

Run `pypy3 run_p2pool.py --help` for the full list. Common options:

- `--net NET` — network profile (`bitcoin` or `bitcoincash`).
- `-a, --address ADDRESS` — pool payout address (or `dynamic` to use rotating daemon addresses).
- `--datadir DIR` — share-chain and log directory.
- `--bitcoind-config-path FILE`, `--bitcoind-address HOST`, `--bitcoind-rpc-port PORT`, `--bitcoind-p2p-port PORT` — daemon connection settings. Credentials can be read from `bitcoin.conf` or passed as the two trailing positional arguments (`rpcuser rpcpassword`).
- `--p2pool-port PORT`, `-n/--p2pool-node ADDR[:PORT]` — share-chain P2P listener and peers.
- `--worker-port [ADDR:]PORT` — Stratum/web listener.
- `--fee PERCENT`, `--give-author PERCENT` — operator fee and upstream donation.
- `--coinbtext TEXT` — optional coinbase tag.
- `--merged URL` — optional standard P2Pool merged-mining RPC URL (a `getauxblock`-compatible daemon): `--merged http://rpcuser:rpcpassword@127.0.0.1:PORT/`.
- `--disable-upnp`, `--no-bugreport`, `--debug`, `--logfile FILE`.

## Layout

- `run_p2pool.py` — entry point.
- `p2pool/` — Python engine:
  - `p2pool/bitcoin/` — Bitcoin-family protocol primitives, address/script code, Stratum, worker interface and P2P;
  - `p2pool/networks/` — share-chain profiles (`bitcoin.py`, `bitcoincash.py`, etc.);
  - `p2pool/bitcoin/networks/` — parent coin network parameters;
  - `p2pool/data.py`, `work.py`, `node.py`, `web.py`, `web_ext.py` — share types, work generation and web API;
  - `p2pool/test/` — unit tests for the V36/eCash/daemon compatibility code.
- `web-static/` — c2pool dashboard interface (the only bundled web interface).
- `conf/`, `dev/`, `SOAPpy/`, `wstools/`, `nattraverso/` — upstream P2Pool support files.

## Security notes

- Keep `bitcoind` RPC bound to localhost and protect `bitcoin.conf` with mode `600`.
- Run p2pool as a dedicated non-root user.
- Use `--bitcoind-config-path` rather than putting RPC passwords on the process command line where other local users can read them.
- Back up `--datadir` if you need to preserve share-chain history; it is not required for recovering funds.

## License

The original P2Pool code is distributed under the GNU General Public License v3 (see `COPYING`). Portions added for Python 3/PyPy compatibility, the unified network profiles and V36 share support follow the same license.
## Credits

Original P2Pool was created by **forrestv**. Significant contributions and maintenance were made by **veqtrus**, **Robert LeBlanc** and **jtoomim**. Thanks to **frstrtr** for the P2Pool work and for **c2pool**; the c2pool dashboard/API interface and V36-compatible share formats are used in this repository. Thanks also to all upstream P2Pool, c2pool and miner-software contributors.


## What is different from the original P2Pool pools

This is a Python 3 / PyPy 3 port of the original P2Pool code base with a unified BTC/BCH engine. The main differences from the upstream Python 2 P2Pool trees:

- **Fast block-template parsing and low-latency work generation**: modern `getblocktemplate` responses with transaction dictionaries are consumed directly as raw dicts (no Python transaction unpack/re-serialization on the hot path); transaction-id hashes are cached in `txidcache` (rolling 30-minute cache), and parsed template/transaction maps are cached per work template (`_template_cache` in `work.py`) so repeated miner requests and new work do not rebuild the full transaction map each time (with optional native `fastcrypto` merkle acceleration in the Bitcoin-family trees). Together with low-latency stratum socket handling and fresh-work keepalive, this reduces work-generation latency, stale/DOA shares and orphan blocks.
- **Python 3 / PyPy 3**: the full engine, network profiles, address/script code and tests were ported to Python 3.10/PyPy; configuration, RPC wrappers and P2P/Stratum serialization use `bytes` correctly.
- **Unified BTC + BCH tree**: one source tree contains both `bitcoin` and `bitcoincash` profiles; the only runtime differences are network parameters and a SegWit guard in `node.py` for Bitcoin. BCH V36 switchover is held by `V36_SWITCHOVER_THRESHOLD_PERCENT = 101` in `bitcoincash.py` until the V36 share format is aligned with other nodes.
- **V36 share format**: `V36Share`, dynamic share types, taproot/bech32m payout support after V36 activation, and updated protocol version negotiation (`MINIMUM_PROTOCOL_VERSION`/`P2P_PROTOCOL_VERSION` 3503).
- **c2pool-compatible web/API**: the bundled `web-static` is the c2pool dashboard; `web_ext.py` adds c2pool-compatible endpoints (`/api/pools`, `/api/node_topology`, `/sharechain/*`, `/merged_stats`, `/pplns`, `/v36_status`, `/best_share`, `/node_info`, etc.) alongside the normal P2Pool JSON API. Includes low-height stats fallbacks and the `miner` field in `/recent_blocks`.
- **Stratum/ASIC improvements**: `clean_jobs` is true only when parent block work changes; vardiff adjusts only on accepted shares; idle downshift with a floor (0.001) for small/idle miners; `mining.suggest_difficulty` only lowers difficulty; new-job keepalive; integer difficulty formatting for embedded/ASIC miners.
- **Daemon compatibility**: support for newer Bitcoin Core/BCHN RPC responses (GBT tx dictionaries, weight/txid handling), required softfork checks, P2P version handling and P2SH32/bech32m address validation.
- **Safety/validation**: stricter payout-address validation (invalid miner addresses are not silently redirected), V36/legacy network-specific share-type checks, unified tests (`test_ecash`, `test_unified`, `test_daemon_compat`).
- **Bootstrap list**: includes our four public nodes (`p2p-spb.xyz`, `ekb.p2p-spb.xyz`, `usa.p2p-spb.xyz`, `rov.p2p-spb.xyz`) and the applicable c2pool seeds (`btc.voidbind.com:9333`, `bch.voidbind.com`).
