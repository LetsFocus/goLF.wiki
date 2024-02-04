This is used to make a connection to database

Let us see important fields
1.	host: This would typically represent the host or IP address of the database server. (Ex:localhost)
2.	password: This is the password used to authenticate the user when connecting to the database.
3.	user: This is the username used to authenticate when connecting to the database.
4.	port: The port number on which the database server is listening for connections.(Ex: 5433) 
5.	dialect: The database dialect or type (e.g., "mysql", "postgres", "sqlite").
6.	dbName: The name of the database to connect to.
7.	sslMode: SSL mode for connecting to the database (if applicable).
This is defaultly disabled and user has to enable it if needed.
8.	maxOpenConns: The maximum number of open connections to the database.
9.	maxIdleConns: The maximum number of idle connections in the connection pool.
10.	connMaxLifeTime: The maximum amount of time a connection can be reused in the connection pool.
11.	idleConnectionTimeout: The duration after which an idle connection in the pool should be closed.
12.	monitoringEnable: A flag indicating whether monitoring of database connections is enabled.
If this is enabled, database will be checked every second, whether it is in the active state or not, this check is highly needed to frequently check database. It will try to reconnect if database connection is failed . 
By default, monitoring will be in disabled state, user has to explicitly enable it if needed 


retry: The number of retry attempts in case of a connection failure. 
In case of database connection failure, it will retry as many times given as retry value 


retryDuration: The duration to wait between retry attempts.


host, password, user, port, dialect and dbname are the mandatory fields to be given inorder to connect with database 
