# ES模板
## 1.ES模板语法
```
//查询名为imeipkg 的索引
$ curl -XGET http://localhost:9300//_template/imeipkg

//删除模板 imeipkg
$ curl -XDELETE http://localhost:9300/_template/imeipkg

```
## 1.新建一个模板
```
//新建一个imeipkg的模板
$ curl -XPUT http://localhost:9300/_template/imeipkg -H 'Content-Type: application/json' -d'{
	
        "order": 0, 
        "template": "imeipkg-*", 
        "settings": {
            "index": {
                "analysis": {
                    "analyzer": {
                        "pkgAnalyzer": {
                            "type": "standard", 
                            "stopwords": "|"
                        }
                    }
                }, 
                "number_of_shards": "4", 
                "number_of_replicas": "1"
            }
        }, 
        "mappings": {
            "typev1": {
                "properties": {
                    "itime": {
                        "type": "long"
                    }, 
                    "pkg": {
                        "analyzer": "pkgAnalyzer", 
                        "type": "string"
                    }
                }
            }
        }, 
        "aliases": { }
    
	}'
```
