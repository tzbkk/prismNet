# pacPrism 悼亡词

> 2025-11 — 2026-07
> C++23 · Boost.Beast · Boost.Asio

去中心化软件包缓存系统。三阶段规划：中心化缓存 → 校园分布式 → 公网 P2P。目标是用 P2P 网络替代中心化镜像。

Phase 1（中心化缓存代理）完成约 90%：Boost.Asio 异步 HTTP 服务器（Range 206 / Conditional 304）、文件缓存（SHA256 + 指数退避）、DHT 9 维 unordered_map 索引（从 vector 重构，核心操作 O(1)）、Debian 包解析器、CMake 模块化版本系统。

Phase 2/3（P2P 分布式网络）从未开始。节点发现、Kademlia、跨节点传输全部停在设计阶段。停在了 P2P 的前夜。

放弃原因：开发后期发现 apt-cacher-ng 已解决同一问题；P2P 复杂度远超预期；中心化镜像已经够快，问题不够痛。

这是作者第一次在 AI agents 辅助下完成中小型项目。在这个过程中学会了 Boost.Asio 异步模型——io_context、shared_from_this 生命周期、streambuf 的 prepare/commit 模式。也经历了一次认知转折：2025-12-23 全盘否定了 GLM-4.6 时代的浮夸文风，确立"Working > Design, Tested > Implemented"的务实原则。从被 AI 牵着走，到驾驭 AI。

去中心化的思想没有死。它延续到了 frontier。

代码归档于此分支。
