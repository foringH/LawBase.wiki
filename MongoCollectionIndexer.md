It takes a mongo repository and a solr one. 

1. It can build a index of the whole mongo collection into the solr core. Doesn't remove the old indices.
index()

2. Removes all the indices in the solr core.
clearIndex()

3. Rebuilds an index. It calls clearIndex() first, then index(). 

