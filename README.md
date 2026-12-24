![go-namesgenerator logo](./assets/logo.png)

# go-namesgenerator

[![Go Reference](https://pkg.go.dev/badge/tangled.org/given.tngl.sh/go-namesgenerator.svg)](https://pkg.go.dev/tangled.org/given.tngl.sh/go-namesgenerator)

Developed on [Tangled](https://tangled.org/given.tngl.sh/go-namesgenerator). The [GitHub repository](https://github.com/givensuman/go-namesgenerator) is a mirror.

## Installation

```bash
go get tangled.org/given.tngl.sh/go-namesgenerator
```

```go
import "tangled.org/given.tngl.sh/go-namesgenerator"
```

The package name is `namesgenerator`.

## Usage

```go
package main

import (
	"fmt"

	"tangled.org/given.tngl.sh/go-namesgenerator"
)

func main() {
	fmt.Println(namesgenerator.GetRandomName(0)) // for example, focused_squirrel
	fmt.Println(namesgenerator.GetRandomName(1)) // for example, focused_squirrel3
}
```

### `GetRandomName(retry int) string`

Returns a random `adjective_animal` name. If `retry` is greater than zero, a digit from 0 to 9 is added to the end. Names are not guaranteed to be unique, and they come from `math/rand`, so don't use them where they must be unpredictable.

## Requirements

Requires Go 1.24 or later.

## Acknowledgement

*What's in a name? That which we call a rose by any other name would smell as sweet.*

This was a fork of the deprecated [`namesgenerator` package from Moby](https://pkg.go.dev/github.com/docker/docker@v28.5.2+incompatible/pkg/namesgenerator). The code derived from Moby is licensed under the [Apache License 2.0](./LICENSE-APACHE); see [NOTICE.moby](./NOTICE.moby).

## License

[MIT](./LICENSE) for original work. Code derived from Moby is [Apache-2.0](./LICENSE-APACHE).
