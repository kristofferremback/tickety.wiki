# Customer engine

## Create ticket

The view should be split into two or three, depending on whether a preview ticket is needed (more on that below). One side should contain the actual ticket creation area, and the other should display related tickets (previous tickets by the customer).

The other side would, similar to the dashboad, show previews of related tickets (tickets by the same customer).

Possibly, a preview of the ticket in creation could be displayed (though, might not be necessary if proper indicators are shown by incorrect fields).

A suggestion is to do something similar to the [product page](http://bambora.com/sv/se/bambora-one/), where the purple field would be the input area, and the squares would be tickets.

### Controls

1. [Input] Search for customer

  Typeahead - on user input, returns suggestions for up to 12 matching customers

2. [Input] Contact name

  Possible typehead - may returns suggestions based on input (note: is currently a plain text input)

3. [Input] Phone number

  Text input + dropdown with list of countries - validates phone numbers based on the chosen country.

  Should indicate incorrect user input and hihglight when input is correct

4. [Input] Alt. phone number

  Text input + dropdown with list of countries - validates phone numbers based on the chosen country.

  Should indicate incorrect user input and hihglight when input is correct

5. [Input] Email address

  Text input - validates email address upon entry.
  
  Should indicate incorrect user input and hihglight when input is correct
  
6. [Input] Country

  Typeahead - on user input, returns suggestions for up to 12 matching customers
  
7. Categories

  Up to three drop down menus which depend on the _parent_ (Category > Subcategory > Descriptor). If _Category_ has any _Subcategories_ only then is _Subcategory_ visible. _Descriptor_ is only visible if the _Subcategory_ has at least one _Descriptor_.
  
  All dropdowns has a _null_ value, one which empties the field (thus the child menus, if any, as well).
   
   a. [Dropdown] Category
   
   b. [Dropdown] Subcategory
   
   c. [Dropdown] Descriptor
   
8. [Input] + [Datepicker] Date

  Input field with date formatted as `YYYY-MM-DD` combined with a datepicker (which is a sort of button on the side).
  
  I'd be happy to combine this with the time input into something like [Rome](http://bevacqua.github.io/rome/)

9. [Input|Input+Up/Down buttons] Time
  
  Double input combo with stepping buttons (one input for hours, one for minutes).
  
  I'd be happy to combine this with the date input.
  
10. [Textarea] Summary

  Summary of the ticket, any text goes here, but it's mainly for _summarizing_ the ticket problem.
  
11. [Checkbox] + [Dropdown] Transferred

  A checkbox which when checked revlals a dropdown menu (might just go from hidden to visible) in which a list of departments of where the ticket can be transferred.

12. [Dropdown] Status

  A dropdown menu which defaults to `Open` and has the following alternatives: [ Open, Closed, Work in Progress, Pending ]

13. [Input] + [Input] or [Textblock] Timer

  A timer which shows the time (minutes and seconds) of how long the current ticket has taken. Should possibly also have a Start/Pause button as well as a Reset button.

14 [Button] Submit

  When clicked, should submit the ticket to db and the user goes back to the dashboard.