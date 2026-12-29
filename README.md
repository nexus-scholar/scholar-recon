# Scholar Recon

Scholar Recon turns a snapshot of Scholar Discovery records into a deterministic summary of terms and their supporting evidence. The caller supplies the records and handles search, storage and presentation.

## Usage

This module uses Go 1.27.5 and Scholar Discovery v0.1.1. With the module in your Go workspace, pass your search results to a function like this one.

```go
package example

import (
    "github.com/nexus-scholar/scholar-discovery/discovery"
    "github.com/nexus-scholar/scholar-recon/recon"
)

func Summarize(records []discovery.Record) (recon.Payload, error) {
    scope := recon.Scope{Topic: "crop disease detection", LineageID: "search-1"}
    pool := recon.NewPool(scope, records)
    return recon.Distill(pool, recon.DistillOptions{})
}
```

Use the original search topic and lineage identifier so the summary can be traced back to the query. For evidence about a single phrase, call `recon.TermEvidence(pool, "crop disease detection")`.

## Verification

Run `go test ./...` and `go vet ./...` from the module root. The tests include a golden distillation fixture.
