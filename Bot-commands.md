# RestAPI specs repo side

- `@autorestci rebuild` : rebuild all available language
- `@autorestci rebuild azure-sdk-for-python` : rebuild this repo only. Note that the syntax stays the same in you're on the private side (i.e. don't add `-pr`)
- `@autorestci regenerate azure-sdk-for-python` : Close current SDK PR, delete the branch and rebuild. If no current SDK PR, do a simple rebuild. This can be used if the SDK PR has conflicts, or if the target branch has commits you want to use. **Beware that this doesn't check if SDK PR contains manual commits and wipe out everything**

# SDK side

- `@autorestci rebase` : For PR only, rebase `head` against `base`. Will do a `push --force`
- `@autorestci rebuild http://<pathtoreadme>` : For PR only, rebuild this Readme inside this PR