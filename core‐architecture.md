fluxdb-core/
├── CMakeLists.txt
├── src/
│   ├── core/
│   │   ├── engine.cpp
│   │   └── engine.h
│
│   ├── sql/
│   │   ├── lexer.cpp
│   │   ├── parser.cpp
│   │   ├── ast.h
│
│   ├── planner/
│   │   ├── logical_plan.h
│   │   ├── planner.cpp
│
│   ├── execution/
│   │   ├── operator.h
│   │   ├── scan.cpp
│   │   ├── filter.cpp
│   │   ├── projection.cpp
│   │   └── executor.cpp
│
│   ├── storage/
│   │   ├── table.h
│   │   ├── column.h
│   │   ├── segment.h
│
│   ├── memory/
│   │   ├── arena.h
│   │   ├── buffer_pool.h
│
│   ├── util/
│   │   ├── types.h
│   │   ├── status.h
│
│   └── main.cpp
└── README.md