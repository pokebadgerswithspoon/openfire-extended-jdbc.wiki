Extension to [http://www.igniterealtime.org/builds/openfire/docs/latest/documentation/javadoc/org/jivesoftware/openfire/auth/JDBCAuthProvider.html JDBCAuthProvider] to handle password checks on DB side.
Can come in handy if password is handled by mysql's [http://dev.mysql.com/doc/refman/5.0/en/encryption-functions.html#function_password PASSWORD(...)] function. Or if you have [https://www.google.ru/search?q=dovecot+postfix dovecot installed] and would like to authenticate [http://www.igniterealtime.org/projects/openfire Openfire] users against it.

== Basic use ==

* upload extended-jdbc-xxx.jar to openfire/lib
* upload database driver of choice to openfire/lib (mysql is already there)
* configure openfire to use ExtendedJdbcAuthProvider:
{|
!property name
!value
|-
|jdbcProvider.driver
|com.mysql.jdbc.Driver
|-
|jdbcProvider.connectionString
|jdbc:mysql://localhost:3306/postfixdb?user=dbuser&password=dbpassword
|-
|extendedJdbcAuthProvider.passwordCheckSql
|SELECT count(*) FROM postfix.mailbox u WHERE u.username=CONCAT(?,"@example.com") AND u.password=ENCRYPT(?, SUBSTRING_INDEX(u.password, "$", 3))
|}

== Dovecot ==
If you'd like connect dovecot users to openfire

{|
!property name
!value
|-
|jdbcAuthProvider.passwordSQL
|SELECT u.password FROM postfix.mailbox u WHERE u.username=CONCAT(?,"@example.com")
|-
|jdbcUserProvider.allUsersSQL
|SELECT SUBSTRING_INDEX(u.username, "@", 1) `username` FROM postfix.mailbox u WHERE u.active=1
|-
|jdbcUserProvider.loadUserSQL
|SELECT u.name, u.username `email` FROM postfix.mailbox u WHERE u.username=CONCAT(?, "@example.com")
|-
|jdbcUserProvider.searchSQL
|SELECT SUBSTRING_INDEX(u.username, "@", 1) `username` FROM postfix.mailbox u WHERE u.active=1 AND 
|-
|jdbcUserProvider.userCountSQL
|SELECT count(*) FROM postfix.mailbox u WHERE active=1
|-
|jdbcUserProvider.nameField
|u.name
|-
|jdbcUserProvider.emailField
|u.username
|-
|jdbcUserProvider.usernameField
|SUBSTRING_INDEX(u.username, "@", 1)
|}
