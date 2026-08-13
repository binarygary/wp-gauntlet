# Repository profiles

A repository profile selects inspection roles according to what the repository owns. Profiles are starting points; capabilities and risks may add requirements.

| Role | Plugin | Theme | Child theme | Full `wp-content` |
|---|:---:|:---:|:---:|:---:|
| Reproducible environment | Required | Required | Required | Required |
| Formatting and conventions | Required | Required | Required | Required |
| Static correctness | Required | Required | Conditional | Required |
| Unit behavior | Required for logic | Required for logic | Conditional | Required for logic |
| WordPress integration | Required | Required | Conditional | Required |
| Architecture boundaries | Recommended | Recommended | Optional | Required |
| Complexity and size | Required | Required | Required | Required |
| Acceptance flows | Capability-based | Required | Required | Required |
| Visual regression | UI-based | Required | Required | Required |
| Accessibility | UI-based | Required | Required | Required |
| Security and supply chain | Required | Required | Required | Required |
| Compatibility | Required | Required | Parent-focused | Environment-focused |
| Performance budgets | Capability-based | Required | Required | Required |
| Test sensitivity | Advisory | Advisory | Optional | Advisory |

“Capability-based” means the role becomes required when the repository owns that capability. A plugin with no rendered UI does not need screenshots. A plugin that owns checkout, editor, admin, or public interactions does.

- [Plugin profile](plugin.md)
- [Theme profile](theme.md)
- [Child-theme profile](child-theme.md)
- [Full wp-content profile](wp-content.md)
