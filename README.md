# Terraform-Lab




Handy tips:
Here’s a ready-to-use .gitignore for Terraform projects. You can copy this into the root of your repo as .gitignore and commit it:
-----------------------------
# Local .terraform directories
.terraform/

# .tfstate files
*.tfstate
*.tfstate.*

# Crash log files
crash.log
crash.*.log

# Exclude all .tfvars files, which are likely to contain sensitive data
*.tfvars

# Ignore override files as they are usually local-only
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# CLI configuration files
.terraformrc
terraform.rc

# Lock file (can be shared, but often environment-specific)
.terraform.lock.hcl
--------------------------
✅ Next Steps:

Add this file:

echo "<paste the above here>" > .gitignore


Remove already-tracked .terraform files from Git history (if any):

git rm --cached -r .terraform


Commit and push:

git add .gitignore
git commit -m "Add Terraform .gitignore and remove .terraform directory"
git push origin master

