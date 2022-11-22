# Installing the package
```bash
npm install german-election-polls
```

# Importing (TypeScript)
```ts
import { Polls, Query, Order, DataType } from 'german-election-polls';
```

# Importing (JavaScript)
```js
const Polls = require('german-election-polls').Polls;
const Query = require('german-election-polls').Query;
const DataType = require('german-election-polls').DataType;
const Order = require('german-election-polls').Order;
```

# Receive your data
```ts
(async () => {
  const polls = new Polls();

  await polls.update();

  console.log(polls.data);
})();
```