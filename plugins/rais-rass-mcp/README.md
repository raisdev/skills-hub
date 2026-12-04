# rais-rass-mcp

Lets Claude answer questions from the RASS Data Warehouse: list and filter records, open one full record, look up a resource's columns, or run one read-only SELECT. Pilot, for a small group of RAIS users.

**Owner** Cornell RAIS. **Status** pilot. **Version** 0.1.0.

## What is inside

- Skill `rass-warehouse`: when to use the RASS tools, how to pick a resource, how to keep answers honest about stale data and row limits.
- Connector `rass` (`.mcp.json`): the RASS MCP server. It sends your personal token from the `RASS_MCP_TOKEN` environment variable. No token is stored in this plugin.

## Setup (pilot users)

1. Get your personal token from RAIS. It is shown once; keep it private.
2. Be on the RAIS VPN. The server is not reachable from outside it.
3. Set `RASS_MCP_TOKEN` to your token for your user account, then fully quit and reopen Claude Desktop.
   - Windows: `setx RASS_MCP_TOKEN "<token>"` in a terminal.
   - macOS: `launchctl setenv RASS_MCP_TOKEN "<token>"`, then reopen Claude Desktop.
4. Install the plugin from Settings, Plugins, Organization, RAIS Skills Hub.

## Caveats

- Warehouse data can be up to 24 hours old.
- Results stop at 500 rows. Filters that match more come back with a notice.
- Everyone admitted can read every resource, including COI and IRB. Do not paste results into places the record is not meant to go.
- Every call is logged with your NetID, the tool and the filters, never the rows.
- If you see "authentication failed" the token is wrong or expired. "Warehouse unreachable" is a server-side problem: retry once, then tell RAIS with the correlation id in the message.
