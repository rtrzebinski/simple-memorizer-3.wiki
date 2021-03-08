### Testing

Automated tests are divided into 3 groups / namespaces:

- Functional -> tests of entire feature flows
- Integration -> tests involving multiple classes
- Unit -> tests of given unit (class)

SQLite database with `:memory:` connection type is used when a test needs to use DB. This significantly improved testing performance by eliminating I/O latency.

In order to run tests in parallel `paratestphp/paratest` is used. Command to run tests in 2 threads is:

```
./vendor/bin/paratest --runner SqliteRunner
```

### Structures and repositories

In `App\Structures` namespace there are structures and repositories. 

Structures represent denormalised data fetched from the database. Unlike arrays these have typed fields, which makes them easier to use and more IDE friendly.

Repositories are executing SQL queries and returning results as structures or collections of structures.

This approach is faster than using models because typically a single query can produce data required for the entire view significantly increasing loading speed. With Eloquent - even using eager loading - total execution time is slower and number of queries bigger.

### Authenticated and guest user repositories

events and listeners

queue and background processing

learning service