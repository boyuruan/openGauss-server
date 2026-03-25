# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

openGauss is an open source relational database management system (RDBMS) forked from PostgreSQL, developed by Huawei. It features multi-core high performance, NUMA-aware kernel data structures, MOT (Memory Optimized Tables) engine, parallel recovery, and ARM platform optimizations. The primary language is C/C++.

## Build System

openGauss requires two components: this repo (openGauss-server) and **binarylibs** (pre-compiled third-party dependencies). binarylibs should be a sibling directory or symlinked into the repo root.

### Build with build.sh (recommended)

```bash
# Release build (binarylibs must exist at ../binarylibs or ./binarylibs)
sh build.sh -m release -3rd /path/to/binarylibs

# Debug build
sh build.sh -m debug -3rd /path/to/binarylibs

# Debug build with CMake (faster)
sh build.sh -m debug -3rd /path/to/binarylibs --cmake

# Memcheck (ASAN) build
sh build.sh -m memcheck -3rd /path/to/binarylibs

# Build installation package
sh build.sh -m release -3rd /path/to/binarylibs -pkg
```

### Build with Make (manual)

```bash
export CODE_BASE=/path/to/openGauss-server
export BINARYLIBS=/path/to/binarylibs
export GAUSSHOME=$CODE_BASE/dest/
export GCC_PATH=$BINARYLIBS/buildtools/<gcc_version>
export CC=$GCC_PATH/gcc/bin/gcc
export CXX=$GCC_PATH/gcc/bin/g++
export LD_LIBRARY_PATH=$GAUSSHOME/lib:$GCC_PATH/gcc/lib64:$LD_LIBRARY_PATH
export PATH=$GAUSSHOME/bin:$GCC_PATH/gcc/bin:$PATH

# Configure (debug example, use --gcc-version matching your binarylibs)
./configure --gcc-version=10.3.0 CC=g++ CFLAGS='-O0' --prefix=$GAUSSHOME --3rd=$BINARYLIBS --enable-debug --enable-cassert --enable-thread-safety --with-readline --without-zlib

make -sj
make install -sj
```

### Build with CMake (manual)

```bash
# Set environment variables (THIRD_BIN_PATH, PREFIX_HOME, GCC, etc.)
mkdir cmake_build && cd cmake_build
cmake .. -DENABLE_MULTIPLE_NODES=OFF -DENABLE_THREAD_SAFETY=ON -DENABLE_READLINE=ON -DENABLE_MOT=ON
make -sj && make install -sj
```

Build output goes to `$GAUSSHOME` (typically `dest/`). Binary at `$GAUSSHOME/bin`. Compilation log: `make_compile.log`.

### Supported Platforms

Linux only: CentOS 7.6 (x86), openEuler 20.03/22.03/24.03 LTS (AArch64 and x86_64). Not buildable on macOS.

## Running Tests

Regression tests are in `src/test/regress/`. After building:

```bash
# From the build directory (must have a running install)
make check        # Basic regression tests
make installcheck # Tests against a running server
```

The test framework uses `pg_regress` with SQL input files (`src/test/regress/input/`, `src/test/regress/sql/`) and expected output files (`src/test/regress/expected/`).

Other test suites: `src/test/isolation/` (isolation tests), `src/test/ha/` (HA tests), `src/test/ut/` (unit tests).

## Code Architecture

### Top-level layout

- `src/gausskernel/` — Core database kernel (openGauss-specific code)
- `src/common/` — Shared code (parser, catalog, libpq, PL languages, port abstractions)
- `src/include/` — All header files
- `src/bin/` — Client tools and utilities
- `src/lib/` — Shared libraries
- `src/test/` — Test suites
- `contrib/` — Extension modules (100+ extensions including FDWs, security plugins, etc.)
- `build/` — Build scripts called by `build.sh`

### Kernel subsystems (`src/gausskernel/`)

- `optimizer/` — Query optimizer: path generation, plan creation, statistics, rewrite rules, GEQO
- `storage/` — Storage subsystems: buffer management, access methods, WAL/xlog, replication, MOT engine, cstore (columnar), SMGR, lock manager
- `runtime/` — Query execution: executor, vectorized executor, codegen (JIT), operator fusion
- `process/` — Process/thread management: postmaster, thread pool, global plan cache, tcop (traffic cop)
- `security/` — Security: audit, encryption (TDE), key management, access policies
- `cbb/` — Common building blocks: communication, gRPC, instrumentation, workload management, extensions
- `bootstrap/` — Database bootstrap/initdb
- `ddes/` — Distributed data exchange services (DMS, DSS)

### Common subsystems (`src/common/`)

- `backend/parser/` — SQL parser (flex/bison grammar)
- `backend/catalog/` — System catalog management
- `backend/nodes/` — Parse tree and plan tree node definitions
- `backend/utils/` — Utility functions (adt, cache, error, memory, sort, time, etc.)
- `backend/libpq/` — Server-side libpq protocol
- `interfaces/` — Client interfaces: libpq (C client library), ECPG (embedded SQL)
- `pl/` — Procedural languages: PL/pgSQL, PL/Python, PL/Java, PL/Perl
- `pgxc_single/` — Single-node coordinator/datanode code (Postgres-XC heritage)

### Key architectural differences from PostgreSQL

- **Thread-based model** instead of process-per-connection: see `src/gausskernel/process/threadpool/`
- **NUMA-aware** memory allocation and data structure partitioning
- **Columnar storage** (CStore): `src/gausskernel/storage/cstore/`
- **MOT engine**: in-memory OLTP engine at `src/gausskernel/storage/mot/`
- **Global plan cache**: `src/gausskernel/process/globalplancache/`
- **Vectorized execution**: `src/gausskernel/runtime/vecexecutor/`
- **Operator fusion** (opfusion): fast-path for simple queries at `src/gausskernel/runtime/opfusion/`
- **AI/ML integration**: AI optimizer at `src/gausskernel/optimizer/aioptimizer/`, DBMind at `src/gausskernel/dbmind/`
