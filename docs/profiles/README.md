# Repository profiles

A repository profile selects inspection roles according to what the repository owns. Profiles are starting points; capabilities and risks may add requirements.

| Role | Plugin | Theme | Child theme | Full `wp-content` |
|---|:---:|:---:|:---:|:---:|
| Reproducible environment | Required | Required | Required | Required |
| Formatting and conventions | Required | Required | Required | Required |
| Static correctness | Required | Required | Conditional | Required |
| Unit behavior | Conditional | Conditional | Conditional | Required |
| WordPress integration | Required | Required | Conditional | Required |
| Architecture boundaries | Conditional | Conditional | Conditional | Required |
| Complexity and size | Required | Required | Required | Required |
| Acceptance flows | Conditional | Required | Required | Required |
| Visual regression | Conditional | Required | Required | Required |
| Accessibility | Conditional | Required | Required | Required |
| Security and supply chain | Required | Required | Required | Required |
| Compatibility | Required | Required | Required | Required |
| Performance budgets | Conditional | Required | Required | Required |
| Test sensitivity | Advisory | Advisory | Disabled | Advisory |

Every cell uses one of the four policy classes defined by the specification: **required**, **conditional**, **advisory**, or **disabled**. A repository declaration may strengthen a profile policy, but it must not weaken one and still claim conformance.

## Conditional triggers and scope

- **Unit behavior** runs when the repository owns executable PHP or JavaScript logic. A presentation-only stylesheet change may be `not_applicable`; a plugin, theme, or child theme with functions is not.
- **Static correctness** and **WordPress integration** run for a child theme when it owns PHP, JavaScript behavior, hooks, templates with logic, persistence, or WordPress API interactions.
- **Architecture boundaries** run when the repository declares more than one module, layer, namespace, package boundary, or dependency direction.
- Plugin **acceptance**, **visual**, and **accessibility** roles run when the plugin owns checkout, editor, admin, public, or other browser-visible interactions.
- Plugin **performance** runs when the plugin owns a user-visible critical path, persistent query behavior, remote requests, background work, or shipped browser assets.

The repository declaration must encode these triggers deterministically. An untriggered conditional role emits `not_applicable` and records the matching inputs and reason.

- [Plugin profile](plugin.md)
- [Theme profile](theme.md)
- [Child-theme profile](child-theme.md)
- [Full wp-content profile](wp-content.md)
