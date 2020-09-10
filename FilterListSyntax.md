Dataset
: [FilterListSyntax.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/FilterListSyntax.json)

FilterListSyntax
: The many-to-many relationship modeling [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList) by the [Syntaxes](https://github.com/collinbarrett/FilterLists/wiki/Syntax) they implement

| Property       | Description                                                                          | Required | Sorted By |
|----------------|--------------------------------------------------------------------------------------|----------|-----------|
| `filterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |
| `syntaxId`     | `id` of [`Syntax`](https://github.com/collinbarrett/FilterLists/wiki/Syntax)         | X        | Secondary |