Dataset
: [FilterListLanguage.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/FilterListLanguage.json)

FilterListLanguage
: The many-to-many relationship modeling [Languages](https://github.com/collinbarrett/FilterLists/wiki/Language) targeted by [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property       | Description                                                                          | Required | Sorted By |
|----------------|--------------------------------------------------------------------------------------|----------|-----------|
| `filterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |
| `iso6391`      | `iso6391` of [`Language`](https://github.com/collinbarrett/FilterLists/wiki/Language)| X        | Secondary |