Dataset
: [FilterListViewUrl.json](https://github.com/collinbarrett/FilterLists/blob/master/services/directory/data/FilterListViewUrl.json)

FilterListViewUrl
: A URL at where the [FilterList](https://github.com/collinbarrett/FilterLists/wiki/FilterList) segment is hosted.

| Property       | Description                                                                          | Required | Sorted By |
|----------------|--------------------------------------------------------------------------------------|----------|-----------|
| `filterListId` | `id` of [`FilterList`](https://github.com/collinbarrett/FilterLists/wiki/FilterList) | X        | Primary   |
| `id`           | Incrementing integer                                                                 | X        |           |
| `primariness`  | How primary the viewUrl is to the FilterList segment (null or 1 is original, 2+ is a mirror; unique per `filterListId` and `segmentNumber`) |          | Tertiary  |
| `segmentNumber`| The segment number of the viewUrl for the FilterList (for [multi-part lists](https://github.com/collinbarrett/FilterLists/issues/503))          |          | Secondary |
| `url`          | The URL                                                                              | X        |           |