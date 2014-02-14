In ViMbAdmin V3, we really tried to move away from calling this project a replacement for Postfix Admin and stepped away from the easy migration path. Unfortunately this also affects ViMbAdmin2.

We will provide a migration path from V2 but we just haven't gotten around to it yet.

That said, it should be relatively easy as we've kept the table and column names the same were possible. Essentially, it's just a bunch of SQL queries. See the Postfix Admin -> ViMbAdmin2 migration guide for an example.

We'd really love if someone contributed the necessary SQL statements and a generic guide for this.