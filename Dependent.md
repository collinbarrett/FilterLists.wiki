Dataset
: [Dependent.json](https://github.com/collinbarrett/FilterLists/blob/master/data/Dependent.json)

Dependent
: The many-to-many relationship modeling [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList) dependent on other [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property                 | Description                                                                                                    | Required | Sorted By  |
|--------------------------|----------------------------------------------------------------------------------------------------------------|----------|------------|
| `dependentFilterListId`  | `id` of dependent [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList)                 | X        | Primary    |
| `dependencyFilterListId` | `id` of dependency (prerequisite) [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        |  Secondary |