* [Databases](#databases)
* [NoSQL Databases](#nosqldatabases)
* [Graph Databases](#graph-databases)
* [In-Memory Databases](#in-memory-databases)
* [Offline First](#offline-first)

### Databases
* [Awesome DB](https://github.com/numetriclabz/awesome-db)
* [When to Choose SQL and When to Choose NoSQL](https://blog.jooq.org/2016/09/28/when-to-choose-sql-and-when-to-choose-nosql/)
* [SQL is the perfect interface](http://dangoldin.com/2017/04/11/sql-is-the-perfect-interface/) by [@dangoldin](https://twitter.com/dangoldin)
* [Databases 101: ACID, MVCC vs Locks, Transaction Isolation Levels, and Concurrency](http://ithare.com/databases-101-acid-mvcc-vs-locks-transaction-isolation-levels-and-concurrency/)
* Saga Pattern - Eventual Consistency
  - [Applying the Saga Pattern](https://speakerdeck.com/caitiem20/applying-the-saga-pattern)
  - [Compensating Transaction Pattern](https://msdn.microsoft.com/en-us/library/dn589804.aspx)
  - [Distributed Transactions: The Icebergs of Microservices](http://www.grahamlea.com/2016/08/distributed-transactions-microservices-icebergs/)
    + _The solution to distributed transactions in microservices is simply to avoid them like the plague._
* [11 cutting-edge databases worth exploring now](http://www.infoworld.com/article/2984469/database/11-cutting-edge-databases-worth-exploring-now.html)
  - [FaunaDB](http://faunadb.com/) | [ArangoDB](https://github.com/arangodb/arangodb) | [OrientDB](http://orientdb.com/) | [Crate.io](https://crate.io/) | [CockroachDB](http://www.cockroachlabs.com/) | [RethinkDB](http://rethinkdb.com/)| [InfluxDB](http://www.influxdb.com/) | [Clustrix](http://www.clustrix.com/) | [NuoDB](http://www.nuodb.com/) | [VoltDB](http://voltdb.com/) | [MemSQL](http://www.memsql.com/)
* [DB-engines](http://db-engines.com/en/)
  - [ArangoDB vs. Realm vs. RethinkDB](http://db-engines.com/en/system/ArangoDB%3BRealm%3BRethinkDB)
* [**RethinkDB links**](https://github.com/ngEdmundas/awesome-technology/wiki/RethinkDB)
* [**GUN links**](https://github.com/ngEdmundas/awesome-technology/wiki/GUN)
* [CockroachDB](https://www.cockroachlabs.com/)
  - [CockroachDB beta-20160829](https://jepsen.io/analyses/cockroachdb-beta-20160829)
* [PipelineDB](https://www.pipelinedb.com/)
* [OrientDB](http://orientdb.com/)
  - [LiveQuery](http://orientdb.com/livequery/)
* [Firebase](http://firebase.com)
  - [Awesome Firebase](https://github.com/afonsopacifer/awesome-firebase)
  - [Firebase alternatives](https://github.com/este/este/issues/916)
  - [Google launches Firebase Cloud Messaging for the web](http://venturebeat.com/2016/10/17/google-launches-firebase-cloud-messaging-for-the-web/)
  - [Reasons not to Use Firebase](https://crisp.im/blog/why-you-should-never-use-firebase-realtime-database/)
  - [Firebase: the great, the meh, and the ugly](https://medium.com/@Pier/firebase-the-great-the-meh-and-the-ugly-a07252fbcf15)
  - [Firebase Security Rules](https://code.tutsplus.com/articles/quick-tip-firebase-database-security-rules--cms-27926)
  - [Firebase review — 9 months in](https://medium.com/@paulbreslin/firebase-review-9-months-in-cc7c3e1baf7e)
  - [Cloud Functions for Firebase](https://firebase.google.com/features/functions/)
    + [Introducing Cloud Functions for Firebase](https://firebase.googleblog.com/2017/03/introducing-cloud-functions-for-firebase.html)
* ArangoDB - document, graph, key/value NoSQL DB
  - [AQL - SQL-like query language](https://docs.arangodb.com/3.0/AQL/index.html)
  - [Foxx - JS framework](https://www.arangodb.com/why-arangodb/foxx/) - write microservices in ArangoDB, powered by V8
  - [Java driver](https://github.com/arangodb/arangodb-java-driver)
* [Aerospike](http://www.aerospike.com/) - open source distributed database - delivers speed and scale
  - [Java client](http://www.aerospike.com/docs/client/java)
* [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/)
  - [InfluxCloud](https://cloud.influxdata.com/)
* [Neo4J](https://neo4j.com/)
  - [Awesome Neo4J](https://github.com/neueda/awesome-neo4j)
* [Dragon - A Distributed Graph Query Engine](https://code.facebook.com/posts/1737605303120405/dragon-a-distributed-graph-query-engine/)
* [Hot Databases 2016](https://elixirforum.com/t/hot-databases-2016/311/25)
* [PostgreSQL](https://www.postgresql.org/)
  - [Awesome PostgreSQL](https://github.com/dhamaniasad/awesome-postgres)
  - [PostgreSQL 9.6 Released!](https://www.postgresql.org/about/news/1703/) 2016-09-29
  - [How Twitch Uses PostgreSQL](https://blog.twitch.tv/how-twitch-uses-postgresql-c34aa9e56f58)
  - [Postage](https://github.com/workflowproducts/postage) - a fast replacement for PGAdmin
  - [Postico](https://eggerapps.at/postico/) - A Modern PostgreSQL Client for the Mac
  - [pgModeler](https://github.com/pgmodeler/pgmodeler) - open source data modeling tool designed for PostgreSQL
  - [repmgr](http://repmgr.org/) - Replication Manager for PostgreSQL clusters
  - [Is PostgreSQL good enough?](http://renesd.blogspot.lt/2017/02/is-postgresql-good-enough.html)
  - [Getting Started With JSONB in Postgres](http://www.craigkerstiens.com/2017/03/12/getting-started-with-jsonb-in-postgres/)
  - [A Preview of Coming Features in PostgreSQL 10](https://www.infoq.com/news/2017/04/postgresql-10-features)
* [TimescaleDB](http://www.timescale.com/) - An open-source time-series database optimized for fast ingest and complex queries
  - [on GitHub](https://github.com/timescale/timescaledb/)
  - [PDF](http://www.timescaledb.com/papers/timescaledb.pdf)
  - [How it works](http://www.timescale.com/how-it-works.html)
  - [When Boring is Awesome: Building a scalable time-series database on PostgreSQL](https://blog.timescale.com/when-boring-is-awesome-building-a-scalable-time-series-database-on-postgresql-2900ea453ee2)
  - [Hacker News](https://news.ycombinator.com/item?id=14035416)
* MySQL, MariaDB, Percona
  - [Awesome MySQL](https://github.com/shlomi-noach/awesome-mysql)
  - [MariaDB](https://mariadb.org/)
  - [MySQL 8.0: The end of MyISAM](https://www.percona.com/blog/2016/10/11/mysql-8-0-end-myisam/)
* [ScyllaDB](http://www.scylladb.com/)
* [Riak](http://basho.com/products/)
* [Apache Cassandra](http://cassandra.apache.org/)
* [VoltDB](https://voltdb.com/)
  - [Podcast](http://softwareengineeringdaily.com/2016/02/23/voltdb-and-in-memory-databases-with-john-hugg/)
* [SQLite](https://www.sqlite.org/)
  - [Working with SQLite Databases using Python and Pandas](https://www.dataquest.io/blog/python-pandas-databases/)
* [MongoDB](https://www.mongodb.org/)
  - [on GitHub](https://github.com/mongodb/mongo)
  - [Awesome MongoDB](https://github.com/ramnes/awesome-mongodb)
  - [MongoDB: The Good, The Bad, and The Ugly](https://dzone.com/articles/mongodb-the-good-the-bad-and-the-ugly)
* [CouchDB](http://couchdb.apache.org/)
  - [on GitHub](https://github.com/apache/couchdb)
* [Noms](https://github.com/attic-labs/noms) - versioned, forkable, syncable database
* [Git as a NoSql database](https://www.kenneth-truyers.net/2016/10/13/git-nosql-database/)
* [Datanet](http://datanet.co/)
  - [Datanet: A New CRDT Database That Let's You Do Bad Bad Things To Distributed Data](http://highscalability.com/blog/2016/10/17/datanet-a-new-crdt-database-that-lets-you-do-bad-bad-things.html)
  - [CRDT](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type) - Conflict-free replicated data type
  - [Readings in conflict-free replicated data types](http://christophermeiklejohn.com/crdt/2014/07/22/readings-in-crdts.html)
  - [Strong Eventual Consistency and Conflict-free Replicated Data Types](https://www.microsoft.com/en-us/research/video/strong-eventual-consistency-and-conflict-free-replicated-data-types/) (video) by Marc Shapiro
* Replex
  - [Replex: A scalable, highly available multi-index data store](https://blog.acolyer.org/2016/10/27/replex-a-scalable-highly-available-multi-index-data-store/)
* [RocksDB](http://rocksdb.org/) (Facebook Open Source)
  - [Rocksplicator](https://github.com/pinterest/rocksplicator) (Pinterest)
* [CloudBoost](https://cloudboost.io/)
* [kvstore.io](http://www.kvstore.io/)
* [Hypertable](http://www.hypertable.org/)
* [RavenDB](https://ravendb.net/)
* [DBeaver](http://dbeaver.jkiss.org/) - Universal SQL Client
  - Free multi-platform database tool for developers, SQL programmers, database administrators and analysts
  - Supports all popular databases: MySQL, PostgreSQL, SQLite, Oracle, DB2, SQL Server, Sybase, Teradata, MongoDB, Cassandra, Redis, etc.
* [ToroDB](https://github.com/torodb/torodb) - Open source NoSQL database that runs on top of a RDBMS
  - Compatible with MongoDB protocol and APIs, but with support for native SQL, atomic operations and reliable and durable backends like PostgreSQL
* [MapDB](http://www.mapdb.org/)
  - [on GitHub](https://github.com/jankotek/MapDB)
  - Provides Java Maps, Sets, Lists, Queues and other collections backed by off-heap or on-disk storage
  - Hybrid between java collection framework and embedded database engine
* [Flyway](https://flywaydb.org/) by boxfuse [@flywaydb](https://twitter.com/flywaydb)
  - Evolve your Database Schema easily and reliably across all your instances
  * [on GitHub](https://github.com/flyway/flyway)
  * [Flyway 4.1.0 Released](https://flywaydb.org/blog/flyway-4.1.0)

### NoSQL Databases
* [List of NoSQL Databases](http://nosql-database.org/)
* [NoSQL Databases](http://nosql457.rssing.com/chan-63429449/all_p1.html)
* [NoSQL Databases](http://nosql-databases.blogspot.com/)

### Graph Databases
* [A Survey on Graph Databases for Java Developers](https://dzone.com/articles/survey-graph-databases-java)
* [neo4j](https://neo4j.com/)
* [HyperGraphDB](http://hypergraphdb.org/)
* [bitsy](https://bitbucket.org/lambdazen/bitsy/wiki/Home)

### In-Memory Databases
* [Popular In-Memory Databases](https://githubreviews.com/explore/databases/popular-in-memory)
* Google [JIMFS](https://github.com/google/jimfs) - in-memory file system for Java 7+

### Offline First
* [Offline First](http://offlinefirst.org/)
* [On GitHub](https://github.com/offlinefirst)
* [RxDB](https://github.com/pubkey/rxdb)
