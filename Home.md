This is the wiki for the Go implementation of the Sekrat embedded encrypted key/value store.

## Glossary ###

* ***Manager*** - An API that coordinates operations for a Warehouse and a Crypter to securely store and retrieve secrets
* ***Crypter*** - An object that knows how to `Encrypt` and `Decrypt` data
* ***Warehouse*** - An object that knows how to `Store` data, `Retrieve` data, and provide a list of secret `IDs`
* ***Secret*** - A named chunk of textual data that you want to keep under your hat

## Basics ##

To use Sekrat, you'll basically want to instantiate a Manager (via `sekrat.New()`) with a Warehouse and a Crypter.

The base package includes a reference implementation for the `sekrat.Warehouse` interface, `sekrat.MemoryWarehouse`. Additionally, a reference Crypter implementation, `sekrat.PassthroughCrypter` is provided in the base package.

That said, it's a really, really bad idea to use these in a real application, so it's a very good idea to check out both the [[Warehouse Implementations]] page as well as the [[Crypter Implementations]] page. These pages both list the implementations that exist for their respective topic as well as usage instructions for them.

After your Manager is set up, you can call `yourmanager.IDs` to get the list of IDs for all secrets that are stored in the Warehouse that it manages. You can also call `yourmanager.Put("id", "encryption key", []byte("the secret data to store"))` to record a new secret (in this case the "id" secret). Finally, you can call `yourmanager.Get("another id", "another encryption key")` to retrieve a secret.