Some Random notes. 

moving from wireguard to ports repo
```
cd pfSense-pkg-WireGuard/src
git archive devel  | tar -x -C $WORKDIR/FreeBSD-ports/net/pfSense-pkg-WireGuard
```

## Installation

### pfSense 2.5.1  - `packages.mced.tech` repository installation
Install Repo `curl -s https://packages.mced.tech/install/install_repo.sh | sh`

Remove Repo `curl -s https://packages.mced.tech/install/remove_repo.sh | sh`