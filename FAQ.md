## How to access the Request object?

There are two ways:
 * Using App.getRequest(). This implies that your route handler has a reference to the App object. See [this example](https://github.com/pcdv/flak/blob/56d324f46683367d5647829819390afa19dc8ab8/flak-examples/src/main/java/flak/howto/AccessQueryParameters.java#L12-L26).
 * _[New in 0.30]_ By adding a Request parameter in your route handler. See [this example](https://github.com/pcdv/flak/blob/56d324f46683367d5647829819390afa19dc8ab8/flak-tests/src/test/java/net/jflask/test/QueryTest.java#L48-L60).

