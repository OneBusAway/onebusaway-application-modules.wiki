In a new shell, execute:

```    
    java -cp hsqldb-2.3.2.jar org.hsqldb.server.Server \
        --database.0 file:admin --dbname.0 admin \
        --database.1 file:agency --dbname.1 agency \
        --database.2 file:bundle --dbname.2 bundle \
        --database.3 file:gtfs --dbname.3 gtfs \
        --database.4 file:assigned --dbname.4 assigned \
        --database.5 file:web --dbname.5 web
```
hsqldb-2.3.2 can be found at https://mvnrepository.com/artifact/org.hsqldb/hsqldb/2.3.2