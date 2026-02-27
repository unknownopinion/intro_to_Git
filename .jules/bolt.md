## 2025-05-23 - GitHub Actions Version Pinning
**Learning:** Using `v1` or `v2` tags for GitHub Actions (like `skills/action-update-step@v1`) is risky because mutable tags can break workflows unexpectedly if the action author pushes a breaking change to that tag. It also prevents us from benefiting from newer performance improvements or bug fixes in later major versions (like `v2` which exists for `skills/action-update-step`).
**Action:** Pin actions to specific SHAs for security and stability, or at least upgrade to the latest major version (e.g., `v2` instead of `v1`) if it offers improvements, and verify compatibility. In this specific case, `skills/action-update-step` has a `v2` available.

## 2025-05-23 - Image Optimization
**Learning:** The repository contains several PNG screenshots in the `images/` directory. These are likely unoptimized.
**Action:** Compressing these images or converting them to more efficient formats (like WebP) could reduce the clone size and load time for users viewing the README, although for a learning repo, the impact might be small. However, checking `actions/checkout` fetch depth is a bigger win for CI speed in this specific repo context.
