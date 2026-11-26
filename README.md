# AtTheRate Marketing Tools

![AtTheRate icon](assets/icon.png)

Connect Claude to your AtTheRate workspace to review ad performance, investigate changes in spend or revenue, and prepare campaign updates for approval. The included marketing skill helps Claude select the right workflow and interpret results using your account’s saved goals, currency, and reporting period.

## Connect your workspace

Add the plugin in Claude and connect the AtTheRate server when prompted. Sign in with your AtTheRate account, review the requested access, and choose the workspace you want to use. Your workspace must have MCP access enabled. Campaign reports require a connected advertising account with data for the requested period. On a managed Claude plan, your workspace owner may need to enable access.

To test the connection before directory publication, add a custom connector in Claude using `https://service.attherate.ai/mcp` and sign in with AtTheRate. To test the bundled skill in Claude Code, clone this repository and launch `claude --plugin-dir .` from its root.

## Try it

- “Which AtTheRate workspaces can I use?”
- “Show campaign performance for the last seven complete days in my selected account.”
- “Preview a budget increase for my launch campaign. Show me the current and proposed budget.”
- “Preview a search for ten public YouTube videos about retail media.”

A read returns data available to the signed-in user. For supported budget, bid and campaign status changes, Claude presents the preview and the AtTheRate approval link. Review the account, target, amount and any warnings before approving. For an approved content search, AtTheRate sends the search query to Apify, which may charge for the run. Use the returned AtTheRate run ID in the same workspace to check progress and read results.

## Support and privacy

For sign-in, workspace access, or questions about data handling, contact AtTheRate. [Support](https://attherate.ai/contact) · [Privacy policy](https://attherate.ai/privacy-policy) · [Terms of service](https://attherate.ai/terms)
