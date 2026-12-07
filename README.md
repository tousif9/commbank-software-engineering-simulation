# Commonwealth Bank – Software Engineering Job Simulation

My work for the Commonwealth Bank **Software Engineering** job simulation on Forage (December 2026). The feature adds **emoji icons to savings goals** across a .NET backend and a React/Redux TypeScript frontend.

## Pull requests

- Backend (commbank-server): [link to be added]
- Frontend (commbank-web): [link to be added]

## Tasks

| Task | What I did | Files |
|---|---|---|
| 1. Modify an existing .NET backend | Added an optional `Icon` field (`string?`) to the C# `Goal` model, matching the models diagram | [`backend/Goal.cs`](backend/Goal.cs) |
| 2. Modify an existing React/Redux frontend | Added `icon` to the TypeScript `Goal` type, showed icons on goal cards and built the "Add icon" button, icon display and `emoji-mart` picker in the goal manager, updating the Redux store | [`frontend/types.ts`](frontend/types.ts), [`frontend/GoalCard.tsx`](frontend/GoalCard.tsx), [`frontend/GoalManager.tsx`](frontend/GoalManager.tsx) |
| 3. Modify the client's requests | Wired the emoji picker to the `updateGoal` PUT request (Axios) so icons persist after a refresh | [`frontend/lib.ts`](frontend/lib.ts), [`frontend/GoalManager.tsx`](frontend/GoalManager.tsx) |
| 4. Cover your code | Wrote an xUnit test for the `GetForUser` route that checks every returned goal belongs to the requested user | [`backend/GoalControllerTests.cs`](backend/GoalControllerTests.cs) |
| 5. Create a pull request | Branched (`icons`), committed, pushed and opened pull requests describing the changes | [`pull-requests/`](pull-requests) |

The full changes against the original repositories are in [`patches/`](patches).

## Tech

C#, ASP.NET Core, MongoDB, xUnit, TypeScript, React, Redux Toolkit, styled-components, Axios, emoji-mart, Git, GitHub, Postman

## How it works

1. The user clicks **Add icon** (or an existing icon) in the goal manager and the emoji picker opens.
2. Picking an emoji updates the React state and the Redux store, so the goal card updates straight away.
3. The goal is sent to `PUT /api/Goal/{id}` and saved in MongoDB, so the icon is still there after a refresh.
