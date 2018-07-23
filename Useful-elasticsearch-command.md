1. get the health of elasticsearch
       
       curl -XGET http://rubber.bridges.psc.edu:9200/_cluster/health?pretty 

2. delete index

       curl -XDELETE rubber.bridges.psc.edu:9200/cpu_levels