# package.json

Add a [Maintainers Coffee](https://maintainers.coffee) link to your npm package's [`funding`](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#funding) field. It gives people a way to send you coffee instead of a cash donation.

**Requirements**:

- Connect GitHub and add shipping details to an [account](https://maintainers.coffee/account) on Maintainers Coffee.
- Keep any existing funding links and add your Coffee URL to the `funding` array if needed.
- Add the `funding` field to `package.json` as shown below, replacing `username` with your connected GitHub username:

```json
{
  "funding": "https://maintainers.coffee/github/username"
}
```
