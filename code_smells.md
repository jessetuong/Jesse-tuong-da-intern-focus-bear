# What code smells did you find in your code?

Magic numbers/strings: 25 and "active" hardcoded in the logic.
Long function: do_stuff() filtered, summed and averaged all in one place.
Duplicate code: the same summing loop written twice.
God object: ReportManager handled calculations and emailing.
Deep nesting: four levels of if statements.
Commented-out code: an old total calculation left in.
Inconsistent naming: d, x, t1, avg2, do_stuff.

# How did refactoring improve readability and maintainability?

Constants give values clear names and one place to change them. Small functions with descriptive names (is_qualified_session, average_minutes) each do one job, so the code reads like plain steps. Removing duplication and dead code made it shorter, and splitting out EmailSender means changes to emailing don't affect the calculations.

# How can avoiding code smells make future debugging easier?

Small, single-purpose functions are easier to test and isolate when something breaks. Clear names and constants make the intent obvious, and logic lives in one place, so a bug only needs fixing once instead of in every copied version.
