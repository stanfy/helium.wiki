Helium can generate JSON schema for any of described type. To trigger schema generation you have to add ```jsonSchema{}``` section into the ```sourceGen``` section:
```
helium {
  specification file('example.api')
  sourceGen {
    jsonSchema { }
  }
}
```

You can find sample project [here](https://github.com/stanfy/helium/blob/master/samples/json-scheme)