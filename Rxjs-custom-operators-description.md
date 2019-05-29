#### debug

```
debug(level, message)
```

Outpus debug messages containing the value passed by the chain at that specific point preceding it with `message`. Messages will only be printed to the console if `level` is equal or greater than our current logging level.

To modify current logging level execute method `setRxJsLoggingLevel` passing desired level.
The four logging levels defined are TRACE, DEBUG, INFO and ERROR from lower to higher priority. Access them from `RxJsLoggingLevel`.

Example:
```
fromEvent(this.test.nativeElement, 'keyup').pipe(
      map((event: any) => event.target.value),
      startWith(''),
      debug(RxJsLoggingLevel.TRACE, 'debug1'),
      debounceTime(600),
      distinctUntilChanged(),
      switchMap(...),
      debug(RxJsLoggingLevel.DEBUG, 'debug2'),
    );
```

This will output `debug1: ` followed by the value passed at that point in the chain and `debug2: ` followed by the value.