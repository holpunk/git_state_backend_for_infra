# git_state_backend_for_infra

This repository serves as a dedicated backend storage for Terraform state files (`terraform.tfstate`). 

It is not intended to contain Terraform configuration code (e.g., `.tf` files). Instead, other external infrastructure projects will point their Terraform state backend configuration to this repository to store, manage, and version their state securely.

## Usage

To use this repository as your Terraform backend, configure the `backend` block in your other Terraform projects. The exact configuration depends on the platform hosting this repository (for instance, GitLab provides a managed HTTP Terraform state feature). 

An example configuration using the `http` backend might look like this:

```hcl
terraform {
  backend "http" {
    address        = "<URL_TO_THIS_REPO_STATE_ENDPOINT>"
    lock_address   = "<URL_TO_THIS_REPO_STATE_LOCK_ENDPOINT>"
    unlock_address = "<URL_TO_THIS_REPO_STATE_UNLOCK_ENDPOINT>"
    # Add your authentication details as required by your hosting platform
  }
}
```
