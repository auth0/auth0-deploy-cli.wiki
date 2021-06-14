# v5 to v7

For version 7, the `auth0-deploy-cli` tool adds support for Organization and Action, and the support for Node.js version 8 is dropped.

Upgrading to Deploy CLI Tool v7 from v5 requires that the auth0-deploy-cli application be granted the following additional permissions (scopes) for the Auth0 Management API: 

- `create:actions`
- `read:actions`
- `update:actions`
- `delete:actions`
- `read:organizations`
- `update:organizations`
- `create:organizations`
- `delete:organizations`
- `create:organization_connections`
- `read:organization_connections`
- `update:organization_connections`
- `delete:organization_connections`

To learn how to modify the required scopes, see [Create and Configure the Deploy CLI Application](https://auth0.com/docs/deploy/deploy-cli-tool/create-and-configure-the-deploy-cli-application).

# v5 to v6 Beta

We accidentally include some beta changes in v5.4.0 and also v6.0.0 release. We have deprecated v6.0.0 on npmjs and have republished it as v6.0.1-beta.0. Going forward, all beta releases of v6.x will be tagged with `beta` on npmjs. Please see this issue for more details: https://github.com/auth0/auth0-deploy-cli/issues/302

❗ note: if you have accidentally updated to v5.4.0 or v6.0.0 as production, please revert to the release tagged with `latest` on npm (currently 5.3.2)

### Scope changes

Update the `deploy-cli-extension` to v6.0.0. If this update doesn't add the required actions scopes, manually add the following scopes:
`create:actions`, `read:actions`, `update:actions`, `delete:actions`).

# v3 to v4

### Scope changes

This release requires that you grant additional scopes to the `deploy-cli-extension`. Add the new hooks-related scopes (`create:hooks`, `read:hooks`, `update:hooks`, `delete:hooks`).

# v4.dev to v4

## Property name changes

A few properties of hooks has changed:

| Old property name | New property name |
| ----------------- | ----------------- |
| hook.code         | hook.script       |
| hook.active       | hook.enabled      |


### Changes to working with secrets

Secret values will not be populated when running `deploy-cli import` anymore. Instead, secrets are now populated with the value `_VALUE_NOT_SHOWN_`. If you plan to run tenant imports and exports using CI, the recommended action is to implement a task in your CI process to replace `_VALUE_NOT_SHOWN_` with the secrets your deployment requires before running the export task.

# v1 to v2

The `auth0-deploy-cli` was completely rewritten from version 1 to version 2 which means it is not backward compatible. Please consider the following when upgrading:	

- The directory structure and format has changed to allow for additional object types.	
- The command-line parameters have changed to allow for additional options such as export.

