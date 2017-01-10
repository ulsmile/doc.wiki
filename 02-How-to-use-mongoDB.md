### file
- ~~template_json~~

- ~~generated_json10~~

- demo_data.json

json file have 10×10 documents

- ~~mongo.rb~~

- mongo_new.rb

- mongo_master.rb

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
~~ruby mongo.rb generated_json10~~
```

```
ruby mongo_new.rb demo_data.json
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


