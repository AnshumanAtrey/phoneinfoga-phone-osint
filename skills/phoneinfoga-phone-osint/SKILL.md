---
name: phoneinfoga-phone-osint
description: "Use when the user wants to look up phone numbers. Runs the PhoneInfoga - Phone Number OSINT & Lookup | International, Bulk Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# PhoneInfoga - Phone Number OSINT & Lookup | International, Bulk

PhoneInfoga in the cloud: international phone number OSINT. Validate a number, get its country and formats, and build Google search links. Bulk.

Follow this plan. It is the README prompt, in the user's words:

> Look up phone numbers with PhoneInfoga Phone OSINT (anshumanatrey/phoneinfoga-phone-osint).
> 1. Ask me for the numbers in international format (with the country code), and confirm the list.
> 2. Run ONE scan with all the numbers together. No test runs, no repeats.
> 3. Fetch every result the run returns and show it all: for each number, the country, carrier, line type, whether it is valid, and every lead the scanners found.

## Using the tool

- The `phoneinfoga-phone-osint` MCP server (`https://mcp.apify.com?tools=anshumanatrey/phoneinfoga-phone-osint`) runs the Apify actor `anshumanatrey/phoneinfoga-phone-osint`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- No Apify account yet: https://apify.com/anshumanatrey/phoneinfoga-phone-osint?fpr=free-access (Try for free: $5 of free usage every month, no card).
