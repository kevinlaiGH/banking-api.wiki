# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `firstname`       | string    | not null                  |
| `lastname`        | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `password`        | string    | not null                  |
