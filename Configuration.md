# Configuration

## config/database.yml

CASinoCore uses this file to configure the database connection.

You can learn how to configure various databases by reading the [official Rails documentation](http://guides.rubyonrails.org/getting_started.html#configuring-a-database).

Be sure to load the database schema when you change the underlying database:

    bundle exec rake casino_core:db:schema:load

In production it would be:

    DATABASE_ENV=production bundle exec rake casino_core:db:schema:load

After an update of the CASino gem, run:

    bundle exec rake casino_core:db:migrate

## config/cas.yml
### Authenticators