🚨 🚨 🚨

# **⚠ The following code can completely erase your database. Do not use it on a production server!**

🚨 🚨 🚨

# Code Tests
Rhobooru features thorough automated code testing. These tests can be run simply by calling `./vendor/bin/phpunit` from within the root of the site, per Laravel's documentation. The default configuration will be loaded from `phpunit.xml`.

Within `phpunit.xml`, there are two settings that may be of particular interest:
1. `phpunit.php.env.DB_CONNECTION` determines the database that will be used for testing. By default, this is set to an in-memory SQLite database for performance reasons. You can change this to any of the connections listed in `config\database.php:connections`.

2. `phpunit.logging`. If you want to see code coverage statistics, run the tests, then open `test_coverage\index.html` in your browser. When using xdebug, logging can dramatically slow the tests. If you have phpdbg installed, you can run `php artisan test` for better performance.

# Performance Tests

## Search Facilities
Searching is a critical function in rhobooru and its performance can depend greatly on underlying hardware and software settings. To help with benchmarking and resource estimates, there are some tools available to quickly test searching at whatever scale you'd like.

### Search Benchmark Seeder
`database\seeds\SearchBenchmarkSeeder.php` is a class that can rapidly seed the database with huge quantities of searchable data. It can be run with the following commands:

`php artisan test:write-search-benchmark`

`php artisan test:load-search-benchmark`

The former command uses optimized code to write bare arrays to CSV files (one per table) for `tags`, `records`, and `record_tag`. By default, it creates 60k tags, 5M records, and ~100M record_tags, at between 5 and 40 tags per record. 

The latter command then uses MySQL's `LOAD DATA INFILE` command to rapidly load the CSVs into their respective tables. It also starts by running `php artisan migrate:refresh` and running the `database\seeds\DefaultValuesSeeder.php` class (to satisfy foreign key constraints).

These default row counts are based on rhobooru's intended worst-case production size but can be changed freely, to match your own worst-case estimates. Using these techniques, this seeder is able to load all ~100M rows in just a few minutes without using excessive amounts of RAM. It will require something like 20GB of free disk space for both the CSVs and the database tables.

Due to the excessive time taken to seed over a hundred million rows through Eloquent or even direct DB::insert()s, MySQL's `LOAD DATA INFILE` is the most viable solution. If you're not using MySQL, you will need to change the load portion of `database\seeds\SearchBenchmarkSeeder.php`, however that is the simpler part of the seeder.

Factories also take too long and use too much RAM for practical usage in writing the CSVs. The seeder instead manually appends each value corresponding to the columns in the destination tables. If you make changes to the tables listed above, you'll need to make corresponding changes to the table's function in the seeder, if you want to use this test code. 

Once the data is loaded, you can test the search functionality through a front end, the API, or by calling the relevant code within `php artisan tinker`. However, some front-end methods my not work, since the seeded records don't really exist.