The server provides methods to implements the WebDAV specifications, but it is possible to add your own methods and to override these methods with yours. You can do so thanks to the method `method` of the `WebDAVServer` instance. You can also manage the behavior of the server when a requested method is not implemented thanks to the method `onUnknownMethod` of the `WebDAVServer` instance.

## List of available methods

Method | Description
-|-
`NotImplemented` | Default behavior when the requested method is not implemented. It returns a `501 Not implemented` to the client.
`Proppatch` | Set/Remove properties to/from a resource.
`Propfind` | Get information about a resource (name, properties, locks, etc...). The content is not parsed yet (making this behavior not completely compliant with the [RFC4918](http://www.webdav.org/specs/rfc4918.html)).
`Options` | Get the list of supported methods.
`Delete` | Delete a resource.
`Unlock` | Unlock a resource. It needs the `Lock-Token` header.
`Mkcol` | Create a directory type resource.
`Copy` | Copy a resource. It needs the `Destination` header.
`Lock` | Lock a resource, preventing it from being written. This method can refresh a lock if the `If` header is provided.
`Move` | Move a resource. It needs the `Destination` header.
`Head` | Make a `Get` but do not send the content. Allow to test if a resource exists and if it can be read.
`Post` | Set the  content of a resource or create this one. It is an alias of the `Put` method. Removing the `Put` method will keep the `Put` behavior through the `Post` method
`Put` | Set the content of a resource or create this one.
`Get` | Get the content of a resource.

## More information and examples

In order to get more information and to get some examples of requests, you can look at the [RFC4918 page](http://www.webdav.org/specs/rfc4918.html).
