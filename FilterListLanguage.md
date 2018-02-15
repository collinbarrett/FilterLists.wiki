Dataset
: [FilterListLanguage.json](https://github.com/collinbarrett/FilterLists/blob/master/data/FilterListLanguage.json)

FilterListLanguage
: The many-to-many relationship modeling [Languages](https://github.com/collinbarrett/FilterLists/wiki/Language) targeted by [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property       | Description                                                                          | Required | Sorted By |
|----------------|--------------------------------------------------------------------------------------|----------|-----------|
| `filterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |
| `languageId`   | `id` of [`Language`](https://github.com/collinbarrett/FilterLists/wiki/Language)     | X        | Secondary |