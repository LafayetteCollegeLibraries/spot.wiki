Coming from a background of using a MySQL GUI console (s/o to [SequelPro] for the ease of use), I ran into a few headaches setting up PostgreSQL in this app. In an effort to save brainspace, here's how (I think) it gets set up.

    CREATE USER spot_user WITH PASSWORD 'password';
    ALTER USER spot_user CREATEDB;
    CREATE DATABASE spot_dev OWNER spot_user;
    GRANT ALL ON DATABASE spot_dev TO spot_user;
    CREATE DATABASE spot_test OWNER spot_user;
    GRANT ALL ON DATABASE spot_test TO spot_user;

**note**: Update `spot_user` to the appropriate name. See [config/database.yml] for up-to-date database names. You'll need to do this process for the production server as well.

some info:
==========

the development + test databases are linked (sort of) so that when the development database
is reset (using `rails db:reset`), the test database is also reset
(see [rails@v5.1.5:activerecord/lib/active_record/tasks/database_tasks.rb#L312-L313][rails-db-source]).
to avoid permission headaches, use the same user for development/test.


[SequelPro]: https://github.com/sequelpro/sequelpro
[config/database.yml]: https://github.com/LafayetteCollegeLibraries/spot/blob/master/config/database.yml
[rails-db-source]: https://github.com/rails/rails/blob/v5.1.5/activerecord/lib/active_record/tasks/database_tasks.rb#L299-L300

notes
=====

be sure to install `postgresql-libs` and `postgresql-devel` so that the `pg` gem can hook into PostgreSQL.