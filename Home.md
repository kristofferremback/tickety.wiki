# Customer Engine

## Overview 

Customer Engine is a light weight system for managing Customer Support errands. It should have a simple/clean layout, similar to that of the customer's personal page (possibly matching colors, fonts and the likes).

Initially there will be three pages:

1. Login
2. Dashboard
3. Create ticket

The system will replace a current _solution_ where the operators open and modify an Excel file, which may eventually lead to conflicting entries (which might lead to one entry being overwritten), and that's bad.

### Login

A simple login form, initially containing only an email field which will create a user if it doesn't exist. This could be centered semi-wide input matched with a login button. Possibly with some short, welcoming text.

[Details for login here](https://github.com/Kugghuset/customer-engine/wiki/Login)

### Dashboard

I'm proposing a card-based design, similar to that of the [customer's branch page](http://bambora.com/en/all-branches/) and [the product page](http://bambora.com/sv/se/bambora-one/), where the left pane is ~1/4 of width, and displays the _user/operator_ and its stats. The right side will show a list of recent tickets, either card-like (similar to their's) or more list-like. The ticket's status should be highly visible (color? icon? other?).

Status of previous tickets should be editable.

[Details for dashboard here](https://github.com/Kugghuset/customer-engine/wiki/Dashboard)

### Create ticket

I suggest using the left side of the screen (possibly similar to the customer's [product page](http://bambora.com/sv/se/bambora-one/)), where a form of all input would be present. The rest of the page should display previous tickets related to the customer, possibly also highlighting the tickets matching the person asking the question as well (name, email or phone number).

A timer should be present as well, which possibly can be edited (start and end time would be editable).

[Details for create ticket here](https://github.com/Kugghuset/customer-engine/wiki/Create-ticket)

