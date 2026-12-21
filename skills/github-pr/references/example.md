# Keep keyboard focus on the same order after refresh

This fictional PR illustrates the format. Replace all checks and results
with evidence from the branch under review.

## Summary

> Refreshing the orders table keeps focus on the selected order so a
> keyboard user can continue editing after the rows move.

- When the order moves, focus follows its ID to the same column.
- When the order disappears, focus returns to the column header.

## Merge Danger

| Risk | Low |
| --- | --- |
| Who's affected | Keyboard users on the orders page |
| If reverted | Focus returns to its old behavior. The change writes no order data. |

## Verification

| Check | Before | After |
| --- | --- | --- |
| Focus the status cell of order 42, then sort by date | Focus leaves the table | Focus stays on order 42's status |
| Filter out the focused order | Tab skips the table | Focus moves to the status header |

Screen reader behavior remains unverified because the test machine had
no screen reader installed.
