1. get the health of elasticsearch
       
       curl -XGET http://rubber.bridges.psc.edu:9200/_cluster/health?pretty 

2. delete index

       curl -XDELETE rubber.bridges.psc.edu:9200/cpu_levels

3. location mapping


       delete my_index
       PUT my_index
       {
        "mappings": {
        "_doc": {
        "properties": {
           "location": {
           "type": "geo_point"
              }
             }
            }
           }
          }

