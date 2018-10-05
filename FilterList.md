Dataset
: [FilterList.json](https://github.com/collinbarrett/FilterLists/blob/master/data/FilterList.json)

FilterList
: A text file containing a list of rules for blocking or manipulating internet traffic

| Property               | Description                                                                                                                              | Required | Sorted By | Auto-Updated        |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------|---------------------|
| `id`                   | Incrementing integer                                                                                                                     | X        | Primary   |                     |
| `chatUrl`              | URL to chat room                                                                                                                         |          |           |                     |
| `description`          | Brief English description, preferably quoted from project                                                                                |          |           |                     |
| `descriptionSourceUrl` | URL to `description` source if quoted                                                                                                    |          |           |                     |
| `discontinuedDate`     | Date maintainer declared project discontinued or, if last update more than 2 years ago, date of last update (e.g. "2015-07-30T00:00:00") |          |           | if hosted on GitHub |
| `donateUrl`            | URL to donate                                                                                                                            |          |           |                     |
| `emailAddress`         | Email address to contact                                                                                                                 |          |           |                     |
| `forumUrl`             | URL to forum                                                                                                                             |          |           |                     |
| `homeUrl`              | URL to home page                                                                                                                         |          |           |                     |
| `issuesUrl`            | URL to GitHub Issues                                                                                                                     |          |           |                     |
| `licenseId`            | `id` of [`license`](https://github.com/collinbarrett/FilterLists/wiki/License) (default `5`)                                             | X        |           |                     |
| `name`                 | Name in title case                                                                                                                       | X        |           |                     |
| `policyUrl`            | URL to project's policy/guidelines for types of rules                                                                                    |          |           |                     |
| `publishedDate`        | Date of first publication (e.g. "2015-07-30T00:00:00")                                                                                   |          |           | if hosted on GitHub |
| `submissionUrl`        | URL to contact/submission web form                                                                                                       |          |           |                     |
| `syntaxId`             | `id` of [`syntax`](https://github.com/collinbarrett/FilterLists/wiki/Syntax)                                                             |          |           |                     |
| `viewUrl`              | URL to view/download/subscribe                                                                                                           | X        |           |                     |
| `viewUrlMirror1`       | URL to high-quality mirror of `viewUrl` (not from Wayback Machine)                                                                       |          |           |                     |
| `viewUrlMirror2`       | URL to high-quality mirror of `viewUrl` (not from Wayback Machine)                                                                       |          |           |                     |