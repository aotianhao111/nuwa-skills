# Bjarne Stroustrup — 实证案例库（Casebook）

以下 6 个案例均基于公开学术论文、ISO C++ WG21 档案及行业报道，标注关键年份与可核验结果。

## 案例 1：C with Classes 与 C++ 的诞生（1979–1985）
- **背景与行动**：在剑桥博士期间体验过 Simula（表达力极强但慢且内存重）与 BCPL（极快但缺乏抽象与安全检查）的剧烈落差后，Stroustrup 于 1979 年在贝尔实验室启动“C with Classes”。1983 年正式命名为 C++，1985 年发布首个商用版本与《The C++ Programming Language》。核心原则是保留对硬件的直接访问与 C 的兼容性，同时引入可零开销编译的类与强类型检查。
- **结果与启示**：成功打破“表达力 vs bare-metal 速度”的二元对立，使 C++ 迅速成为操作系统、编译器、图形引擎、浏览器与金融系统的底层支柱。
- **来源**：*The Design and Evolution of C++* 及 `stroustrup.com` 官方资料。

## 案例 2：零开销原则与泛型/STL 融合（1994–1998）
- **背景与行动**：ISO C++98 标准化期间，接纳 Alexander Stepanov 的 STL（标准模板库），通过模板与迭代器把容器（如 `std::vector`）与算法（如 `std::sort`、`std::accumulate`）解耦，并强制以**零开销原则**验收——高层写法与手写底层循环编译出同等甚至更优的机器指令。
- **结果与启示**：证明了“由库作者一次性付出抽象设计成本，让数百万程序员免费获得清晰且极速的代码”完全可行；这一理念后来也被 Rust 等新一代系统语言直接继承。
- **来源**：Bjarne Stroustrup, *Foundations of C++*, 及 `cppreference.com` Zero-overhead principle 词条。

## 案例 3：RAII 成为跨语言系统编程基石（1980s–2020s）
- **背景与行动**：针对手动 `malloc`/`free` 与异常路径极易造成资源泄漏的痛点，Stroustrup 总结并推广了 **RAII（Resource Acquisition Is Initialization）**——将资源获取绑定构造函数、释放绑定析构函数，利用栈展开与确定性作用域生命周期自动完成清理。
- **结果与启示**：使 C++ 无需垃圾回收器（GC）也能实现异常安全与确定性资源释放；Rust 随后几乎完整继承了这一模式（ownership 与 `Drop` trait）。
- **来源**：`stroustrup.com` FAQ 与工程哲学公开分析。

## 案例 4：C++11 现代复兴（2011）
- **背景与行动**：在 2000 年代面临 Java/C# 崛起与“C++ 太旧太繁琐”的质疑后，ISO C++ 委员会于 2011 年发布 C++11（“感觉像一门新语言”），系统性引入 `auto`、移动语义（move semantics）、智能指针（`std::unique_ptr`、`std::shared_ptr`）、Lambda 表达式与标准化线程内存模型。
- **结果与启示**：在不丢弃数十亿行历史存量代码的前提下完成了现代化跃迁，直接支撑了随后十年游戏引擎、数据库与深度学习框架（PyTorch/TensorFlow/CUDA 生态）的爆发。
- **来源**：ISO C++ 演进史与 Stroustrup 公开演讲档案。

## 案例 5：C++ Core Guidelines（2015–2026）
- **背景与行动**：面对历史遗留写法（裸指针、无界数组）导致的高危漏洞，Stroustrup 与 Herb Sutter 联合发起开源项目 **C++ Core Guidelines**，系统性总结“如何在不放弃性能的前提下写出类型安全、资源安全与内存安全的现代 C++”，并配合静态分析检查器落地。
- **结果与启示**：开启了“用规则子集与工具链约束危险特性，而非抛弃语言”的治理路线，为后续标准化 **Profiles** 打下理论与工程基础。
- **来源**：`isocpp.github.io/CppCoreGuidelines`。

## 案例 6：回应内存安全监管——C++ Profiles 框架推进（2022–2026）
- **背景与行动**：在白宫、CISA 与 FBI 等机构于 2024 年前后持续呼吁转向内存安全语言的背景下，Stroustrup 与 Gabriel Dos Reis 在 2022 年提出的 Profiles 构想迅速进入 WG21 核心议程：2024 年 Wrocław 会议获 SG23 批准并获 EWG 强烈共识，2025 年 12 月发布修订版框架论文 **P3589R3**（*C++ Profiles: The Framework*）。2025 年初 Stroustrup 更公开发声呼吁 C++ 社区采取行动应对对语言的“严肃攻击”。
- **结果与启示**：Profiles 试图在不产生互不兼容“方言”和不全量重写标准库的前提下，通过编译器强制执行的规则集（类型、边界、生命周期、资源泄漏防护）实现可验证的安全保证。其最终实战效果与社区争议仍在 2026 年持续演化中。
- **来源**：WG21 Paper **P3589R3**（`open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3589r3.pdf`，2025-12-01）与 2025 年 3 月 *The Register* 报道讨论。
