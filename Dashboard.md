# Customer engine

## Dashboard

A simple dashboard which should give the operator an overview of their stats, and the status of their previous tickets.

Layout wise, I suggest dividing the view into two parts:

### User/operator overview

This part would contain information about the user (email, name, (id?)), where email and name would be editable.

There would also be a stats list of their various statuses and how many tickets of there are. Clicking one of these could filter the ticket overview.

As suggested in the overview page, this could be similar to the purple pane in on Bamboras's [branch overview page](http://bambora.com/en/all-branches/), where user info would be on the top, and the stats would be at the bottom.

#### Controls

1. [Input] Email

  User's email field. On hover should indicate it's editable somehow. (Though, a first draft might just be a static text block)

2. [Input] Name

  User's name field. On hover should indicate it's editable somehow. (Though, a first draft might just be a static text block)

3. [Textblock] User ID

  Maybe not necessary, but might be. A text block which displays the user's ID. Static.

4. [Table] Stats

  A table of the four possible statuses and a total of all. Left column would contain the status name, and the right column would contain the number of tickets with the matching status. Lastly, a total of all would shown (maybe?).
  
  Clicking on a status type would filter the right view to only show that status.

### Tickets overview

  This part would list previous tickets. Either in a card-like manner, similar to the [Bambora's branch page](http://bambora.com/en/all-branches/) or as a list.
  
  Each ticket should show the vitals of that ticket, which I assume includes customer name, status, categories, date and name, email or phone number of person who was in contact. Somehow, a _full view_ of the ticket should be possibly to get, either by clicking on it or possibly by a simple hover.
  
  Should somehow be possible to open in _edit mode_ (Create ticket page?).

  Status of the ticket should be easily editable, possibly by clicking on the status, which would bring up a dropdown menu with the different categories.

#### Controls

1. [Textblock] + [Dropdown] Status

  Should indicate clickable, and when clicked should bring up a dropdown menu for the user to change status.

2. [Textblock] Customer name (+ customer number?)

  Should display the customer name and possibly the customer number too.

3. [Textblock] Categories

  Should display the ticket's categories. If shallow (only _Category_), simply show text. If deep (with _Subcategory_ and possibly _Descriptor_), join them together somehow. E.g. `Category > Subcategory > Descriptor` or `Category`.

4. [Textblock] Person contacted by

  Should display the _most significant_ contact information about the person who was in contact. Either name, email or phone number. (maybe all?)

5. [Textblock] Date

  Should display the date of the ticket, possibly also the time.
