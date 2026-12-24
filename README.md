# GOAD-Mini (Game of Active Directory)

The smallest GOAD lab by [Orange Cyberdefense](https://github.com/Orange-Cyberdefense/GOAD): one
domain (sevenkingdoms.local) on one Windows Server 2019 domain controller, KINGSLANDING. This
repository runs it with [Isoloom](https://www.isoloom.com): [`isoloom.yml`](isoloom.yml) describes
the machine, and a controller builds the lab with [`ansible/main.yml`](ansible/main.yml): Ansible
sends it PowerShell scripts ([`ansible/scripts`](ansible/scripts), shared with
[GOAD-Light](https://github.com/CyberCTF/goad-light)) and GOAD's data
([`config.json`](ad/data/config.json)), runs them phase by phase and restarts the machine where
Windows needs it.

## Run it

In the Cyber CTF launcher (2.3.0 or later), or by hand:

```bash
isoloom generate
cd .isoloom/vagrant && vagrant up
```

About 3 GB of memory plus 1 GB for the controller. The machine logs its steps, timed, in
`C:\Windows\Temp\goad\provision.log`. Lab guide: the
[GOAD documentation](https://orange-cyberdefense.github.io/GOAD/).

## Licence

GPL-3.0, as GOAD ([LICENSE](LICENSE)). This lab is deliberately vulnerable: keep it isolated.
