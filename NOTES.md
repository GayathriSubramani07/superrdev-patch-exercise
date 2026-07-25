# NOTES.md

## Summary of changes

- Fixed an operator-precedence bug in the task search query (backend `TaskRepository`, plus the reference `search_tasks.sql` and Oracle `task_search_package.sql`) by adding parentheses around the search conditions.
- Removed the artificial delay in `TaskController` and added a stale-response guard in the React `useTasks` hook to prevent older search responses from overwriting newer ones.
- Added validation for invalid `status` values so the API returns HTTP 400 instead of HTTP 500.
- Added validation for invalid `page` and `pageSize` values.
- Reset pagination to page 1 whenever the search query or status filter changes.
- Ensured the loading state is cleared when a request fails.

## What I chose not to change, and why

- Did not add debounce to the search input because it is a performance improvement rather than a functional bug.
- Left `System.out.println()` logging unchanged because replacing it with a logging framework is a code quality improvement outside the scope of this patch.
- Treated the entries in `data.sql` as sample application data rather than the source of the runtime bugs.

## Biggest remaining risk

The search feature still sends a request on every keystroke, which could generate unnecessary API traffic as usage grows. In addition, there are no automated tests covering these fixes, making future regressions harder to detect.

## Tools/AI used

Used both **ChatGPT** and **Claude** to discuss the bugs, understand their root causes, and review possible approaches. I implemented the code changes myself, tested each fix locally, removed temporary debugging code before submission, and wrote the final explanations based on my understanding.
