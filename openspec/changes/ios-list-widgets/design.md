## Decisions

**Separate widget kinds, not an option on Today.** The list sits beside the ring in the widget gallery, and nobody's placed Today widget changes. Rejected: replacing the Small ring, which takes away a shipped design; an "Edit Widget" option, which needs App Intents configuration and so iOS 17.

**One compact view for the three Small lists.** It shows titles of up to two lines, each beside a slim bar in its priority's colour. Small has one tap target, so there are no completion circles or row links; a tap opens the list. The bar is hidden from VoiceOver. At accessibility text sizes it shows one task.

**Large Inbox reuses the Medium rows**, eight instead of five, with their links and circles.

No data model impact: the web app already publishes up to 50 rows. No new dependency.
