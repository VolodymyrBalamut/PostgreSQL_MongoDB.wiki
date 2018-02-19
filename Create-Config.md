1) In src/main/java create folder DBConf
2) Create PostgreSql.java

***

`package DBConf;`

`public abstract class PostgreSql {`
    `private static String url = "jdbc:postgresql://127.0.0.1:5432/MusicHub";`
    `private static String owner = "*";`
    `private static String root = "*";`

    `public static String getUrl() {`
        `return url;`
    `}`

    `public static String getOwner() {`
        `return owner;`
    `}`

    `public static String getRoot() {`
        `return root;`
    `}`
`}`

