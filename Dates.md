You can pass dates as `string` or create custom `type`.

```groovy
	type "timestamp" spec {
	  description "Date and time"
	  from("json") {
	    asDate("yyyy-MM-dd'T'HH:mm:ss.SSSZ")
	  }
	  to("json") {
	    asDate("yyyy-MM-dd'T'HH:mm:ss.SSSZ")
	  }
	}
```

Helium uses [JodaTime](http://www.joda.org/joda-time/) to parse and print dates - e.g. [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601) date-time format is `yyyy-MM-dd'T'HH:mm:ss.SSSZZ`. 

For more information pls look at [Joda-Time formatting guide](http://www.joda.org/joda-time/key_format.html) and [ConfigurableType class](https://github.com/stanfy/helium/blob/master/helium/src/main/groovy/com/stanfy/helium/dsl/ConfigurableType.groovy)