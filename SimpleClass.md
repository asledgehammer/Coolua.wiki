## Builder API
```lua
-- Create the class.
local SimpleClassBuilder = class 'SimpleClassBuilder' {
    constructor {
        function()
            print('Hello from Builder!');
        end
    }
};

-- Create an instance of the class.
local object = SimpleClassBuilder.new();
print(object);
```

## Basic API
```lua
-- Create the class.
local SimpleClassBasic = cool.newClass({
    name = 'SimpleClassBasic'
});

SimpleClassBasic:addConstructor({
    body = function()
        print('Hello from Basic!');
    end
});

-- Create an instance of the class.
local objectBasic = SimpleClassBasic.new();
print(objectBasic);
```
