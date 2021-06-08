# AT YOUR OWN RISK!

Firstly this is "at your own risk", this patches the pfSense UI, to allow it to show non-official packages. It also downloads the certificate from the package repo, as well as the necessary configuration that tells the package manager to include this repository. 

Before starting make sure you uninstall any existing packages that might be older coming from the the netgate repo

```
pkf remove pfSense-pkg-WireGuard
```

### pfSense 2.6.0 (devel)

Ths repo is for the 2.6.x (or devel) branch of pfSense. it follows that repository except provides more up to date builds, depending on how long it takes Netgate to accept new features and changes into their repository. 

```
curl -s https://packages.mced.tech/install/install_repo_devel.sh | sh
```


***
### pfsense 2.5.1

Use this repo for 2.5.1 ports repo of pfSense. it follows that repository except provides more up to date pfSense WireGuard package builds. We will provide builds until netgate start supporting the 2.5.x branch 

```
curl -s https://packages.mced.tech/install/install_repo_251.sh | sh
```

***
### pfsense 2.5.2

Use this repo for 2.5.1 ports repo of pfSense. it follows that repository except provides more up to date pfSense WireGuard package builds. We will provide builds until netgate start supporting the 2.5.x branch 

```
curl -s https://packages.mced.tech/install/install_repo_252.sh | sh
```

***


### Remove Repo 
```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```


## Easy Method

The ease method is to goto 

`Diagnostics->Command Prompt->Execute Shell Command` paste in the command above and click on execute. Both to install and remove a repo. Once the repo is installed, goto `System->Package Manager->Available Packages` and WireGuard should be installable. 

## Script Details

```
#!/bin/sh
CURL=/usr/local/bin/curl
ARCH=`uname -m`
KEY=https://packages.mced.tech/install/poudriere.cert
REPO=https://packages.mced.tech/packages/freebsd_12-2_${ARCH}-ng_ports_251
KEY_LOC=/usr/local/etc/ssl/wireguard.crt
PATCH_LOC=https://packages.mced.tech/install/25_unofficial_packages_list.patch
$CURL -s $KEY -o $KEY_LOC
$CURL -s $PATCH_LOC -o /tmp/pkg.patch
patch -p0 --ignore-whitespace < /tmp/pkg.patch
REPO_OUTPUT="FreeBSD: { enabled: no } 
Unofficial: { url: \"$REPO\", 
mirror_type: \"http\" ,
signature_type: \"pubkey\",
pubkey: \"$KEY_LOC\",
enabled: yes}"
echo $REPO_OUTPUT > /usr/local/etc/pkg/repos/WireGuard.conf
pkg update

```

### Patch Details - This allows the UI to show non-official packages to the use so it allows GUI based installation


```
--- /etc/inc/pkg-utils.orig.inc 2021-02-18 11:18:07.356449000 -0300
+++ /etc/inc/pkg-utils.inc      2021-02-18 15:26:41.486078000 -0300
@@ -402,7 +402,7 @@
        if ($base_packages) {
                $repo_param = "";
        } else {
-               $repo_param = "-r {$g['product_name']}";
+               $repo_param = "";
        }

        /*
@@ -499,7 +499,7 @@
                            $err);
                        if (!$base_packages &&
                            rtrim($out) != $g['product_name']) {
-                               continue;
+                               //continue;
                        }

                        $pkg_info['installed'] = true;
```


