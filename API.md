There are two API for using Coolua:
- Basic API with a table for arguments.
- Builder API using syntactic sugars provided in Lua.

## Basic API
```lua
local cool = import 'cool';
local newClass = cool.newClass;
local newInterface = cool.newInterface;
```

## Builder API
```lua
local cool = import 'cool';

-- Builder API ------------------------ --
local builder = cool.builder;
local import = builder.import;
local class = builder.class;
local interface = builder.interface;
local extends = builder.extends;
local implements = builder.implements;
local static = builder.static;
local field = builder.field;
local constructor = builder.constructor;
local method = builder.method;
local properties = builder.properties;
local parameters = builder.parameters;
local returnTypes = builder.returnTypes;
local get = builder.get;
local set = builder.set;
local createMethodTemplate = builder.createMethodTemplate;
local equals = builder.equals;
local toString = builder.toString;
local private = builder.private;
local protected = builder.protected;
local public = builder.public;
local final = builder.final;
local abstract = builder.abstract;
local vararg = builder.vararg;
-- ------------------------------------ --
```
> NOTE: For the builder API, paste this in your class file. Once complete, unused imported locals from the builder should be pruned. They can be redefined later if changes are made that requires them.