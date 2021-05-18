### pfSense 2.6.0 on amd64

Ths repo is for the 2.6.x (or devel) branch of pfSense. it follows that repository except provides more up to date builds, depending on how long it takes Netgate to accept new features and changes into their repository. 

Firstly this is "at your own risk", this patches the pfSense UI, to allow it show non-official packages. It also downloads the certificate from the package repo, as well configuration that tells the package manager to include this repository. 

```
curl -s https://packages.mced.tech/install/install_repo_main.sh | sh
```
Remove Repo 

```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```
***
### pfsense 2.6.0 on armv7

Ths repo is for the 2.6.x (or devel) branch of pfSense. it follows that repository except provides more up to date builds, depending on how long it takes Netgate to accept new features and changes into their repository. 

Firstly this is "at your own risk", this patches the pfSense UI, to allow it show non-official packages. It also downloads the certificate from the package repo, as well configuration that tells the package manager to include this repository. 


```
curl -s https://packages.mced.tech/install/install_repo_armv7.sh | sh
```
Remove Repo 
```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```
***
### pfsense 2.5.1

Use this repo for 2.5.1 releases of pfSense. it follows that repository except provides more up to date builds

```
curl -s https://packages.mced.tech/install/install_repo_251.sh | sh
```
Remove Repo 
```
curl -s https://packages.mced.tech/install/remove_repo.sh | sh
```

***


## Method

The ease method is to goto 

`Diagnostics->Command Prompt->Execute Shell Command` paste in the command above and click on execute. Both to install and remove a repo. 



