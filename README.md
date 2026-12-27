# Privytics for Cursor

[![M8ven Score](https://m8ven.ai/badge/mcp/sergiarguimbau-privytics-cursor-plugin-x8u94z?v=b4ee66fd90adf545b462a71aac013aec&variant=verified)](https://m8ven.ai/mcp/sergiarguimbau-privytics-cursor-plugin-x8u94z?s=readme)

[Privytics](https://privytics.com) is privacy-first web and product analytics,
with your analytics data stored in the EU. It sets no cookies, so anonymous tracking generally needs no
consent banner. This plugin connects Cursor to the Privytics MCP server, so you
can ask about your analytics and set up tracking without leaving the editor.

- **Web analytics:** visitors, top pages, entry and exit pages, where people
  come from (referrers and campaigns), countries and devices, and how any of it
  changed over a period.
- **Product analytics:** the events people trigger and their properties, the
  pages that lead to sign-ups and other conversions, the paths people take,
  where they drop off, whether they come back, and the profile and sessions of
  each user you identify.
- **Dashboards and setup:** create and update dashboards and reports, create a
  project, get the install code for your framework (Next.js, React, Vue, Nuxt,
  Astro, Node.js, Python, React Native, iOS, Android and more) and check that
  the first events arrive.

## Install

Install **Privytics** from the Cursor Marketplace, or add the server yourself
in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "privytics": { "url": "https://api.privytics.com/mcp" }
  }
}
```

## Sign in

After installing, select **Connect** next to Privytics in Cursor's MCP
settings. Your browser opens to sign in to Privytics with OAuth. There is no API
key to copy. If you do not have an account yet, you
can create one on that page; the free plan includes 10,000 events a month and
needs no card.

You can disconnect at any time in the Privytics dashboard under
**Account → Connected apps**.

## Try asking

- "Where did my visitors come from in the last 7 days?"
- "Which pages lead to the most sign-ups this week?"
- "Add Privytics to this Next.js app and check that the first events arrive."
- "Create a dashboard with weekly visitors and top pages."

## Permissions and data

The plugin works with the projects your Privytics account can open, with the
same permissions as in the dashboard: viewers and read-only members can only
read. Analytics data is stored in EU data centres in Germany. The data a tool
looks up to answer you is sent to Cursor, which can include the names and email
addresses of users you have identified. Cursor and the model provider it uses
may process that data outside the EU, under your agreement with Cursor.
Privytics logs which tool ran, for which
account and project, when and with what result, never the request arguments or
the data returned.

- Documentation: <https://privytics.com/docs/cursor>
- Privacy policy: <https://privytics.com/privacy>
- Terms: <https://privytics.com/terms>
- Support: <hello@privytics.com>

## License

MIT for the files in this repository. The Privytics service is covered by its
own [terms](https://privytics.com/terms).

[![MCP Badge](https://lobehub.com/badge/mcp/sergiarguimbau-privytics-cursor-plugin)](https://lobehub.com/mcp/sergiarguimbau-privytics-cursor-plugin)
