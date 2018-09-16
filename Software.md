Dataset
: [Software.json](https://github.com/collinbarrett/FilterLists/blob/master/data/Software.json)

Software
: An application, browser extension, or other utility that consumes [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property            | Description                                                                                 | Required | Sorted By |
|---------------------|---------------------------------------------------------------------------------------------|----------|-----------|
| `id`                | Incrementing integer                                                                        | X        | Primary   |
| `downloadUrl`       | URL to download                                                                             |          |           |
| `homeUrl`           | URL to home page                                                                            |          |           |
| `isAbpSubscribable` | Boolean marking support for [abp: subscribe links](https://adblockplus.org/abp_linkfactory) | X        |           |
| `name`              | Name                                                                                        | X        |           |