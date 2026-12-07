## Support icons on goals (backend)

### What changed
- **`Models/Goal.cs`:** added an optional `Icon` field (`string?`) to the `Goal` model, placed between `TagIds` and `UserId` to match the models diagram. The field is nullable, so existing goals without an icon still load correctly.
- **`CommBank.Tests/GoalControllerTests.cs`:** covered the `GetForUser` route (`GET /api/Goal/User/{id}`) with an xUnit test.

### Why
Users want to pick an emoji icon for each savings goal. The API needs to store and return that icon so the frontend can display it and keep it after a page refresh.

### How it was tested
- Postman: `GET /api/Goal` returned goals without `icon` before the change and with `icon` after it.
- Postman: after picking an emoji in the web app, the goal's `icon` was saved and returned by the API.
- `dotnet test`: all `GoalControllerTests` pass. The new `GetForUser` test checks that the result is not null, has the expected number of goals and that every goal is a `Goal` belonging to the requested user. The fake goals are given a real `UserId` so the ownership check compares actual values.

### Related
Frontend changes: [commbank-web pull request link]
