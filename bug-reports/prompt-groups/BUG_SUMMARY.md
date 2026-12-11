# Bug summary: Prompt Groups table columns are not visible

**Page:** [Prompt Groups](https://dataxray-dev.quantal.co.in/admin/prompt-groups)  
**Area:** Administration → Prompt Groups  
**Environment observed:** Data X-Ray development site in Chrome at 90% zoom (1536 × 816 viewport)

## Summary

The Prompt Groups table visibly renders only the **Name** column. The page provides **Description**, **Prompts**, **Status**, and **Display order** data and controls, but these columns are not visible in the rendered table. Large blank areas remain beside the group names, making the table difficult to scan and manage.

## Steps to reproduce

1. Open the Prompt Groups page.
2. Review the Prompt Groups table.

## Actual result

- Only the **Name** header and group names are visible.
- The **Description**, **Prompts**, **Status**, and **Display order** columns and controls are not visible in the table layout.
- The explanatory text also exposes the internal reference `architecture.md §8.9`.

## Expected result

- Show each group’s name, description, prompt count, active status, and display order controls in clearly aligned columns.
- At narrower widths, keep the columns usable through responsive layout or horizontal scrolling instead of leaving the table visibly blank.
- Explain group behavior in user-facing language without exposing an internal documentation filename or section number.

## User impact

Users cannot readily compare group details, see which groups are active, or adjust display order from the table. The internal documentation reference is confusing to administrators.

## Video evidence

[Watch the Prompt Groups recording](recording.mp4)

