You will need to create your own [Terraform](https://www.terraform.io/) scripts, that will be leveraged by the Unity CS deployment framework.

Your scripts will:
* Need to reside in a `terraform_modules` directory. (TODO: confirm this)
  * [Example from U-SPS](https://github.com/unity-sds/unity-sps-prototype/tree/main/terraform_modules/terraform-unity-sps-hysds-cluster)
* can reference Unity CS core/shared variables like `vpc_id`.
  * TODO: enumerate what these variables are, and what they can be used for.

You can create terraform scripts with any name, other than the ones U-CS.  

TODO: enumerate what reserved script names there are, so that they can be avoided.

