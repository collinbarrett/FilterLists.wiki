| Property               | Description                                                       | Required | Sorted By |
|------------------------|-------------------------------------------------------------------|----------|-----------|
| `id`                   | Incrementing integer                                              | X        | Primary   |
| `description`          | Brief English description of list, preferably quoted from project |          |           |
| `descriptionSourceUrl` | URL to `description` source if quoted                             |          |           |
| `discontinuedDate`     | Date that maintainer declared project discontinued                |          |           |
| `donateUrl`            | URL to donate to list                                             |          |           |
| `emailAddress`         | Email address to contact list                                     |          |           |
| `forumUrl`             | URL to list forum                                                 |          |           |
| `homeUrl`              | URL to list home page                                             |          |           |
| `issuesUrl`            | URL to GitHub Issues                                              |          |           |
| `licenseId`            | `id` of list `license` (default to `5`)                           | X        |           |
| `name`                 | List name (APA Title Case)                                        |          |           |
| `policyUrl`            | Policy/guidelines for the types of rules it contains              |          |           |
| `publishedDate`        | Date of first publication (format: "2015-07-30T00:00:00")         |          |           |
| `submissionUrl`        | Submission form URL                                               |          |           |
| `syntaxId`             | Syntax (uBlock Origin, Adblock Plus, hosts, etc.)                 |          |           |
| `viewUrl`              | View/download URL (typically .txt file)                           |          |           |