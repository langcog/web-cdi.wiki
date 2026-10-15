This page assumes you have pulled the application from github to your PC and wish to deploy from there.

You will need the AWS elasticbeanstalk API.  Instructions for install can be found here:(https://docs.aws.amazon.com/hands-on/latest/set-up-command-line-elastic-beanstalk/set-up-command-line-elastic-beanstalk.html)

You will also need the IdentityFile web-cdi_011017.pem installed in :~.shh directory.

Within the WebCDI file structure change directory into webcdi.

From here you can run `eb deploy webcdi-dev-django4` to deploy to the test environment or `eb deploy webcdi-env-2` to deploy to production.
