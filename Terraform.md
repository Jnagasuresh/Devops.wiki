### Terraform Installation
----------------------
Workflows:

1. Init
1. Validate
1. Plan
1. Apply
1. Destroy
------
manifest files
Providers

## Plan:
* Creates execution plan
* Its just like a dryrun
* whats the desired state you will achieve, once you apply the code


## Apply:
 Used to apply the chanes required to reac the desired state of the configuration we wrote in the tf files

## Destroy:
 This is used to destroy the terraform managed infrastructure.

## Terraform Language:
 We write



Resource block:
resource "resource_type" "Local_Name" {
 # Code goes here
}

## State File:
 terraform.tfstate

`terraform apply --auto-approve`
`terraform destroy--auto-approve`

# VPC:
 Virtual private cloud

## Meta arugments
Use the depends_on meta-argument to handle hidden resource or module dependencies that Terraform cannot automatically infer. You only need to explicitly specify a dependency when a resource or module relies on another resource's behavior but does not access any of that resource's data in its arguments.