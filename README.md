# NYC Bridge

[Write to your New York City Council office](https://tellcityhall.nyc/)

A resident can start with a street address even if they don’t know their Council district. NYC Bridge matches that address to one of the city’s 51 districts and shows which office would receive the message.

## What happens before delivery

1. Choose a topic and write a message of up to 5,000 characters.
2. Enter a New York City address and check the district and Council member.
3. Confirm the destination and save the message.
4. Open the one-time link sent to your email. Confirmation triggers delivery to the selected Council office.

The resident can request a receipt. See the [privacy policy](https://tellcityhall.nyc/privacy) for details on contact information.

## How the service works

Cloudflare Pages serves the site. A Worker handles district lookup, confirmation and delivery. The separation between reviewing a destination and sending a message lets a resident check the match before contacting an office.

For federal representatives, see [Civic Bridge](https://myposition.us/).

This repository contains the [MIT-licensed case study](LICENSE). The production code is private.
