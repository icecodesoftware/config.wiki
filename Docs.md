What is IceCode Config
Having worked with many java configuration libraries. I have not found one that did what I wanted this library is created to with what I want in a config library.

Core configuration is a Map of String to String with value having strong validation

Getting Started:
```ceylon
value key = Key("key",stringConverter);
value config = createFromFile("test.properties",{key})
value val = config.getValueAs<String>("key");
value val2 = config.getValue(key);
```