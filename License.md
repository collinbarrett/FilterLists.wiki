Dataset
: [License.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/License.json)

License
: A legal document governing the use or redistribution of a [FilterList](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property               | Description                | Required | Unique | Sorted By |
|------------------------|----------------------------|----------|--------|-----------|
| `id`                   | Incrementing integer       | X        | X      | Primary   |
| `name`                 | Name                       | X        | X      |           |
| `permitsCommercialUse` | Is commercial use allowed? | X        |        |           |
| `permitsDistribution`  | Is distribution allowed?   | X        |        |           |
| `permitsModification`  | Is modification allowed?   | X        |        |           |
| `url`                  | Home page URL              |          |        |           |