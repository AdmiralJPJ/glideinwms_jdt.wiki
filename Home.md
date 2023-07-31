Welcome to the glideinwms_jdt wiki! This wiki is dedicated to explaining how to implement tracing in a manner consistent with the changes to the code.

# Prerequisites: 
**A Linux machine running the GlideinWMS factory, frontend, and CE containers from [this wiki setup page from the master](https://github.com/glideinWMS/glideinwms/wiki/Windows-Setup)** and a Jaegar collector endpoint (thrift format recommended).

# Code Setup:
## Disclaimer:
If you're not developing code from a repository like I was, you don't need to set up your factory to run off a repository and can directly replace the files in the location they're used by the factory, those being:
`/usr/lib/python3.9/site-packages/glideinwms |
/var/lib/gwms-factory/creation |
/var/lib/gwms-factory/web-base`

## FactoryDevelopment Setup
To set up the repository as I did to actively make changes to the factory and this repository off of the VM, I suggest using the `link-git.sh` script that should come with the 
