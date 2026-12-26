# package.json

Add a [Maintainers Coffee](https://maintainers.coffee) link to your npm package's [`funding` field](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#funding). It gives people a way to send you coffee, not a cash donation.

1. Connect your GitHub account to Maintainers Coffee, add shipping details, and copy your public coffee link.
2. Copy the `funding` entry from [`package.json`](package.json) and replace `https://maintainers.coffee/github/your-username` with your own link. `https://example.org/sponsor` stands in for an existing sponsor URL; keep your actual entries and omit that placeholder. If you already have one funding string or object, put it and the Coffee entry in an array. Keep the rest of your package metadata as-is.
3. In a project that has your package installed, run `npm fund --json` to see both options. The command lists URLs without opening them.

For a GitHub Sponsor button or a README badge, see the [`FUNDING.yml` example](https://github.com/maintainersdotcoffee/FUNDING.yml).

This example repository is not a published npm package.
