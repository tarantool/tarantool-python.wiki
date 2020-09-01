# PEP 249 -- Database API 

## How to use 

Simple example:

```python
#!/usr/bin/env python

# In tarantool console:
#
# tarantool> box.cfg{listen = 'localhost:3301'}
# tarantool> box.schema.user.create('me', {password = 'secret'})
# tarantool> box.schema.user.grant('me','read,write,execute,create,drop,alter','universe')

from pprint import pprint
from tarantool.dbapi import connect

connection = connect(host='localhost', port=3301, user='me', password='secret')
connection.autocommit = True  # see Caveats below
cursor = connection.cursor()
cursor.execute('SELECT :foo, :bar', {'foo': 5, 'bar': 6}) 
res = cursor.fetchall()
pprint(res)
```

Read [PEP 249][PEP-0249] for the full API description.

## Caveats

The module enables autocommit mode by default, which is reflected in the `<connection object>.autocommit` property. This default will be changed when [interactive transactions support](https://github.com/tarantool/tarantool/issues/2016) will land into tarantool and will implemented in the module (it is PEP 249 requirement). Code that rely on the autocommit mode should either verify the property or explicitly set it to `True`.

The standard obligates an implementation to make database changes made using a connection immediately visible by all cursors of the same connection. The module does not invalidate data already fetched by a cursor in case of DML / DDL operation issued using the same connection. This should be fixed in the future.

The standard marked as deprecated usage of `<cursor object>.execute(operation[, parameters])` as alias for `<cursor object>.executemany(operation, seq_of_parameters)` with `parameters` passed as a list of tuples. The module does not allow this usage of `execute()`. Use `executemany()` instead.

## Support status

### Core features

#### Unsupported

* No type objects are defined yet ([#175][#175]).
* `<cursor>.description` (result set metadata) is not supported yet ([#176][#176]).
* Transactions are not supported ([not supported](https://github.com/tarantool/tarantool/issues/2016) in tarantool).
* Optional `<cursor>.callproc()` and `<cursor>.nextset()` are no supported (no SQL/PMS support in tarantool) ([#171][#171]).

#### Emulated

* Cursors are emulated (not supported in tarantool). A whole result set is fetched on `execute*()`.
* Prepared statements are emulated (supported in tarantool since [2.3.0-334-g0e1b20c36][2.3.0-334-g0e1b20c36]).

#### Supported

All remaining.

`paramstyle` is defined as `'named'`, but `'qmark'` is also supported. When `<cursor object>.execute(operation[, parameters])` is called with mapping `parameters`, `'named'` convention is used, but if `parameter` is a sequence, `'qmark'` is in effect. The same for `<cursor object>.executemany(operation, seq_of_parameters)`.

TBD: A behaviour of `rowcount` and `fetch*()` after `executemany()`.

Example:

```python
cursor.execute('SELECT :foo, :bar', {'foo': 5, 'bar': 6})
cursor.execute('SELECT ?, ?', [5, 6])
```

### Extensions (defined in PEP 249)

The [standard warning messages](https://www.python.org/dev/peps/pep-0249/#optional-db-api-extensions) are not issued yet ([#169][#169]).

#### Supported

* "DB-API extension connection.<exception> used"
* "DB-API extension cursor.lastrowid used"

#### Unsupported

TBD

### Extensions (non-standard)

Both `'named'` and `'qmark'` parameters style are supported. See `paramstyle` above for details.

`<connection object>.autocommit` property. See 'Caveats' above for details.

## Further reading

* https://www.python.org/dev/peps/pep-0249/
* https://wiki.python.org/moin/DbApi3
* https://mail.python.org/mailman/listinfo/db-sig

[PEP-0249]: https://www.python.org/dev/peps/pep-0249/
[#170]: https://github.com/tarantool/tarantool-python/issues/170
[#169]: https://github.com/tarantool/tarantool-python/issues/169
[#171]: https://github.com/tarantool/tarantool-python/issues/171
[#175]: https://github.com/tarantool/tarantool-python/issues/175
[#176]: https://github.com/tarantool/tarantool-python/issues/176
[2.3.0-334-g0e1b20c36]: https://github.com/tarantool/tarantool/commit/0e1b20c36865fde705b30303301d4b7091319b9e