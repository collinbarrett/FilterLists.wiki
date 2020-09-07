Dataset
: [FilterList.json](https://github.com/collinbarrett/FilterLists/blob/master/services/directory/data/FilterList.json)

FilterList
: A text file containing a list of rules for blocking or manipulating internet traffic

| Property               | Description                                                                                  | Required | Sorted By | Auto-Updated        |
|------------------------|----------------------------------------------------------------------------------------------|----------|-----------|---------------------|
| `id`                   | Incrementing integer                                                                         | X        | Primary   |                     |
| `chatUrl`              | URL to chat room                                                                             |          |           |                     |
| `description`          | Brief English description, preferably quoted from project                                    |          |           |                     |
| `donateUrl`            | URL to donate                                                                                |          |           |                     |
| `emailAddress`         | Email address to contact                                                                     |          |           |                     |
| `forumUrl`             | URL to forum                                                                                 |          |           |                     |
| `homeUrl`              | URL to home page                                                                             |          |           |                     |
| `issuesUrl`            | URL to GitHub Issues                                                                         |          |           |                     |
| `licenseId`            | `id` of [`license`](https://github.com/collinbarrett/FilterLists/wiki/License)               |          |           |                     |
| `name`                 | Name in title case                                                                           | X        |           |                     |
| `onionUrl`             | URL to project's TOR/onion home page                                                         |          |           |                     |
| `policyUrl`            | URL to project's policy/guidelines for types of rules                                        |          |           |                     |
| `submissionUrl`        | URL to contact/submission web form                                                           |          |           |                     |