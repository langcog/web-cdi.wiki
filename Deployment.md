In order to deploy you will need a .pem file and a config file to first log in to the web-cdi base machine (this is technically not the prod nor dev server). Once you are able to log in, follow these steps:

1. cd to `web-cdi` and `git pull` your latest changes.
2. cd to home directory (`~`) and into `webcdi-backup`. 
3. run `bash eb_deploy.sh {web-cdi-dev, web-cdi-prod2}`, depending on whether you want to deploy to dev or production.

Common issue when deployment fails:
`ERROR: Operation Denied. Signature not yet current: 20181219T035841Z is still later than 20181219T035818Z (20181219T035318Z + 5 min.)`.

You need to run `sudo ntpdate ntp.ubuntu.com` and then try deploying again. 