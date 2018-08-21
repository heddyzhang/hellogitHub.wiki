https://dev.classmethod.jp/etc/java-util-sql-date-difference/
https://blog.csdn.net/yang5726685/article/details/78268506
https://blog.csdn.net/ITshu/article/details/1772786
https://stackoverflow.com/questions/24736427/how-to-get-date-from-a-resultset

private static java.sql.Date getCurrentSqlDate() {
    java.util.Date today = new java.util.Date();
    return new java.sql.Date(today.getTime());
}

