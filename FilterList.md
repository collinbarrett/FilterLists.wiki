Dataset
: [FilterList.json](https://github.com/collinbarrett/FilterLists/blob/master/services/Directory/data/FilterList.json)

FilterList
: A text file containing a list of rules for blocking or manipulating internet traffic

| Property               | Description                                                                                  | Required | Unique | Sorted By |
|------------------------|----------------------------------------------------------------------------------------------|----------|--------|-----------|
| `chatUrl`              | URL of chat room                                                                             |          |        |           |
| `description`          | Brief description in English (preferably quoted from the project)                            |          |        |           |
| `donateUrl`            | URL of donate                                                                                |          |        |           |
| `emailAddress`         | Email address to contact                                                                     |          |        |           |
| `forumUrl`             | URL of forum                                                                                 |          |        |           |
| `homeUrl`              | URL of home page                                                                             |          |        |           |
| `id`                   | Incrementing integer                                                                         | X        | X      | Primary   |
| `issuesUrl`            | URL of GitHub Issues                                                                         |          |        |           |
| `licenseId`            | `id` of [`license`](https://github.com/collinbarrett/FilterLists/wiki/License) under which it is released | X (defaults to `5`)       |           |
| `name`                 | Name in title case                                                                           | X        | X      |           |
| `onionUrl`             | URL of project's Tor / Onion page                                                            |          |        |           |
| `policyUrl`            | URL of project's policy/guidelines for types of rules                                        |          |        |           |
| `submissionUrl`        | URL of contact/submission web form                                                           |          |        |           |