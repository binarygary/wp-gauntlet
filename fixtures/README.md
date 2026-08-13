# Evidence conformance fixtures

The valid fixture is a representative WP Gauntlet v1 evidence envelope with complete role coverage. The rejection-case fixture applies one named mutation at a time to that valid envelope and asserts the specific schema or semantic failure it must produce. This prevents an invalid example from passing for the wrong reason.

The planned PHP validator will execute the schema and every targeted rejection case locally and in CI. Until it exists, these files are executable-contract inputs rather than a claim that automated conformance is already available.
