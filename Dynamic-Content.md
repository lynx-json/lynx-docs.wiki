Dynamic content changes based on the state of the application and therefore, must be provided by the server. Dynamic content is bound to the templates at runtime.

Dynamic content values
- [Text Value](#dynamic-text-value)
- [Object Value](#dynamic-object-value)
- [Array Value](#dynamic-array-value)
- [Dynamic with Partial](#dynamic-with-partial)

## <a name="dynamic-text-value"></a>Dynamic Text
### Simple data binding
The key in the template is the same as the key in the data that is being bound.

Template:
```yaml
name<:
```

Data:
```yaml
name: Chevy Chase
```

Result:
```yaml
name: "Chevy Chase"
```

### Key in template different than key in data
The key in the template is `name` and the key in the data is `username`.

Template:
```yaml
name<username:
```

Data:
```yaml
username: Chevy Chase
```

Result:
```yaml
name: "Chevy Chase"
```

### Mixing static and dynamic
Template:
```yaml
name: "{{firstName}} {{lastName}} is a great actor"
```

Data:
```yaml
firstName: Chevy
lastName: Chase
```

Result:
```yaml
name: "Chevy Chase is a great actor"
```

### Binding literals
The `<` binding token encloses the bound value in quotes. The `=` binding token binds the value as a literal (not quoted).

Template:
```yaml
height=:
quoted<height:
```

Data:
```yaml
height: 42
```

Result:
```yaml
height: 42
quoted: "42"
```

### Default values
Default values can be provided in the template. If the data being bound doesn't contain a value to bind, then the default value is used. If no default is specified, it is assumed to be the literal null.

Template:
```yaml
firstName<: Chevy
middleName<:
lastName<: Silverado
```

Data:
```yaml
lastName: Chase
```

Result:
```yaml
firstName: Chevy
middleName: null
lastName: Chase
```

## <a name="dynamic-object-value"></a>Dynamic Object

### Changing binding context
When binding to an object in data, you can change the binding context to the object being bound.

Template:
```yaml
"user#":
  firstName<: Chevy
  middleName<:
  lastName<: Silverado
```

Data:
```yaml
user:
  lastName: Chase
```

Result:
```yaml
user:
  firstName: Chevy
  middleName: null
  lastName: Chase
```

### Output different values based on presence or absence of data
The `#` binding token indicates a section that is to bound when a value exists. The `^` binding token is the inverse of `#`. Therefore it is used to indicate a section that is to be bound when a value does not exist.

Template:
```yaml
"user#":
  firstName<: Chevy
  middleName<:
  lastName<: Silverado
user^:
  message: User does not exist
```

Data:
```yaml
null
```

Result:
```yaml
user:
  message: User does not exist
```

## <a name="dynamic-array-value"></a>Dynamic Array

### Simple array binding
The `@` binding token is used to iterate over the values in a list.

Template:
```yaml
users:
  - @users:
      name<:
      age<:
```

Data:
```yaml
users:
  - name: User 1
    age: 25
  - name: User 2
    age: 30
```

Result:
```yaml
users:
  - name: "User 1"
    age: "25"
  - name: "User 2"
    age: "30"
```
### Array binding with value for empty array
The `^` binding token can be used to indicate a value to be output if the list being bound to is empty.

Template:
```yaml
users:
  - ^users: No Users
  - @users:
      name<:
      age<:
```

Data:
```yaml
users: []
```

Result:
```yaml
users: 
  - No Users
```

## <a name="dynamic-with-partial"></a>Dynamic Content with Partial
In order to reference a partial for a value that is dynamic, you simply add the partial reference at the end of the key.

Template with dynamic object value that references a partial:
```yaml
user#>group:
user^>group:
foo#user>group:
for^user>group:
```

Data:
```yaml
user: null
```
Result:
```yaml
  user:
    spec: 
      hints: [group, container]
    value: null
  foo:
    spec: 
      hints: [group, container]
    value: null
```

Template with dynamic array value that references a partial:
```yaml
users@>list:
foo@users>list:
```

Data:
```yaml
users:
  - User One
  - User Two
```
