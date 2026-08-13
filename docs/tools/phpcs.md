# PHP_CodeSniffer

## Roles filled

- Formatting and conventions.
- Selected WordPress security conventions through WordPress Coding Standards.

## Recommended use

- Use a committed ruleset.
- Include WordPress Coding Standards for WordPress-owned PHP.
- Separate auto-fixable formatting from diagnostic rules in developer feedback.
- Configure the minimum supported PHP version when using compatibility sniffs.
- Exclude generated, vendor, and built assets explicitly.
- Baseline legacy findings only through narrow path/rule exclusions.

## Strong at

- deterministic source conventions;
- escaping, sanitization, nonce, SQL, and naming patterns covered by configured sniffs;
- fast changed-file feedback.

## Does not replace

PHPStan, tests, or threat modeling. A sniff generally sees syntax patterns, not complete runtime data flow.

## References

- [PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer)
- [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards)
