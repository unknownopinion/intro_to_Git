## 2024-03-XX - GitHub Action version optimizations
**Learning:** The memory context suggests that workflows should utilize `actions/checkout@v4` to leverage Node 20. Similarly, `skills/action-update-step@v2` should be used. Using newer versions of these standard actions often leads to better performance due to newer runtimes and bug fixes.
**Action:** Update the versions of GitHub Actions used in all workflow files.
