# One feature, from request to commit

A made-up library app, based on how a real feature was built.
Notice that Claude finds a problem in the request **before** writing any code.

## 1. The request

> Add filters to the Loans list, so a home page card opens exactly the loans it counts.
> Use `dueFrom` and `dueTo` for the "This week" rows. The list total must equal the number on the card. Is this valid?

## 2. Claude explains

> Yes, the request is valid, but the due dates need a change first.
>
> **Today:** the home page counts only open loans. The list also shows returned loans.
>
> **Example:** five loans are due on Friday, and two are already returned. The card says 3, but the list would show 5.
>
> | | Due dates | `weekEvent` + `weekDate` |
> |---|---|---|
> | Count matches the card | No | Yes |
> | Works for pickups and repairs | No | Yes |
>
> **I recommend the second option.** The card and the list will share one rule, so the numbers cannot drift apart.
>
> **Effects:** no database change. The home page stays the same.
>
> **Out of scope:** searching any date range. The request does not need it.

## 3. The correction

> Good, but staff must be able to see and clear the filter.

> Agreed. The list will show it as a label with a clear button.

## 4. The approval

> Okay, go ahead.

## 5. The build

Claude builds the whole agreed batch, then says what is **not** proven yet:

> Both filters are written, but nothing has been run. Shall I write the tests?

## 6. The tests

> Yes.

Claude writes the tests, and you run them:

| Check | Expected |
|---|---|
| Each card against its list | Same number |
| `weekEvent` without `weekDate` | Refused with a clear message |
| A member uses the filter | Refused |
| A librarian with one branch | Only that branch |
| Filter with search and paging | Total stays correct |

> All passed.

## 7. The docs: `/update-docs`

Claude lists these changes first, and waits for your approval:

- `docs/modules/loans.md`: the two filters, and who may use them
- `DECISIONS.md`: D-024. May a card open its loans? Yes, using the same rule as the card, so the counts match.
- `BUILD_PLAN.md`: moved to Done
- Skipped: `CLAUDE.md`, because no project-wide rule changed

> Approved.

## 8. The commit

Claude gives the exact commands, and you run them:

```text
git add src/loans tests/loans docs/modules/loans.md DECISIONS.md BUILD_PLAN.md
git commit -m "Open matching loans from home page cards"
```

**What the explanation saved:** the first idea would have shown the wrong number. Changing it cost one message, not a rebuild.
