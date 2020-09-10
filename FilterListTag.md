Dataset
: [FilterListTag.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/FilterListTag.json)

FilterListTag
: The many-to-many relationship modeling [Tags](https://github.com/collinbarrett/FilterLists/wiki/Tag) applied to [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property       | Description                                                                          | Required | Sorted By |
|----------------|--------------------------------------------------------------------------------------|----------|-----------|
| `filterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |
| `tagId`        | `id` of [`Tag`](https://github.com/collinbarrett/FilterLists/wiki/Tag)               | X        | Secondary |