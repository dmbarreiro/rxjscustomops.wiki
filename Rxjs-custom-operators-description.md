#### debug

```
debug(level, message)
```

Outpus debug messages containing the value passed by the chain at that specific point preceding it with `message`. Messages will only be printed to the console if `level` is equal or greater than our current logging level.

To modify current logging level execute method `setRxJsLoggingLevel` passing desired level.
The four logging levels defined are TRACE, DEBUG, INFO and ERROR from lower to higher priority. Access them from `RxJsLoggingLevel`. INFO is the default selected logging level.

Example usage:

```
import { of } from 'rxjs';

import { customOps } from '@dmbarreiro/rxjscustomops';

const testOb = of(1, 2, 3);
testOb.pipe(
  customOps.debug(customOps.RxJsLoggingLevel.INFO, 'info')
).subscribe();
```

Output

```
info: 1
info: 2
info: 3
```