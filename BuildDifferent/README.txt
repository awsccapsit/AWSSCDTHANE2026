Build Different page for awsscdthane.in/BuildDifferent
-----------------------------------------------------
Drop the whole "BuildDifferent" folder into the ROOT of your website so the file sits at:
    <site root>/BuildDifferent/index.html

index.html is self-contained (logo + favicon embedded; only external request is Google Fonts).
Keep og-image.png next to it: it is the preview picture shown when the link is shared on WhatsApp, LinkedIn etc.

Things to edit later inside index.html (search for "[" to find placeholders):
  - [PROBLEM STATEMENT 1/2], [DATES], [DEADLINE], [TIME], judges/mentors, team names, sponsor logos
  - Timeline auto-"LIVE" stage: fill data-start="YYYY-MM-DDTHH:MM:SS+05:30" on each .tl-item.
    The live dot moves to the latest stage whose date has passed. Until dates are filled,
    data-live-default="0" on #timeline-list decides (0 = Registrations open ... 3 = Finale).
