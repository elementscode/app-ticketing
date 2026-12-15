![Ticketing: Tickets sold, revenue and check-ins across the upcoming shows, with a row for each show.](.github/ticketing.png)

# Ticketing

An open source ticketing app for a small music venue, with a public show calendar, card checkout, QR code tickets by email and a phone door check-in. Use the ticketing app as it is, or ask an AI agent such as Claude Code for each change your venue needs.

**[Run the ticketing app on your machine](https://elements.dev/apps/ticketing)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Show calendar.** Fans see the upcoming shows with their posters, doors and show times, ticket prices and how many tickets are left.
- **Card checkout.** A fan buys tickets with a card and an email address. No account is needed.
- **QR code tickets.** After payment the fan gets an email with one QR code for each ticket, and a page that shows the same tickets.
- **Door check-in.** Door staff scan a ticket's QR code with the phone camera, or search by name, email or code, and check each ticket in once.
- **Sales per show.** An admin sees tickets sold, revenue and the number checked in for each show, and can change how many tickets of each type are for sale.
- **Shows and ticket types.** An admin adds a show with a poster image and adds ticket types with a price and a quantity.

## Elements

You continue building the ticketing app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This ticketing app is built with these parts of Elements:

- **Live tables.** Ticket types are a live table, so the sold, left and checked in numbers change on every open sales and door screen.
- **Sign-in and sessions.** Admin and door staff accounts sign in to their own pages. Fans buy without an account.
- **Jobs.** A background job emails the QR code tickets after an order is paid.
- **Email.** The ticket email lists each ticket with its QR code.
- **RPC functions.** The browser calls server functions directly, such as the function that checks a ticket in at the door.
- **File uploads.** An admin uploads a poster image when adding a show.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
