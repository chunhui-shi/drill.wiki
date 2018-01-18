### Project Scope
The following document will use this JSON table as an example.

```json
{
  "c_name" : "customer1",
  "c_id" : 1,
  "orders" : [{"o_id": 1, "o_shop": "Meno Park 1st", "o_amount": 4.5},
              {"o_id": 2, "o_shop": "Mountain View 1st", "o_amount": 104.5},
              {"o_id": 3, "o_shop": "Sunnyvale 1st", "o_amount": 294.5}
             ],
  "c_address" : "bay area, CA"
}
{
  "c_name" : "customer2",
  "c_id" : 2,
  "orders" : [{"o_id": 10, "o_shop": "Mountain View 1st", "o_amount": 724.5},
              {"o_id": 11, "o_shop": "Sunnyvale 1st", "o_amount": 94.5},
              {"o_id": 12, "o_shop": "Meno Park 1st", "o_amount": 23.0}
             ],
  "c_address" : "LA, CA"
}
```

Drill already can project/extract items in a column of complex type(map, array). We focus on the advanced support missing in current Drill: We don't have an easy way to query(aggregate, filter, sort, etc) on a column of type list-of-map. As shown below.

* Query 1 
```sql
 SELECT c.c_name, lo.avg_orders FROM 
                       dfs.`/tmp/parq/cust1` c, 
                       LATERAL  (SELECT AVG(o.o_amount) AS avg_orders FROM  UNNEST(c.orders) AS o)  lo;
```

### UNNEST and LATERAL operators