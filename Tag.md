Dataset
: [Tag.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/Tag.json)

Tag
: A generic taxonomy applied to a [FilterList](https://github.com/collinbarrett/FilterLists/wiki/FilterList) to provide information about its contents and/or purpose

| Property      | Description                      | Required | Unique | Sorted By |
|---------------|----------------------------------|----------|--------|-----------|
| `description` | Brief English description of tag |          |        |           |
| `id`          | Incrementing integer             | X        | X      | Primary   |
| `name`        | Name of tag                      | X        | X      |           |
