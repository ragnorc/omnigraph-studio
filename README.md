Media for ModernRelay/omnigraph-studio perf/relations-on-sight, drawn offscreen by crates/studio/examples/snapshot.rs at 2x on the development graph (script/dev-server), every request held 700 ms by script/latency-proxy.py. before = main f65198f with #(reads scenario) 175096e, snapshot 0705428e7cd859a4; after = with 7d6fc06 as well, snapshot 98a4050bc8e61f36.

- page-*: the Person table opened, a person's page opened 0.9 s later, drawn 0.9 s and 1.6 s after that.
- sideways-*: the Person table open 4 s, scrolled sideways to its relationship columns, drawn 0.3 s and 2 s after.
