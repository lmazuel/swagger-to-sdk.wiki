# Pre-requisites

- [Python 3.6](https://www.python.org/downloads/). You should install using admin permissions, in the system folder (i.e. program files) and activate MAXPATH features when asked at the end of the installation.
- [Autorest](aka.ms/autorest/install)
- A basic swagger_to_sdk.conf in your repo. Minimal is:
```json
{
  "meta": {
    "autorest_options": {
      "python": "",
      "sdkrel:python-sdks-folder": "."
    },
    "repotag": "azure-sdk-for-python",
    "version": "0.2.0"
  }
}
```
More details on the syntax on this file on [this page](https://github.com/lmazuel/swagger-to-sdk#configuration-file-swagger_to_sdkjson-version-020-new-cli-autorest). If you read the syntax page, consider `projects` as deprecated, since Autorest configuration should now be in the Readme.


# Installation

- `pip install --user git+https://github.com/lmazuel/swagger-to-sdk`

On Windows, you might need to add `%APPDATA%\Python\Python36\Scripts` to your `$PATH`

# Usage

All these commands assume your current working directory is your SDK clone folder. Add the option `-s C:/azure-sdk-for-foo` otherwise.
By default, the CLI makes no trace at all. Use `-v` for info logs and `--debug` for debug logs.

## Generate a SDK from an absolute path of Readme

`generate-sdk -m C:/azure-rest-api-specs/specification/compute/resource-manager/readme.md`

## Generate a SDK from a Github link

`generate-sdk -m https://github.com/Azure/azure-rest-api-specs/blob/master/specification/compute/resource-manager/readme.md`

Notes:
* The link doesn't have to be the raw (will be converted)
* To use a private repo, set the `GITHUB_AUTH_TOKEN` env variable of Autorest ([reference](https://github.com/Azure/autorest/blob/master/docs/user/cli.md#authentication)) in your shell before calling the CLI

## I need extra help

`generate-sdk --help` or email me lmazuel ;-)
