# LLM-UUID-Dispatcher

[中文](./README.md) | [English](./README_EN.md)

`LLM-UUID-Dispatcher` 是一个面向多请求场景的大模型推理网关原型，核心目标是为每个请求保留唯一标识，并在并发调用中稳定返回对应结果。

## 项目定位

在工业监测、预测任务和多设备推理场景里，经常会出现：

- 多请求并发进入
- 多时间粒度任务同时调用
- 需要请求和返回结果严格对应
- 上游系统希望拿到统一的 HTTP 接口

这个项目解决的是“请求标识管理 + 并发调度 + 结果映射”的工程问题。

## 当前能力

- 统一 HTTP API 入口
- UUID 请求标识透传
- 基于线程池的并发推理调用
- 调用 vLLM / OpenAI 兼容接口完成结果回传

## 对应源码原型

- UUID 请求追踪推理服务原型
- 工业监测任务调度原型
- 关键脚本：
  - `app.py`
  - `talk_big_model.py`
  - `test_post.py`
  - `说明.md`

## 适合展示的技术点

- Flask 推理服务封装
- UUID 任务标识设计
- 并发请求调度
- 请求结果映射与回传

## 适合写进简历的一句话

设计并实现带 UUID 标识的多请求大模型推理服务，支持并发任务调度、请求结果映射与统一 API 输出，可用于多设备、多时间粒度预测任务的状态化管理。

## 当前需要清洗的内容

- 修复变量命名遮蔽问题
- 将同步等待改造成更清晰的任务映射机制
- 去掉离线 wheel 包、日志图和测试结果文件
- 补充接口文档和压测说明
- 添加可复用的配置模块

## 推荐的仓库初始结构

```text
llm-uuid-dispatcher/
├── README.md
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
