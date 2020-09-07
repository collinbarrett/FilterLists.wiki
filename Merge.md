Dataset
: [Merge.json](https://github.com/collinbarrett/FilterLists/blob/master/services/directory/data/Merge.json)

Merge
: The many-to-many relationship modeling [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList) combining a collection of other [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property               | Description                                                                                   | Required | Sorted By |
|------------------------|-----------------------------------------------------------------------------------------------|----------|-----------|
| `includedInFilterListId`    | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) in which it is included    | X        | Primary   |
| `includesFilterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) which includes it | X        | Secondary |