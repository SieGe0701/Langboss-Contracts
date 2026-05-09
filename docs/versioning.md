# Versioning

LangBoss contracts use explicit version boundaries so services can evolve independently without accidental breaking changes.

## REST API

REST APIs use path versioning:

```text
/api/v1/
```

Breaking API changes require a new path version, for example `/api/v2/`.

Compatible API changes within `/api/v1/`:

- Adding optional response fields
- Adding optional request fields
- Adding new endpoints
- Adding new enum values only when all consumers tolerate unknown values

Breaking API changes:

- Removing fields
- Renaming fields
- Changing field types
- Making optional fields required
- Changing status code semantics
- Changing authentication requirements in a way that breaks existing clients

## Future Submission Idempotency

Future versions may support an `Idempotency-Key` header for `POST /api/v1/submissions` to prevent duplicate submissions caused by client retries.

This is a future architecture consideration only. It is not part of the MVP API contract.

## Events

Events include a required `schema_version` field.

Current event schema version:

```text
1.0.0
```

Event producers must publish payloads matching the schema version they declare. Consumers must reject or dead-letter messages with unknown versions until support is added.

Compatible event changes:

- Adding optional fields
- Adding new event types

Breaking event changes:

- Removing fields
- Renaming fields
- Changing field types
- Changing required-field semantics
- Reusing an existing event name for a different meaning

## Contract Repo Tags

The contracts repo uses semantic versioning tags:

```text
v1.0.0
```

Patch versions are documentation clarifications or non-breaking schema corrections.
Minor versions are backward-compatible additions.
Major versions contain breaking contract changes.
