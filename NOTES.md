# Notes

## Explain one fix
The app was calculating rental days by subtracting the start date from the end date. That made a same-day rental count as 0 days, which caused a PHP 0.00 total. The fix adds one day to the calculation because rentals are billed inclusively, meaning both the start date and end date count.

## Show the failure
Before the fix, a booking from Jan 10 to Jan 10 could have a total of PHP 0.00. After the fix, it is charged as 1 rental day.

## AI use
I used ChatGPT to review the code, identify likely causes, and fix the code. I checked the output by reading the changed logic myself and running tests for overlap blocking, inclusive billing, and maintenance-equipment availability/booking behavior.