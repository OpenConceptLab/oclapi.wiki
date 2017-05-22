Creating SSH Tunnel

```
ssh -L 8080:localhost:8983 root@showcase.openconceptlab.org
```

Open explorer and access remote Solr UI from your machine.

```
http://localhost:8080/solr/#/collection1/query
```