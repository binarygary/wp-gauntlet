# PHPStan

## Roles filled

- Static correctness.
- Some architecture and API-contract policies through custom rules.

## Recommended use

- Install WordPress stubs and a maintained WordPress extension.
- Load the repository’s Composer autoloader and any necessary project stubs.
- Begin at the strictest rule level the repository can sustain without broad ignores.
- Commit a baseline only for existing findings.
- Fail any baseline growth and generate stable error identifiers where possible.
- Analyze runtime code; include tests separately if their correctness is valuable.

## WordPress considerations

Dynamic hooks, globals, magic properties, and third-party APIs may need stubs or extensions. Prefer improving the model over ignoring whole paths.

## Does not replace

Runtime integration tests. Static analysis cannot establish hook timing, database contents, or browser behavior.

## References

- [PHPStan documentation](https://phpstan.org/documentation)
- [WordPress extensions for PHPStan](https://github.com/szepeviktor/phpstan-wordpress)
- [WordPress stubs](https://github.com/php-stubs/wordpress-stubs)
