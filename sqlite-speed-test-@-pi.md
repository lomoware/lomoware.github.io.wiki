Build speed test suite by Reference from https://zouhualong.oschina.io/pages/blog/测试工具/SQLite-speedtest
Result:
```
-- Speedtest1 for SQLite 3.26.0 2018-10-27 21:06:44 d60eff493b875366981c5a25000bb6
 100 - 50000 INSERTs into table with no index......................    0.843s
 110 - 50000 ordered INSERTS with one index/PK.....................    1.224s
 120 - 50000 unordered INSERTS with one index/PK...................    1.439s
 130 - 25 SELECTS, numeric BETWEEN, unindexed......................    1.136s
 140 - 10 SELECTS, LIKE, unindexed.................................    2.161s
 142 - 10 SELECTS w/ORDER BY, unindexed............................    3.903s
 145 - 10 SELECTS w/ORDER BY and LIMIT, unindexed..................    1.763s
 150 - CREATE INDEX five times.....................................    2.093s
 160 - 10000 SELECTS, numeric BETWEEN, indexed.....................    1.348s
 161 - 10000 SELECTS, numeric BETWEEN, PK..........................    1.330s
 170 - 10000 SELECTS, text BETWEEN, indexed........................    2.603s
 180 - 50000 INSERTS with three indexes............................    2.319s
 190 - DELETE and REFILL one table.................................    2.319s
 200 - VACUUM......................................................    7.440s
 210 - ALTER TABLE ADD COLUMN, and query...........................    0.057s
 230 - 10000 UPDATES, numeric BETWEEN, indexed.....................    1.317s
 240 - 50000 UPDATES of individual rows............................    1.955s
 250 - One big UPDATE of the whole 50000-row table.................    0.386s
 260 - Query added column after filling............................    0.058s
 270 - 10000 DELETEs, numeric BETWEEN, indexed.....................    3.457s
 280 - 50000 DELETEs of individual rows............................    2.447s
 290 - Refill two 50000-row tables using REPLACE...................    4.982s
 300 - Refill a 50000-row table using (b&1)==(a&1).................    2.106s
 310 - 10000 four-ways joins.......................................    4.675s
 320 - subquery in result set......................................    6.884s
 400 - 70000 REPLACE ops on an IPK.................................    1.657s
 410 - 70000 SELECTS on an IPK.....................................    0.984s
 500 - 70000 REPLACE on TEXT PK....................................    1.829s
 510 - 70000 SELECTS on a TEXT PK..................................    1.908s
 520 - 70000 SELECT DISTINCT.......................................    0.884s
 980 - PRAGMA integrity_check......................................    3.838s
 990 - ANALYZE.....................................................    0.535s
       TOTAL.......................................................   71.880s
```