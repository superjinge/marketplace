---
name: mybatis-oceanbase
globs:
  - "**/*Mapper.java"
  - "**/*Mapper.xml"
  - "**/mapper/**/*.xml"
  - "**/*Dao.java"
  - "**/*.sql"
diff_tokens:
  - "jdbcType=CLOB"
  - "StringReader"
  - "setCharacterStream"
  - "${"
  - "<foreach"
  - "<where>"
  - "Example"
  - "updateByExample"
  - "deleteByExample"
  - "ORDER BY"
---

# MyBatis & OceanBase / Oracle Review Rules

## [P0] OceanBase Oracle Mode CLOB/BLOB `send long data` Failure
Binding large text via `jdbcType=CLOB`, `StringReader`, or `setCharacterStream` fails on OceanBase Oracle mode with `Not supported send long data on ob oracle`.
```xml
<!-- Bad: triggers COM_STMT_SEND_LONG_DATA on OceanBase Oracle -->
INSERT INTO ext_log (id, request_body) VALUES (#{id}, #{body, jdbcType=CLOB})

<!-- Good: bind String directly (or use the repo's OB-safe TypeHandler) -->
INSERT INTO ext_log (id, request_body) VALUES (#{id}, #{body})
```

## [P0] MyBatis `${}` SQL Injection
`${...}` concatenates raw text directly into SQL before prepare. Every user- or data-derived value must use `#{...}`. Allow `${}` **only** for SQL identifiers (`ORDER BY` column, table suffix) verified against a strict static allowlist.
```xml
<!-- Bad: SQL injection -->
SELECT * FROM orders WHERE code = '${code}' ORDER BY ${sortCol}

<!-- Good: parameterized value + Java-side allowlisted sort column -->
SELECT * FROM orders WHERE code = #{code} ORDER BY ${safeSortCol}
```

## [P0] Empty Criteria in `Example` / Dynamic `<where>` Full-Table Mutation
If every `<if>` branch inside `<where>` evaluates false—or an `Example` has no criteria added—MyBatis omits `WHERE` and updates/deletes the entire table.
- **Layer 3 DAL convention check**: When the target repo declares DAL rules in `.trellis/spec/` or `.cursor/rules/` (e.g., requiring generated `Example` instead of custom XML/`@Select` for simple single-table queries), enforce those Layer 3 rules here as well.
```java
// Bad: empty criteria updates every row in the table
OrderExample ex = new OrderExample();
if (status != null) { ex.createCriteria().andStatusEqualTo(status); }
mapper.updateByExampleSelective(patch, ex);

// Good: require non-empty criteria before UPDATE/DELETE
if (ex.getOredCriteria().isEmpty() || !ex.getOredCriteria().get(0).isValid()) {
  throw new IllegalArgumentException("Refusing unfiltered batch mutation");
}
```

## [P1] `<foreach>` Empty Collection Crash & Oracle/OB `IN (...) > 1000` Limit
Passing an empty list to `<foreach>` renders invalid `IN ()` SQL; passing >1000 elements hits `ORA-01795` on Oracle and OceanBase Oracle mode.
- **Fix**: Short-circuit empty collections in Java before calling the mapper, and chunk `IN` queries into batches of `<= 1000` (e.g., `<= 500`–`1000`).

## [P2] Non-Unique `ORDER BY` Pagination Drift
Paginating on a non-unique column (e.g., `created_at`, `status`, `sort_no`) produces duplicate or skipped rows across pages when ties exist.
```sql
-- Bad: ties on created_at reorder unpredictably across pages
ORDER BY created_at DESC

-- Good: append deterministic unique primary key tie-breaker
ORDER BY created_at DESC, id DESC
```
