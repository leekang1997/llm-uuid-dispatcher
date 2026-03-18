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

## Why This Project Exists

Once an LLM service is no longer just a single chat endpoint, but needs to support multiple devices, multiple time scales, or multiple prediction tasks at once, matching requests back to results becomes a real engineering problem.

- concurrent requests can easily get mixed up
- upstream systems often need to keep their own task identifiers
- the service layer has to balance concurrency, traceability, and result return
- debugging becomes harder as the inference chain grows

This project is designed around one core question: how to track requests, schedule them, and return results to the correct caller reliably.

## How To Use It

A typical usage pattern is:

1. The upstream system generates a UUID or business key for each request.
2. The request payload and UUID are sent together to the inference gateway.
3. The service dispatches the request internally and handles concurrent model calls.
4. The final response returns with the original UUID so the caller can safely map it back into storage or workflow state.

It is useful for:

- industrial monitoring and forecasting systems
- multi-device status analysis tasks
- LLM services that require request-level traceability
- API gateways that bridge existing business systems and model backends

## How The Project Works

The prototype can be understood in three layers:

- interface layer
  - receives external requests and parses the message plus unique identifier
- scheduling layer
  - uses a thread pool or task pool to handle concurrent jobs
- model invocation layer
  - forwards inputs to vLLM or another OpenAI-compatible backend and maps outputs back to the original request

The key value here is not just providing another chat API, but making task-state management clearer under concurrent workloads.

## How It Helps Others

- helps engineering teams build more controllable multi-request inference services
- helps upstream systems preserve a stable request identity chain
- helps debugging and log tracing become easier
- helps LLM projects build a production-style gateway faster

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
