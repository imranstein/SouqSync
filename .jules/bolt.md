## 2024-03-01 - Optimizing SQLAlchemy Pagination Counts
**Learning:** Using `select(func.count()).select_from(base.subquery())` in SQLAlchemy forces the database to evaluate the entire query (including subqueries and joins sometimes) before counting.
**Action:** Replace this pattern with `base.with_only_columns(func.count()).order_by(None)`. This directly transforms the base query into a simple count query, stripping unnecessary ordering columns, leading to a much more efficient `SELECT count(*)` execution plan.
