# AT YOUR OWN RISK!

Firstly this is "at your own risk", this patches the pfSense UI, to allow it to show non-official packages. It also downloads the certificate from the package repo, as well as the necessary configuration that tells the package manager to include this repository. 

### pfSense 2.6.0 

Ths repo is for the 2.6.x (or devel) branch of pfSense. it follows that repository except provides more up to date builds, depending on how long it takes Netgate to accept new features and changes into their repository. 



### amd64
```
curl -s https://packages.mced.tech/install/install_repo_devel.sh | sh
```
### armv7
```
curl -s https://packages.mced.tech/install/install_repo_armv7_devel.sh | sh
```

Remove Repo 

```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```

***
### pfsense 2.5.1

Use this repo for 2.5.1 ports repo of pfSense. it follows that repository except provides more up to date pfSense WireGuard package builds. We will provide builds until netgate start supporting the 2.5.x branch 
### amd64
```
curl -s https://packages.mced.tech/install/install_repo_251.sh | sh
```
### armv7
```
curl -s https://packages.mced.tech/install/install_repo_armv7_251.sh | sh
```
Remove Repo 
```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```

***


## Method

The ease method is to goto 

`Diagnostics->Command Prompt->Execute Shell Command` paste in the command above and click on execute. Both to install and remove a repo. 



