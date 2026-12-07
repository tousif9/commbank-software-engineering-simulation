## Support icons on goals (frontend)

### What changed
- **`src/api/types.ts`:** added `icon: string | null` to the `Goal` interface.
- **`src/ui/pages/Main/goals/GoalCard.tsx`:** shows the goal's icon on each goal card (5.5rem), matching the UI mockup.
- **`src/ui/features/goalmanager/GoalManager.tsx`:**
  - "Add icon" button, shown only when the goal has no icon
  - The goal's icon, shown when one exists. Clicking it opens the picker so the icon can be changed.
  - An `emoji-mart` emoji picker that follows the app's light/dark theme
  - `pickEmojiOnClick` updates the local state and the Redux store, then saves the goal with the `updateGoal` PUT request (`PUT /api/Goal/{id}`) so the icon persists after a refresh

### Why
Users can now personalise each savings goal with an emoji. Saving through the API keeps the icon after the page is reloaded.

### How it was tested
- `npx tsc --noEmit`: the project type-checks with no errors.
- Manual test: added an icon to a goal, changed it, refreshed the page and confirmed the icon was still shown on the goal card and in the goal manager.
- Postman: confirmed the goal returned by `GET /api/Goal/User/{id}` includes the new `icon`.

### Related
Backend changes: [commbank-server pull request link]
