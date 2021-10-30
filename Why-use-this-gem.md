
<h1 align="center">PgRls<h2 align="center">PostgreSQL Row Level Security<br />The Rails right way to do multitenancy</h2></h1>

### Why use this gem?

Currently, the most famous implementation on rails multitenancy is: Apartment Gem (from Influitive), ActiveRecordMultiTenant (from Citus) and the rails 6.1 way, DB sharding

there are many issues with the Apartment and rails 6.1 approach when dealing with a huge amount of schemas/databases mainly when you most run a scale migration or when you have to change default values on a table, this is because you would need to run this migration on each tenant, and that very cost-efficient. and Citus's approach gets expensive in the long run. 

thankfully PostgreSQL came with a great solution on PostgreSQL V9 but it had some performance issue that was solved on PostgreSQL V10. This approach allows you to keep specific tables behind a 'special id' which can be later on partitioned with PostgreSQL new tools

my approach is mainly focused on PostgreSQL and how they recommend you to implement RLS, and most of my queries are executed with SQL statements which help us a bit when dealing with performance issues when running the migration. I tried to mix the best of rails with the best of PostgreSQL functions.

what is even better on my approach is that when you start running your special pg search function, there will be no downfall because all data is secure and under the same DB. also you will gain the ability to log as a superuser and get your statistics.

I can keep going but I think, for now, I made my point clear if you'd like I encourage you to check out the gem I'm sure you'll enjoy it. Don't forget to leave a start and donate if you can to show your supports!. I would keep on maintaining it and upgrading it to be a more generic tool