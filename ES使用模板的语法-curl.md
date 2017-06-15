# ES模板
## 1. ES模板语法
### 查询和删除
```
//查询名为imeipkg 的索引
$ curl -XGET http://localhost:9300//_template/imeipkg

//删除模板 imeipkg
$ curl -XDELETE http://localhost:9300/_template/imeipkg
```
### 新建一个模板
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
### 模板的修改
```
curl -XPUT localhost:9200/_template/template_1 -d '  
{  
    "template" : "*",  
    "order" : 0,  
    "settings" : {  
        "number_of_shards" : 1  
    },  
    "mappings" : {  
        "type1" : {  
            "_source" : {"enabled" : false }  
        }  
    }  
}  
'  
==================================================================  
curl -XPUT localhost:9200/_template/template_2 -d '  
{  
    "template" : "te*",  
    "order" : 1,  
    "settings" : {  
        "number_of_shards" : 1  
    },  
    "mappings" : {  
        "type1" : {  
            "_source" : {"enabled" : true }  
        }  
    }  
}  
'  
```
使用该方法可以将template_2余template_1模板合并

[ES索引模板使用](http://blog.csdn.net/changong28/article/details/38423339)