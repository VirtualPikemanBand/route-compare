# route-compare

Takes two snapshots of the Windows routing table and prints only what changed: added, removed and metric-changed routes.

## Why

After a VPN client or a Docker install, the default route quietly moves and traffic goes somewhere unexpected. `route print` is too noisy to diff by eye; normalising it to one line per prefix makes the change obvious.

## Usage

```
route-compare save before.json
route-compare save after.json
route-compare diff before.json after.json
```

## Output

```
+ 0.0.0.0/0        via 10.8.0.1   metric 5    if 21
- 0.0.0.0/0        via 192.168.1.1 metric 25   if 12
~ 10.0.0.0/8       metric 25 -> 5
```

## Notes

- Snapshots are JSON: destination, mask, gateway, interface, metric.
- Reads `GetIpForwardTable2`; no elevation required for reading.
- IPv6 routes are included with a `/128`-style prefix.

## License

MIT
