Dataset
: [Syntax.json](https://github.com/collinbarrett/FilterLists/blob/master/data/Syntax.json)

Syntax
: A named set of rules that govern the format of a [FilterList](https://github.com/collinbarrett/FilterLists/wiki/FilterList)

| Property        | Description          | Required | Sorted By |
|-----------------|----------------------|----------|-----------|
| `id`            | Incrementing integer | X        | Primary   |
| `definitionUrl` | URL to definition    |          |           |
| `name`          | Name                 | X        |           |

Examples
| Syntax Name                             | Example Rule                                                                      |
|-----------------------------------------|-----------------------------------------------------------------------------------|
| Hosts (localhost)                       | 127.0.0.1 example.com 0.0.0.0 example.com                                         |
| Domains                                 | example.com                                                                       |
| Adblock Plus                            | example.com##.example ||example.com^                                              |
| uBlock Origin Regular                   | example.com##div:has(example) example.com##.example:style(height: 0px !important) |
| AdGuard                                 | example.com#$#.example { height: 0px !important }                                 |
| uMatrix / uBlock Origin Dynamic         | _ example.com script                                                              |
| URLs                                    | https://www.example.com/                                                          |
| IPs (Singular or singular+range)        | 123.45.67.89                                                                      |
| Tracking Protection List (IE)           | -d example.com /example/                                                          |
| Nano Adblocker Static                   | example.com##+js(nanop-easy-set-cookie.js, __example=true)                        |
| MinerBlock                              | *://*.example.com/*                                                               |
| Non-localhost hosts                     | 123.45.67.89 example.com                                                          |
| IPs (Range-only)                        | 12.34.56.78-123.45.67.89                                                          |
| Domains with wildcards                  | *.example.com                                                                     |
| uBlock Origin scriptlet injection       | example.com##+js(abort-current-inline-script.js, Example)                         |
| Privoxy action file                     | .example.com                                                                      |
| dnsmasq domains list                    | address=/example.com/127.0.0.1                                                    |
| uBlock Origin !#include-tag compilation | !#include ExampleList.txt                                                         |
|                                         |                                                                                   |