# Ahmed Tarek (`Mido191020`)
**Systems & Backend Software Engineer**

Computer Science graduate (**B.Sc. 2025**, Ahram Canadian University) focused on **low-level systems programming, operating systems, computer networks, and backend engineering**. I like building foundational software from scratch—memory allocators, virtual-memory simulators, raw binary network protocols, and tested backend services—to understand how systems behave under the hood.

---

### Core Systems & Backend Projects

- **[`Build_DNS-_from-_scratch`](https://github.com/Mido191020/Build_DNS-_from-_scratch)** *(C, POSIX/WinSock, ASan/UBSan CI)*  
  Raw UDP DNS wire-format client and forwarding proxy. Implements 12-byte RFC-compliant headers, label-length domain encoding, bounds-checked IPv4 A-record parsing, and `select()`-timed request tracking.

- **[`Writing-my-own-malloc`](https://github.com/Mido191020/Writing-my-own-malloc)** *(C++17, `std::mutex`, ASan/UBSan CI)*  
  Thread-safe custom heap allocator over a 640 KB arena supporting `max_align_t` alignment, binary-search pointer lookup (`bsearch`), first-fit block splitting, and adjacent free-chunk coalescing.

- **[`LRU-Cache`](https://github.com/Mido191020/LRU-Cache)** *(C++17, ASan/UBSan CI)*  
  Generic templated `LRUCache<K, V>` pairing `std::unordered_map` with a sentinel doubly linked list for $O(1)$ `get`, `put`, and eviction.

- **[`paging-simulator`](https://github.com/Mido191020/paging-simulator)** *(C++17, ASan/UBSan CI)*  
  Virtual-memory MMU simulator modeling 12-bit page offsets, a 4-entry LRU TLB, and a separate-chaining Inverted Page Table indexed by `(PID, VPN)` over 32 physical frames.

- **[`URL-Shortener`](https://github.com/Mido191020/URL-Shortener)** *(Node.js, Express, MongoDB, `node:test` CI)*  
  RESTful URL shortener using `crypto.randomBytes` collision-checked codes, MongoDB unique indexing, strict `http:`/`https:` protocol validation, and relative-origin safe redirects.

---

### Technical Stack

- **Systems & Core:** C, C++17, Go, POSIX/WinSock Sockets, Win32/ConPTY, CMake, Make, ASan/UBSan
- **Backend & Data:** Node.js, Express, PostgreSQL, MongoDB, SQL Server, REST APIs
- **Tooling & Testing:** Git, GitHub Actions CI, Docker, Linux, `node:test`

---

### Open-Source Contributions
- **`microsoft/vcpkg` (PR #49566, Merged Upstream):** Fixed SPDX license metadata for `c-ares`, updated port-version tracking, and aligned registry baseline/version files.

---

### Connect
[Portfolio](https://mido191020.github.io) • [Email](mailto:midotark@icloud.com) • [LinkedIn](https://linkedin.com/in/ahmed-tarek-xmax)
