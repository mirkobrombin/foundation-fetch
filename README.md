# Fetch

An HTTP client for Foundation. It keeps connections for the next request, also
those with TLS, and sends and receives bodies of any size without holding them
in memory.

- `Open` makes a client, whose `Handle` any number of tasks can use at the same
  time through clones.
- `Send` waits for the whole answer. It takes at most `Limit` bytes, which are
  64 MiB unless the request says otherwise.
- `Flow` gives the answer piece by piece.
- `Get`, `Post` and `New` make requests. The body is `Empty`, `Whole` or
  `Pieces` that come from another task, with their size when it is known.
- `Headers` keep their order, may have a name more than once and compare names
  without regard to capital letters.
- `RouteOf` tells where an address leads and `Fault` why a request cannot be
  sent, for those who speak HTTP in other ways.
- An answer such as 404 is an answer, not an error. `IsFine` tells whether the
  server did what was asked.

A server may close a connection just when the next request is on its way. Such a
request is sent again over a new connection when doing it twice is the same as
doing it once, as with `GET` and `PUT`. A `POST` is never sent twice.

Up to ten links are followed, and `Authorization` and `Cookie` are not given to
other servers. A body in pieces cannot be sent again, so then the link is the
answer. Set `Links` to 0 to see all of them yourself.

Set `Socket` to send everything through a socket on this machine, such as
`/var/run/docker.sock`.

Headers with line breaks are refused, and so are answers that say two different
things about their size.

It speaks HTTP/1.1. It does not speak HTTP/2, use proxies, unpack bodies or keep
cookies.

## Use

```text
dependency fetch ^0.1.0 registry foundation
dependency octets ^0.1.3 registry foundation
```

```foundation
import fetch
import octets

task ask($handle fetch.Handle) void {
    const kind = "application/json"
    const data = octets.FromText("{\"name\":\"Ada\"}")
    var request = fetch.Post("https://example.com/people", kind, data)
    request.Headers.Set("Authorization", "Bearer secret")
    const sending = handle.Send($request)
    const sent = $sending.wait()
    match sent {
        Ok(response): {
            if response.IsFine() {
                print("done")
            }
        }
        Err(reason): print(fetch.Reason(reason))
    }
}

fn main() i32 {
    const client = fetch.Open(fetch.Usual())
    const asking = spawn ask(client.Handle.Clone())
    $asking.wait()
    const closing = $client.Close()
    $closing.wait()
    0
}
```

The package `tls` needs OpenSSL 3.0 or later. The tests check each byte that goes
out, and play servers that lose connections or answer wrongly.

## License

MIT OR Apache-2.0.
