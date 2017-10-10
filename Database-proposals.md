# Database proposals

## MySQL
Mysql has been the defacto standard for relational databases for some time now. Simplified query language as it does not fully implement the SQL specification in order to achieve some performance gains. Full-text searching in MySQL was found to be rather limiting in choice and slower than we would like
## PostgreSQL
PostgreSQL being another popular database, but significantly more complex both in operation and setup. Faster than MySQL in some use cases, as well as having more options for customisability especially with regard to Full-Text searching. Two indexes come standard to allow for text searching, GiN and GiST, GiN being the fastest and most accurate. GiN providing relevance scores on an inverted term frequency / document frequency basis. The cons of PostgreSQL is that even with a relatively modest dataset of 40 million comments searches took unacceptably long, as well as being very disk space hungry
## Elasticsearch
Elasticsearch could be described as a NoSQL database by some, others might call it a search engine. It's documents and all attributes are in JSON which makes life easier as our source of comments/submissions are already in JSON. Initial concerns were that it would be slow due to it essentially being text-based with defined schema as well as having a requirement of the JVM which is hit and miss sometimes. Preliminary tests have shown elasticsearch to be _significantly_ faster than PostgreSQL when it comes to full-text searching, as well as only requiring only 50% of the space PostgreSQL did for the same dataset (and elasticsearch had more metadata fields that I filtered out in the PostgreSQL trial). Elasticsearch also by default requires no database connectors or clients as it is a purely REST-based search engine, allowing it to be used from pretty much any client with internet connectivity

## Conclusion:
### Elasticsearch will be used
Based on the incredible speed and reduced disk space usage, as well as the default rest interface all fitting in very well with our use case