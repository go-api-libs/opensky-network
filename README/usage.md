To install the library, use the following command:

```shell
go get github.com/go-api-libs/opensky-network/pkg/openskynetwork
```

The API needs no key, but limits how much it answers without an account.

### Example: Planes over Switzerland

```go
package main

import (
	"context"
	"fmt"

	"github.com/go-api-libs/opensky-network/pkg/openskynetwork"
)

func main() {
	c, err := openskynetwork.NewClient()
	if err != nil {
		panic(err)
	}

	// without the bounds, the whole world
	now, err := c.ListAllStateVectors(context.Background(), &openskynetwork.ListAllStateVectorsParams{
		Lamin: "45.8389", Lamax: "47.8229",
		Lomin: "5.9962", Lomax: "10.5226",
	})
	if err != nil {
		panic(err)
	}

	for _, s := range now.States {
		fmt.Printf("%s from %s at %.4f, %.4f\n", s.Callsign, s.OriginCountry, s.Latitude, s.Longitude)
	}
}
```

`ListAllFlights` lists the flights in an interval, and `ListFlightsByAircraft` those of one aircraft, by the address of
its transponder. For tests, package `openskynetworktest` starts a server that answers as your test says, and a client
that calls it.
