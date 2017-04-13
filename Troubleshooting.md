## aws-quick-cli Troubleshooting:

**Error Message:** Illegal token value '?Key==`Name`].Value]'

**Cause:**

- the AWS-CLI utilities installed on the system are out of date

**Correction:**

- if the AWS-CLI was installed through a package manager (like apt-get), uninstall / remove it
- reinstall the AWS-CLI utilities using the installation steps in the README.md or on the [AWS CLI Website](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)