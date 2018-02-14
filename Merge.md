# [Merge.json](https://github.com/collinbarrett/FilterLists/blob/master/data/Merge.json)

Merge
: The many-to-many relationship modeling FilterLists combining a collection of other FilterLists

| Property               | Description                                                                                   | Required | Sorted By |
|------------------------|-----------------------------------------------------------------------------------------------|----------|-----------|
| `mergeFilterListId`    | `id` of merge [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList)    | X        | Primary   |
| `upstreamFilterListId` | `id` of upstream [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Secondary |