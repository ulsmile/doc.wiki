### file
- template_json

- generated_json10

json file

have 10 documents

- mongo.rb

insert document

- mongo_delete.rb

delete document

- mongo_update.rb

update document


#### make json file
use template_json on this site
[json-generator](http://www.json-generator.com/)


#### insert document

```
ruby mongo.rb generated_json10
```


#### delete document
example

```
ruby mongo_delete.rb
```

or

```
ruby mongo_delete.rb name=KeiyaTomizawa
```

or

```
ruby mongo_delete.rb input.json
```


#### update or add document
example

```
ruby mongo_update.rb
```


#### other mongo command
coming soon


