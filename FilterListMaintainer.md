Dataset
: [FilterListMaintainer.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/FilterListMaintainer.json)

FilterListMaintainer
: The many-to-many relationship modeling [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList) maintained by [Maintainers](https://github.com/collinbarrett/FilterLists/wiki/Maintainer)

| Property       | Description                                                                          | Required | Sorted By |
|----------------|--------------------------------------------------------------------------------------|----------|-----------|
| `filterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |
| `maintainerId` | `id` of [`Maintainer`](https://github.com/collinbarrett/FilterLists/wiki/Maintainer) | X        | Secondary |