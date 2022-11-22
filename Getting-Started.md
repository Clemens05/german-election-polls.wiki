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

# Filter your data
```ts
const query = polls.select([
  Query.Survey.Release.isGreater(new Date('2021-11-21'))
]);
```
The example above filters the data and only returns the surveys that were released after 2021-11-21.

# Sort your data
```ts
const query = polls.select([
  Query.Survey.Sort.byParticipants(Order.Asc),
]);
```
The example above filters the data and returns the surveys filtered by the participants in ascending order.

```ts
const query = polls.select([
  Query.Survey.Sort.allResults(Order.Desc),
]);
```
The example above filters the data and returns the surveys with the results filtered in descending order.