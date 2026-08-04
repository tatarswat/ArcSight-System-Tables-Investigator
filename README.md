# ArcSight SystemTables Investigator

A high-performance command-line tool for investigating ArcSight `export_system_tables` SQL dumps.

Designed for very large SQL files (10GB+), this tool performs streaming analysis without loading the entire file into memory.

---

## Features

- Build table index
- Analyze MySQL import errors
- Extract individual tables
- Extract SQL around any line number
- Generate investigation reports
- Detect possible corrupted objects
- Streaming processing (works with huge SQL files)

---

## Why?

ArcSight `export_system_tables` exports can easily exceed several gigabytes.

Traditional editors such as Notepad++ or VS Code become unusable.

This tool allows security engineers and ArcSight administrators to investigate exported system tables efficiently.

---

## Planned Commands

```
asti index export_system_tables.sql
```

Build an index of all SQL objects.

```
asti analyze import.log
```

Analyze MySQL import errors.

```
asti extract arc_resource
```

Extract a single table.

```
asti context 35493
```

Show SQL around a specific line.

```
asti report
```

Generate investigation report.

---

## Roadmap

### Version 1

- [ ] Build SQL index
- [ ] Import log analyzer
- [ ] Table extractor
- [ ] Context extractor

### Version 2

- [ ] HTML report
- [ ] Statistics
- [ ] Search engine

### Version 3

- [ ] Corruption detection
- [ ] Resource dependency graph
- [ ] UUID validation
- [ ] Active List analyzer

---

## Performance

Designed to process SQL files larger than **100 GB** using streaming readers.

No full file loading into RAM.

---

## License

MIT
