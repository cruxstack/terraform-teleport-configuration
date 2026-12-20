# terraform-teleport-configuration

Terraform module to configure a Teleport cluster's roles, join tokens and
single sign-on connectors. It works with Teleport Cloud and self-hosted
clusters.

## Features

- Roles as code, with allow and deny rules and session options
- Join tokens for AWS nodes using the IAM or EC2 join method
- GitHub sign-in, with teams mapped to roles
- Okta sign-in, with groups mapped to roles
- Sign-in through any other SAML identity provider

## Usage

```hcl
module "teleport_config" {
  source = "github.com/cruxstack/terraform-teleport-configuration?ref=v0.x.x"

  tp_domain = "example.teleport.sh"

  tp_tokens = {
    "aws-nodes" = {
      roles       = ["Node"]
      join_method = "iam"
      aws = {
        allow = [{ account = "123456789012" }]
      }
    }
  }
}
```

Configure the Teleport provider
(`terraform.releases.teleport.dev/gravitational/teleport`, 19.x) with an
identity that can manage roles, tokens and auth connectors.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `tp_domain` | Domain to the Teleport proxy service | `string` | n/a | yes |
| `tp_tokens` | Token definitions keyed by name | `map(object)` | `{}` | no |
| `tp_roles` | Teleport role definitions | `map(object)` | `{}` | no |
| `tp_github_connector` | GitHub OAuth connector settings | `object` | `{}` | no |
| `tp_okta_connector` | Okta SAML connector settings | `object` | `{}` | no |
| `tp_saml_connector` | Generic SAML connector settings | `object` | `{}` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/configuration/teleport/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `github_connector_id` | ID of the GitHub connector |
| `role_names` | Set of role names managed by this module |

## Join tokens

Each key in `tp_tokens` becomes a token of that name. `join_method` must be
`iam` or `ec2`. List the AWS accounts, roles or ARNs that may join in
`aws.allow`; `ec2` tokens can also set `aws.iid_ttl`.

## Roles

Each key in `tp_roles` becomes a role of that name, with `allow`, `deny` and
`options` as in a Teleport role spec:

```hcl
tp_roles = {
  developer = {
    allow = {
      logins      = ["ec2-user"]
      node_labels = { env = ["dev"] }
      db_labels   = { env = ["dev"] }
      db_names    = ["*"]
      db_users    = ["readonly"]
    }
    options = {
      max_session_ttl = "8h"
    }
  }
}
```

Unless a role sets them, desktop clipboard, desktop directory sharing, SSH file
copy and SSH port forwarding are turned off.

## Single sign-on

### GitHub OAuth

```hcl
tp_github_connector = {
  enabled = true
  oauth_client = {
    id     = var.github_client_id
    secret = var.github_client_secret
  }
  team_mappings = [
    { org = "example-org", team = "developers", roles = ["developer"] },
  ]
}
```

Set the GitHub OAuth app's callback URL to
`https://<tp_domain>/v1/webapi/github/callback`.

### Okta SAML

```hcl
tp_okta_connector = {
  enabled      = true
  metadata_url = "https://example.okta.com/app/abc123/sso/saml/metadata"
  group_mappings = [
    { group = "engineering", roles = ["developer"] },
  ]
}
```

In the Okta app, set the single sign-on URL and audience to
`https://<tp_domain>:443/v1/webapi/saml/acs/okta`, and send group membership
in a `groups` attribute.

### Other SAML providers

`tp_saml_connector` takes the fields of a Teleport SAML connector, such as
`acs`, `audience` and `entity_descriptor_url`, and maps attributes to roles
with `attributes_mappings`. The connector is named after `name`, `provider` or
`display`, whichever is set first.

## License

Apache-2.0. See [LICENSE](LICENSE).
