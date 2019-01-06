This page is all about the existing `Sekrat::Crypter` implementations that we know about.

## Passthrough ##

`sekrat.Passthrough` is a no-op Crypter that is provided in the base sekrat package. It doesn't actually do any encryption at all, so you're really better off only using it in testing.

### Usage ###

```go
package main

import "github.com/sekrat/sekrat"

func main() {
  crypter := sekrat.NewPassthroughCrypter()
  
  confidant := sekrat.New(somewarehouseinstance, crypter)

  // Do more stuff ...
}
```

## aescrypter ##

[`aescrypter`](https://github.com/sekrat/aescrypter) is a `sekrat.Crypter` implementation that uses the AES-256-GCM algorithm to encrypt/decrypt the secrets that you manage.

### Usage ###

```go
package main

import (
  "github.com/sekrat/aescrypter"
  "github.com/sekrat/sekrat"
)

func main() {
  crypter := aescrypter.New()

  confidant := sekrat.New(somewarehouseinstance, crypter)

  // Do more stuff ...
}
```