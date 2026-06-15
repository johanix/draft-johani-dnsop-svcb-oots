# draft-johani-dnsop-svcb-oots

An SVCB Service Parameter for Opportunistic Operator-led Transport
Signaling (`oots`).

This Internet-Draft defines a new SVCB/HTTPS Service Parameter Key,
`oots`, allowing a nameserver operator to advertise, per DNS transport
protocol (Do53, DoT, DoH, DoQ), the operator's confidence in serving
the nameserver's query load over that transport. It provides the
specification required by Section 14.3.1 of RFC 9460 for registration
of the `oots` SvcParamKey in the IANA "Service Parameter Keys
(SvcParamKeys)" registry.

## Building

Requires [kramdown-rfc](https://github.com/cabo/kramdown-rfc) and
[xml2rfc](https://github.com/ietf-tools/xml2rfc).

```sh
make        # build .txt and .html from the .md source
make txt    # text rendering only
make html   # HTML rendering only
make xml    # just the xml2rfc v3 XML
make clean  # remove generated files
```

The Markdown source (`draft-johani-dnsop-svcb-oots-00.md`) is the
canonical document; the `.xml`, `.txt`, and `.html` files are
generated from it.
