Dataset
: [FilterList.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/FilterList.json)

FilterList
: A text file containing a list of rules for blocking or manipulating internet traffic

| Property               | Description                                                                                  | Required | Unique | Sorted By |
|------------------------|----------------------------------------------------------------------------------------------|----------|--------|-----------|
| `chatUrl`              | URL to chat room                                                                             |          |        |           |
| `description`          | Brief description in English (preferably quoted from the project)                            |          |        |           |
| `donateUrl`            | URL to donate                                                                                |          |        |           |
| `emailAddress`         | Email address to contact                                                                     |          |        |           |
| `forumUrl`             | URL to forum                                                                                 |          |        |           |
| `homeUrl`              | URL to home page                                                                             |          |        |           |
| `id`                   | Incrementing integer                                                                         | X        | X      | Primary   |
| `issuesUrl`            | URL to GitHub Issues                                                                         |          |        |           |
| `licenseId`            | `id` of [`license`](https://github.com/collinbarrett/FilterLists/wiki/License) under which it is released | X (defaults to `5`)       |           |
| `name`                 | Name in title case                                                                           | X        | X      |           |
| `onionUrl`             | URL to project's TOR/onion home page                                                         |          |        |           |
| `policyUrl`            | URL to project's policy/guidelines for types of rules                                        |          |        |           |
| `submissionUrl`        | URL to contact/submission web form                                                           |          |        |           |