# Ansible Role: org_api_key_creation

## Overview

This role conditionally creates an API key using the `ansible.builtin.uri` module. It calls the atlas admin api to create the API Key. 

## Requirements

- Ansible Collection: `ansible.builtin.uri`
- Atlas Organization ID
- Atlas Organization Name
- Atlas Organization Role for the api key creation


## Role Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `org_api_key_creation_atlas_org_public_key` | ✅ | Organization Public Key |
| `org_api_key_creation_atlas_org_private_key` | ✅ | Organization Private Key |
| `org_api_key_creation_atlas_org_id` | ✅ | Organization Id |
| `org_api_key_creation_atlas_org_roles` | ✅ | Organization Roles|
| `org_api_key_creation_atlas_org_name` | ✅ | Organization Name |
| `org_api_key_creation_api_key_description` | ✅ | Description for the API Key (string) |

## Execution Context

- The api key is created from the **control node** (`delegate_to: localhost`).

## Example Usage


- name: Create Organization API Key
  roles:
    - role: org_api_key_creation
      vars:
        org_api_key_creation_atlas_org_public_key: "atlas_org_public_key"
        org_api_key_creation_atlas_org_private_key: "atlas_org_private_key"
        org_api_key_creation_atlas_org_id: "atlas_org_id"
        org_api_key_creation_atlas_org_roles: "atlas_org_roles"
        org_api_key_creation_atlas_org_name: "atlas_org_name"
        org_api_key_creation_api_key_description: "api_key_description"
