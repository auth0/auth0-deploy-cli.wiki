# Hooks beta Support

:warning: This is a development version and should not be used in production.

This version of the CLI will communicate directly to webtask. Your webtask authorization token will be required, it should be treated with care as with your auth0 client secrets. Please note this will be **temporary** and the official release will consume the Hooks Management API endpoint.

Installation: `npm install auth0-deploy-cli@4.0.0-dev.2`

Confirm you have this version installed by running `a0deploy --version`.

## Configuration

There are 2 new configuration properties that should be added to your `config.json` file, please note this is also temporary and will not be required in the release:

- **WEBTASK_API_TOKEN** - The authorization token for your tenant that will be used to communicate with webtask. You may grab this token from executing the following code in your developer console while on https://manage.auth0.com

  ```
  fetch('https://manage.auth0.com/api/tenant/params/sandbox').then(res => res.json()).then(js => console.log(js.sandbox.token))
  ```

- **WEBTASK_API_URL** - The value for this depends on the region of your tenant:
  - US: `https://sandbox8-us.it.auth0.com`
  - EU: `https://sandbox8-eu.it.auth0.com`
  - AU: `https://sandbox8-au.it.auth0.com`

## Available features

| Features | Available | Notes                                                                                                                                                                                    |
| -------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Import   | -         | Partial Implementation, both YAML and directory supported.                                                                                                                               |
| - Create | y         | Every execution of import will create a new hook. Only a single hook per trigger is supported. This will require to manually remove the hook from the dashboard UI to re-run the import. |
| - Delete | n         |                                                                                                                                                                                          |
| - Update | n         |                                                                                                                                                                                          |
| Export   | n         |                                                                                                                                                                                          |

## Hook Model

| Property     | Type               | Description                                                                                                | Example                                                                     |
| ------------ | ------------------ | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| id           | string (ulid)      | Identifier representing the hook. The type of uuid will be a ULID.                                         | 01ARZ3NDEKTSV4RRFFQ69G5FAV                                                  |
| name         | string             | Name of the hook.                                                                                          | my-hook                                                                     |
| triggerId    | string             | The id of the trigger the hook will be executed as during the some workflow.                               | `credentials-exchange`, `pre-user-registration` or `post-user-registration` |
| script       | string             | The code that will be executed when the hook is triggered.                                                 | `/** Your code here **/`                                                    |
| secrets      | dictionary<string> | A list of key-value that contains a mapping of secrets that will be injected in the code during execution. | `{ 'api-key': 'your-api-key' }`                                             |
| dependencies | dictionary<string> | A list of key-value that contains required npm modules and the version.                                    | `{ 'bcrypt': '3.0.6' }`                                                     |
| enabled      | boolean            | Will determine if the hook should be enabled or not. Only one hook for a trigger can be enabled at a time. | true                               |

## Examples

Please see the `/examples/` directory on the the [hooks-beta](https://github.com/auth0/auth0-deploy-cli/tree/hooks-beta) branch.