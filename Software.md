Dataset
: [Software.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/Software.json)

Software
: An application, browser extension, or other utility that consumes [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property            | Description                                                                      | Required | Unique | Sorted By |
|---------------------|----------------------------------------------------------------------------------|----------|--------|-----------|
| `description`       | Brief English description of the software                                        |          |        |           |
| `downloadUrl`       | URL to download                                                                  |          |        |           |
| `homeUrl`           | URL to home page                                                                 |          |        |           |
| `id`                | Incrementing integer                                                             | X        | X      | Primary   |
| `name`              | Name                                                                             | X        | X      |           |
| `supportsAbpUrlScheme` | Does it support [abp: subscribe links](https://adblockplus.org/abp_linkfactory)? | X        |        |           |