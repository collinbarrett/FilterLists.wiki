Dataset
: [Software.json](https://github.com/collinbarrett/FilterLists/blob/master/services/directory/data/Software.json)

Software
: An application, browser extension, or other utility that consumes [FilterLists](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property            | Description                                                                      | Required | Sorted By |
|---------------------|----------------------------------------------------------------------------------|----------|-----------|
| `description`       | A brief English description of the software                                      |          |           |
| `downloadUrl`       | URL to download                                                                  |          |           |
| `homeUrl`           | URL to home page                                                                 |          |           |
| `id`                | Incrementing integer                                                             | X        | Primary   |
| `name`              | Name                                                                             | X        |           |
| `supportsAbpUrlScheme` | Does it support [abp: subscribe links](https://adblockplus.org/abp_linkfactory)? | X        |           |