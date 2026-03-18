# LLM-UUID-Dispatcher

[中文](./README.md) | [English](./README_EN.md)

`LLM-UUID-Dispatcher` is a prototype inference gateway for multi-request LLM workloads. Its core goal is to preserve a unique identifier for each request and return the correct result under concurrent execution.

## Project Positioning

In industrial monitoring, forecasting, and multi-device inference scenarios, teams often face:

- multiple requests arriving concurrently
- multiple time-granularity tasks being triggered together
- a strict need to match responses back to requests
- upper-layer systems expecting one unified HTTP interface

This project focuses on request identification, concurrent scheduling, and result mapping.

## Current Capabilities

- unified HTTP API entry
- UUID propagation across requests and responses
- thread-pool based concurrent inference dispatch
- result return via vLLM / OpenAI-compatible backends

## Source Origin

- derived from internal prototypes for UUID-tracked inference dispatch
- includes ideas from industrial monitoring task gateways
- representative scripts:
  - `app.py`
  - `talk_big_model.py`
  - `test_post.py`
  - `说明.md`

## Good Technical Highlights

- Flask-based inference service wrapper
- UUID task identification
- concurrent request scheduling
- request-result mapping

## One-Line Resume Version

Designed and implemented a UUID-based multi-request LLM inference service that supports concurrent task dispatch, request-result mapping, and unified API output for multi-device and multi-timescale prediction workloads.

## Remaining Cleanup Work

- fix variable-shadowing issues
- replace blocking waits with a clearer task-mapping mechanism
- remove offline wheels, plots, and generated result files
- add API documentation and load-testing notes
- extract reusable configuration modules

## Recommended Initial Repo Structure

```text
llm-uuid-dispatcher/
├── README.md
├── README_EN.md
├── LICENSE
├── requirements.txt
├── dispatcher/
│   ├── __init__.py
│   ├── app.py
│   ├── client.py
│   ├── task_manager.py
│   └── config.py
└── examples/
    ├── request_example.json
    └── stress_test.py
```
