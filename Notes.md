Some Random notes. 

moving from wireguard to ports repo
```
cd pfSense-pkg-WireGuard/src
git archive devel  | tar -x -C $WORKDIR/FreeBSD-ports/net/pfSense-pkg-WireGuard
```

## Installation

### pfSense 2.6.0 - `packages.mced.tech` repository installation

Firstly this is "at your own risk", this patches the pfSense UI, to allow it show non-official packages. It also downloads the certificate from the package repo, as well configuration that tells the package manager to include this repository. 

```
curl -s https://packages.mced.tech/install/install_repo_main.sh | sh
```

Remove Repo 

```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```

## pfsense 2.5.1

```
curl -s https://packages.mced.tech/install/install_repo_main.sh | sh
```

Remove Repo 

```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```

