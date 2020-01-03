## `users`
| column name       | type .    | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | required: true            |
| `firstname`       | string    | required: true            |
| `lastname`        | string    | required: true            |
| `email`           | string    | required: true            |         
| `password`        | string    | required: true            |
| `balance`         | integer   | default: 0                |

## `accounts`
| column name       | type .    | details                   |
|:------------------|:---------:|:--------------------------|
| `userId`          | integer   |                           |
| `bsb`             | integer   | required: true            |
| `accountNumber`   | integer   | required: true            |
| `accountName`     | string    | required: true            |         
| `accountType`     | string    |                           |


