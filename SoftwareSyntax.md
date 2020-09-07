Dataset
: [SoftwareSyntax.json](https://github.com/collinbarrett/FilterLists/blob/master/services/directory/data/SoftwareSyntax.json)

SoftwareSyntax
: The many-to-many relationship modeling [Syntaxes](https://github.com/collinbarrett/FilterLists/wiki/Syntax) supported by [Software](https://github.com/collinbarrett/FilterLists/wiki/Software)

| Property     | Description                                                                      | Required | Sorted By |
|--------------|----------------------------------------------------------------------------------|----------|-----------|
| `softwareId` | `id` of [`Software`](https://github.com/collinbarrett/FilterLists/wiki/Software) | X        | Primary   |
| `syntaxId`   | `id` of [`Syntax`](https://github.com/collinbarrett/FilterLists/wiki/Syntax)     | X        | Secondary |