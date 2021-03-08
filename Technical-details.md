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



structures

authenticated and guest user repositories

events and listeners

queue and background processing

learning service