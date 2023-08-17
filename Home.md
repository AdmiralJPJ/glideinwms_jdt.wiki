Welcome to the glideinwms_jdt wiki! This wiki is dedicated to explaining how to implement tracing in a manner consistent with the changes to the code.

**Note: ** The master of this repo is simply meant to be a copy of the the upstream master, the tracing_changes branch has fully functional tracing implemented, and the errors_beta branch has all changes from tracing_changes with some extra lines trying to transmit errors through pfeil in the glidein_startup.sh, and has not be fully tested to assume it functions 100%.

# Prerequisites: 
**A Linux machine running the GlideinWMS factory, frontend, and CE containers from [this wiki setup page from the master](https://github.com/glideinWMS/glideinwms/wiki/Windows-Setup)** and a Jaegar collector endpoint (thrift format recommended).

# Helpful Commands I've learned along the way
To enter into the separate containers from the vm once they're setup: `podman exec -it [insert workspace].fnal.gov /bin/bash` (factory-workspace, frontend-workspace, ce-workspace)

To check if the frontend sci token has expired (on the frontend container): `httokendecode -H /var/lib/gwms-frontend/.condor/tokens.d/frontend-workspace.fnal.gov.scitoken`

To update sci token (on the frontend container): `htgettoken --minsecs=7000 -i fermilab -v -a htvaultprod.fnal.gov -o /var/lib/gwms-frontend/.condor/tokens.d/frontend-workspace.fnal.gov.scitoken; chown -R frontend:frontend /var/lib/gwms-frontend/.condor/tokens.d`

To submit a job from the testuser on the frontend: `condor_submit [submitFileName]`

To see current jobs running (looks different on each container): `condor_q`

Check condor connections: `condor_status -any -wide`




# Code Setup:
## Disclaimer:
If you're not developing code from a repository like I was, you don't need to set up your factory to run off a repository and can directly replace the files in the location they're used by the factory, those being:
`/usr/lib/python3.9/site-packages/glideinwms |
/var/lib/gwms-factory/creation |
/var/lib/gwms-factory/web-base`

## OpenTelemetry Installation
First and foremost for your python code to run correctly on the factory we need to install the correct OpenTelemetry modules. Here they are:
````
pip install opentelemetry-distro  
pip install opentelemetry-exporter-jaeger  
pip install opentelemetry-propogator-jaeger
````
## FactoryDevelopment Setup
To set up the repository as I did to actively make changes to the factory and this repository off of the VM, I suggest using the `link-git.sh` script that should come with the set up process already mentioned. The urls in the script can be easily changed to point to different repositories (such as this one) and place files in different directories. These links will make it so that the place where your repository is kept/where you're working will also be the same place the factory pulls files from for each upgrade. Here are some general command chains I ran frequently throughout my development: \
<br/>
**Syncing forked repo with upstream remote (can be done via GitHub UI or…)** \
git remote add upstream ht<span>tps://<span>github.com/_ORIGINAL_OWNER/ORIGINAL_REPOSITORY_.git \
git fetch upstream \
git checkout master \
git rebase upstream/master \
git push origin master \
After the last command above, git will complain that the refs have changed (which is obvious). So use the -f option \
git push -f origin master \
\
**Syncing local master with remote master** \
git checkout master \
_Your branch is behind 'origin/master' by 13 commits, and can be fast-forwarded._ \
  _(use "git pull" to update your local branch)_ \
git pull \
git status \
\
**Syncing local branch with local master** \
git checkout **<branch>** \
git rebase origin/master \
git log –oneline \
 \
To make your factory actually run the code you're changing, you must be sure to shutdown you factory and rebuild it again, with this as an example of how I did it each time: <br/>
<br/>
gwms-factory stop \
gwms-factory upgrade \
gwms-factory start \
<br/>
With your factory pulling from the correct repository of development files (aka the ones in this repo) we're ready to make our other changes not housed in the repo.
# External Changes
## XML File
We're not looking to edit the factory defaults xml file in the repository, we're looking to edit the main `glideinWMS.xml` file, found in this path: `/etc/gwms-factory/glideinWMS.xml`. Once you've opened the file in an editor (vi), add a new file line to the last 'global' files section, aka place it in between the two files tags just before the end of the file as seen here:
<br/>
`<files>` <br/>
`      <file absfname="/usr/bin/pfeil" executable="False" comment="For glidein tracing" after_entry="True"/>` <br/>
`</files>` <br/>

Simply save this change and your xml file is ready.

## Getting pfeil
Pfeil is the go script made by Kevin Retzke available on this git page: https://git.sr.ht/~retzkek/pfeil. If you're familiar with go you can work from there, otherwise install go (sudo dnf install go) and run `go install git.sr.ht/~retzkek/pfeil@latest` to have the repo and its script built into a `go` directory in your user's directory. The script we're looking for is the file simply named `pfeil` in bin. Copy this file to the `/usr/bin/pfeil` we specified in the xml file.

## Congrats!
You should now have a factory generating glideins that will generate traces! Remember to correctly fill in the specific collector endpoint url you're using for both the `glidein_startup.sh` and the Python files, or else you won't be receiving anything.





