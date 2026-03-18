# LLM-UUID-Dispatcher

[中文](./README.md) | [English](./README_EN.md)

`LLM-UUID-Dispatcher` is a prototype inference gateway for multi-request LLM workloads. Its core goal is to preserve a unique identifier for each request and return the correct result under concurrent execution.

## At A Glance

- Project type: a request-tracking and dispatch gateway in front of model serving
- Core goal: handle identifier propagation, concurrent scheduling, and result mapping
- Best for: engineering teams building industrial monitoring, forecasting, or multi-device inference APIs
- Dependency: requires an existing reachable model-serving backend
- Current stage: initial open-source release focused on request management and gateway design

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

## Prerequisites

This repository is not a standalone LLM inference engine. It sits between upstream business systems and an existing model-serving backend.

Before using it, you should already have:

1. a working model-serving backend
2. ideally an OpenAI-compatible inference endpoint, or your own adapter
3. a clear unique identifier strategy such as UUID, task id, or device id
4. a decision about whether your workflow is synchronous or should evolve into async task handling

If the underlying model service is unavailable, this repository cannot produce inference results on its own.

## Why This Project Exists

Once an LLM service is no longer just a single chat endpoint, but needs to support multiple devices, multiple time scales, or multiple prediction tasks at once, matching requests back to results becomes a real engineering problem.

- concurrent requests can easily get mixed up
- upstream systems often need to keep their own task identifiers
- the service layer has to balance concurrency, traceability, and result return
- debugging becomes harder as the inference chain grows

This project is designed around one core question: how to track requests, schedule them, and return results to the correct caller reliably.

## How To Use It

A typical usage pattern is:

1. Prepare a reachable model-serving backend such as a vLLM service.
2. The upstream system generates a UUID or business key for each request.
3. The request payload and UUID are sent together to the inference gateway.
4. The service dispatches the request internally and handles concurrent model calls.
5. The final response returns with the original UUID so the caller can safely map it back into storage or workflow state.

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

## What Needs To Be Configured

At minimum, you need to define:

- the underlying model-service endpoint
  - for example, a vLLM or OpenAI-compatible backend
- the unique request identifier field
  - such as `uuid`, `task_id`, or `device_id`
- concurrency control settings
  - such as thread-pool size, timeout, and retry strategy
- request and response schema
  - so upstream callers and the gateway agree on field conventions

The key boundary is:

- this project handles request tracking, scheduling, and result mapping
- the backend model service still generates the actual inference output

So if the backend is unstable, the gateway can help manage flow, but it does not replace the model service itself.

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

## Quick Start Idea

```bash
# 1. prepare an OpenAI-compatible model-serving backend
# 2. implement or connect the gateway layer from this repo
# 3. validate the full request chain with a uuid-based request example
```

## A More Accurate Mental Model

It is best to think about this project as:

- a request-management layer in front of model serving
- not a replacement for the inference backend itself

So the practical order is:

- get model serving working first
- then use this repository to add request tracking and concurrent dispatch
