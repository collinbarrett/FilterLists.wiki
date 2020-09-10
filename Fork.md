Dataset
: [Fork.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/Fork.json)

Fork
: The many-to-many relationship modeling [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList) derived from other [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property               | Description                                                                                   | Required | Sorted By |
|------------------------|-----------------------------------------------------------------------------------------------|----------|-----------|
| `forkFilterListId`     | `id` of fork [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList)     | X        | Secondary |
| `upstreamFilterListId` | `id` of upstream [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |