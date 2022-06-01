- Learning notes of boost asio documentation

# Overview
## 1. Rationale 基本原理

refer to https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/rationale.html

大多数程序都以某种方式与外界交互，无论是通过文件、网络、串行电缆还是控制台。有时，与网络一样，单个 I/O 操作可能需要很长时间才能完成。这对应用程序开发提出了特殊的挑战。

Boost.Asio 提供了管理这些长时间运行操作的工具，而不需要程序使用基于线程和显式锁定的并发模型。

Boost.Asio 库适用于使用 C++ 进行系统编程的程序员，这些程序员通常需要访问诸如网络等操作系统功能。特别是，Boost.Asio 解决了以下目标：

* 可移植性。该库应支持一系列常用操作系统，并在这些操作系统之间提供一致的行为。

* 可扩展性。该库应有助于开发可扩展到数千个并发连接的网络应用程序。每个操作系统的库实现都应该使用最能实现这种可伸缩性的机制。

* 效率。该库应支持分散-收集 I/O 等技术，并允许程序最大限度地减少数据复制。

* 基于已有的 API 的概念建模，例如 BSD 套接字。 BSD 套接字 API 已被广泛实现和理解，并且在许多文献中都有介绍。
其他编程语言通常使用类似的网络 API 接口。在合理的范围内，Boost.Asio 应该利用现有的实践。

* 使用方便。该库应该通过采用工具包而不是框架方法来为新用户提供较低的入门门槛。
也就是说，它应该尽量减少前期投入的时间，只学习一些基本的规则和指导方针。之后，软件库的用户应该只需要了解正在使用的特定功能。

* 进一步抽象的基础。该库应允许开发提供更高抽象级别的其他库。例如，HTTP 等常用协议的实现。
尽管 Boost.Asio 一开始主要关注网络，但它的异步 I/O 概念已经扩展到包括其他操作系统资源，例如串行端口、文件描述符等。

## 2. 核心概念和功能
refer to https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core.html

* [Boost.Asio 基本结构](basics-boost-asio-anatomy)
* [The Proactor Design Pattern: Concurrency Without Threads](proactor-design-pattern)
* [Threads and Boost.Asio](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/threads.html)
* [Strands: Use Threads Without Explicit Locking](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/strands.html)
* [Buffers](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/buffers.html)
* [Streams, Short Reads and Short Writes](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/streams.html)
* [Reactor-Style Operations](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/reactor.html)
* [Line-Based Operations](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/line_based.html)
* [Custom Memory Allocation](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/allocation.html)
* [Handler Tracking](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/handler_tracking.html)
* [Concurrency Hints](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/concurrency_hint.html)
* [Stackless Coroutines](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/coroutine.html)
* [Stackful Coroutines](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/spawn.html)
* [Coroutines TS Support](https://www.boost.org/doc/libs/1_75_0/doc/html/boost_asio/overview/core/coroutines_ts.html)

## 3. [Composition and Completion Tokens](boost-asio-composition)
## 4. [Networking](boost-asio-networking)
## 5. [Timers](https://www.boost.org/doc/libs/1_79_0/doc/html/boost_asio/overview/timers.html)
## 6. [Files](https://www.boost.org/doc/libs/1_79_0/doc/html/boost_asio/overview/files.html)
## 7. [Pipes](https://www.boost.org/doc/libs/1_79_0/doc/html/boost_asio/overview/pipes.html)
## 8. [Serial Ports](https://www.boost.org/doc/libs/1_79_0/doc/html/boost_asio/overview/serial_ports.html)
## 9. [Signal Handling](https://www.boost.org/doc/libs/1_79_0/doc/html/boost_asio/overview/signals.html)