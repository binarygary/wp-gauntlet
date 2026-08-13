# Infection

## Roles filled

- Test sensitivity through mutation testing.

## Recommended use

- Begin with pure, stable PHP modules.
- Use PHPUnit coverage to constrain mutated code.
- Inspect escaped mutations rather than optimizing only for the score.
- Exclude generated code and known equivalent mutations narrowly.
- Run on changed modules, scheduled builds, or release candidates when a full mutation pass is too expensive for every pull request.

## Limits

Mutation testing can be computationally expensive and may encourage implementation-coupled assertions. It does not replace integration or acceptance evidence.

## Reference

- [Infection documentation](https://infection.github.io/)
