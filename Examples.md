# Contoh kode (runnable)

Tiga contoh yang bisa di-`go run` — versi lengkap ada di
[`docs/examples/`](https://github.com/quiqxiq/roscatalog/tree/main/docs/examples).

## 01 — Quickstart: dial + list interface

```go
package main

import (
	"context"
	"fmt"
	"time"

	ros "example.com/roscatalog"
	"example.com/roscatalog/fields"
	"example.com/roscatalog/rosrun"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
	defer cancel()

	sess, err := rosrun.Open(ctx, rosrun.Config{
		Address:  "192.168.88.1:8728",
		Username: "admin",
		Password: "r00t",
		Timeout:  10 * time.Second,
	})
	if err != nil { panic(err) }
	defer sess.Close()

	res, ok := ros.Lookup("interface")
	if !ok { panic("interface tidak ada di catalog") }
	req, err := res.Build("list", ros.Plan{Delivery: ros.DeliveryOnce}, ros.Params{})
	if err != nil { panic(err) }

	rows, err := sess.Once(ctx, req)
	if err != nil { panic(err) }
	for _, r := range rows { fmt.Printf("%-16s %s\n", r["name"], r["type"]) }

	ifs, _ := ros.DecodeAll[fields.InterfaceRow](rows)
	for _, r := range ifs { fmt.Printf("- %s running=%s mtu=%s\n", r.ID, r.Running, r.MTU) }
}
```

## 02 — Live status (connected / warning / error)

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()
sess, err := rosrun.Open(ctx, rosrun.Config{Address: "192.168.88.1:8728",
	Username: "admin", Password: "r00t", Timeout: 10 * time.Second})
if err != nil { panic(err) }
defer sess.Close()

ch := sess.WatchStatus(ctx)
for i := 0; i < 5; i++ {
	select {
	case st := <-ch:
		fmt.Printf("state=%s connected=%v warnings=%v ping=%+v\n",
			st.State, st.Connected, st.Warnings, st.Ping)
	case <-time.After(5 * time.Second):
		fmt.Println("timeout"); return
	}
}
```

## 03 — Custom resource + CRUD

```go
res := ros.Table("queue-custom", ros.GroupQueue, "Queue custom", "/queue/custom").
	Filter("name").
	List("name", "target", "rate", "comment").
	Count().
	Add(ros.P("name"), ros.P("target", "rate", "comment")).
	Set("target", "rate", "comment").
	Remove("hapus item")
if err := res.Validate(); err != nil { panic(err) }

cat := ros.NewCatalog(ros.Builtin().All()...)
if err := cat.Add(res); err != nil { panic(err) }
got, err := cat.Find("queue-custom")
if err != nil { panic(err) }

req, err := got.Build("list", ros.Once(), ros.Params{})
if err != nil { panic(err) }
rows, err := sess.Once(ctx, req)
fmt.Println("baris:", len(rows), "err:", err)
```

Pergi ke: [Home](Home)
