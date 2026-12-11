# Bug summary: Prompt Library table columns are not visible

**Page:** [Prompt Library](https://dataxray-dev.quantal.co.in/admin/prompt-library)  
**Area:** Administration → Prompt Library  
**Environment observed:** Data X-Ray development site in Chrome at 90% zoom (1536 × 816 viewport)

## Summary

The Prompt Library table visibly renders only the **Name** column. The page provides **Group**, **Use for**, **Status**, **Used in modules**, and **Edit** information, but these columns and actions are not visible in the rendered table. This prevents users from quickly identifying and managing prompts.

## Steps to reproduce

1. Open the Prompt Library page.
2. Review the prompt table.

## Actual result

- Only the **Name** header and prompt names are visible.
- The **Group**, **Use for**, **Status**, **Used in modules**, and **Edit** columns are not visible in the table layout.
- The remaining table area is largely blank beside the prompt names.

## Expected result

- Show each prompt’s group, use case, status, module usage, and Edit action in clearly aligned columns.
- At narrower widths, keep the columns usable through responsive layout or horizontal scrolling instead of leaving the table visibly blank.

## User impact

Users cannot readily tell which group a prompt belongs to, whether it is active or a draft, which modules use it, or where to edit it.

## Video evidence

[Watch the Prompt Library recording](recording.mp4)

