## Submitting a form

### Property type syntax gotchas

**these are Hubspot's silliness, so don't blame me**

#### Checkbox

```php
["property_name" => "true"];  // checked
["property_name" => "false"]; // un-checked
```

#### Multiple checkboxes

```php
["property_name" => "internal_value1;internalvalue2"];
```