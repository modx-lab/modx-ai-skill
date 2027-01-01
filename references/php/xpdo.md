# xPDO queries: traps

String class names such as `'modResource'` work in 2.x and 3.x.

## Criteria

```php
$c[] = array('parent' => 5, 'published' => 1);    // AND
$c[] = array('id:>' => 10, 'pagetitle:LIKE' => '%news%');
$c[] = array('id:IN' => array(1, 3));             // never an empty array
$c[] = array('alias:IS' => null);
$c[] = array('parent' => 5, 'OR:id:=' => 1);      // the operator is required
$c[] = array('published' => 1, array('pagetitle:LIKE' => '%a%', 'OR:longtitle:LIKE' => '%a%'));
```

- **`'id >' => 5` without a colon is silently dropped and every row matches.** With `removeCollection` it empties the table. The same happens with `array(1, 3)` as criteria.
- A wrong field name gives an error in the log and an empty result.
- `AND` binds tighter than `OR` in a flat array. Nest a sub-array.
- Filter `published`, `deleted` and `context_key` yourself: xPDO hides nothing and checks no access.

## Query

```php
$q = $modx->newQuery('modResource', array('parent' => 5, 'published' => 1, 'deleted' => 0));
$total = $modx->getCount('modResource', $q);      // before limit()
$q->sortby('menuindex', 'ASC');
$q->sortby('id', 'ASC');                          // stable pages
$q->limit(20, 0);                                 // limit, offset
foreach ($modx->getIterator('modResource', $q) as $page) {
    $title = $page->get('pagetitle');
}
```

Joins:

```php
$q = $modx->newQuery('modResource');
$q->leftJoin('modTemplateVarResource', 'TV', array('TV.contentid = modResource.id', 'TV.tmplvarid' => 3));
$q->select($modx->getSelectColumns('modResource', 'modResource', '', array('id', 'pagetitle')));
$q->select(array('price' => 'TV.value'));
$q->where(array('modResource.parent' => 5));
$rows = ($q->prepare() && $q->stmt->execute()) ? $q->stmt->fetchAll(PDO::FETCH_ASSOC) : array();
```

- Join columns as a string. `'TV.contentid' => 'modResource.id'` compares with that text.
- A condition on the joined table in `where` turns a LEFT JOIN into an inner one. Put it in the join.
- A one-to-many join repeats rows and breaks `limit`. Page the IDs first.
- After `setClassAlias('r')` prefix every key with `r.`, and pass no criteria to `newQuery`.
- Sorting by a select alias makes `getCount` return 0. Count first.

## Write

- `save()` returns false without an exception. Check it.
- `updateCollection` and `removeCollection` are one SQL statement: no events, no cascade. Run `getCount` with the same criteria first.
- PDO is silent: check every `execute()`. Transactions need InnoDB.

## Injection

Bound values are safe. These are not: `select`, `sortby`, `groupby`, `having`, string `where`, string joins, array **keys**. Allowlist them.

```php
$by = isset($_GET['by']) && in_array($_GET['by'], array('pagetitle', 'menuindex'), true) ? $_GET['by'] : 'menuindex';
```

## N+1

`getTVValue()`, `getOne()`, `pdoField` or a snippet in each row means a query per row. Fetch once:

```php
$values = array();
if ($ids) {
    foreach ($modx->getIterator('modTemplateVarResource', array('contentid:IN' => $ids, 'tmplvarid' => 3)) as $row) {
        $values[$row->get('contentid')] = $row->get('value'); // no row = TV default
    }
}
```

Measure with `[^q^]` (queries), `[^qt^]` (their time), `[^t^]` (total), `[^s^]` (cache or database) in a test template.

To check a query, call `$q->prepare()` and log `$q->toSQL()`.
