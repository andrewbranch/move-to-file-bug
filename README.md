# move-to-new-file-bug

Repro steps:

1. Open ./src/index.ts
2. Select `ConfigSchema` and use the "Move to new file" refactor

Expected:

```ts
import { z } from "zod";

const ConfigSchema = z.object({});
```

Actual:

```ts
import type { z } from "../node_modules/zod/v4/classic/external.cjs";

const ConfigSchema = z.object({});
```