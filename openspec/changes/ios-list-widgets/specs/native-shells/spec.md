## ADDED Requirements

### Requirement: List widgets on the iPhone

The iOS app SHALL offer two Small home-screen widgets beside Today: **Today: List**, with the count of today's and overdue tasks and up to three titles, and **Today: More**, without a header and with up to four titles. The Today widget SHALL keep its ring. The Inbox widget SHALL come in Small, Medium and Large under one widget kind: Small with the count and up to three titles, Medium with up to five rows and Large with up to eight, the rows of Medium and Large with the same links and completion circles. In the Small lists a title SHALL wrap to at most two lines beside a bar in the colour of its priority, a last line SHALL name how many more tasks there are, one task SHALL be shown at accessibility text sizes, and a tap anywhere SHALL open the list. These widgets SHALL read only the publication the Today widget reads, and SHALL show no titles while the account is locked.

#### Scenario: Read today's tasks at a glance
- **WHEN** five tasks are due today and the person adds Today: List
- **THEN** it shows 5, the first three titles and "2 more", and a tap opens Today

#### Scenario: One more task without the header
- **WHEN** the same person adds Today: More
- **THEN** it shows the first four titles and "1 more", without a header

#### Scenario: Titles keep their margin
- **WHEN** a Small list shows titles of different lengths
- **THEN** they start at the same leading edge, and the line that counts the rest starts in the titles' column

#### Scenario: A longer Inbox
- **WHEN** the Inbox holds ten tasks and the person adds the Large Inbox widget
- **THEN** it shows the first eight, each with the link and the circle it has in Medium

#### Scenario: Locked encrypted account
- **WHEN** the account is locked
- **THEN** none of these widgets shows a title or a circle
