## Add a filed to an entity
Into <entityname>Table.php file into /src/db/ folder, edit 

```php
public function  getFieldDefinition()
{
  // add here field definition
}
```

Example



```php
   public function  getFieldDefinition()
    { 
        return array(
            'reposlug' =>'string',
            'name' =>'string',
            'description'=>'string',
            'major'=>'integer',
            'minor'=>'integer',
            'build' =>'integer',
            'version' =>'string',            `
            'relativepath' =>'string'
        );
    }
```

where each field is based on convention:

> fieldname => type

For type enumeration see eloquent type mapping