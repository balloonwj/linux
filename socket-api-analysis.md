# Linux 内核常用 Socket API 实现原理(通俗易懂版)

> 基于源码版本:**Linux 5.19-rc8**(`VERSION=5 PATCHLEVEL=19 SUBLEVEL=0 EXTRAVERSION=-rc8`)
> 以 IPv4 + TCP(`SOCK_STREAM`)为主线讲解。所有结论均来自实际源码,关键处标注了 `文件:行号`。

---

## 0. 先建立一个整体图景

可以把内核里的网络栈想象成一栋楼:

| 层 | 内核里的代表 | 通俗类比 |
|----|------------|---------|
| **VFS / 文件层** | `struct file` + fd | 你手里拿的"门牌号"(文件描述符) |
| **BSD socket 层** | `struct socket` + `proto_ops` | 大楼的"前台接待",对接所有协议族,提供统一接口 |
| **网络协议层** | `struct sock` + `proto` | 真正干活的"业务部门"(TCP/UDP 等) |
| **传输实现** | `tcp_sock` / `tcp_prot` 等 | 业务部门里具体的"专员" |

一个 socket 在内核里其实是**两个结构体**协作:

- **`struct socket`**(`include/linux/net.h:114`):BSD 抽象层,跟"协议无关",负责对接用户态。
- **`struct sock`**(`include/net/sock.h:352`):协议栈内部的核心,装着收发队列、状态机、序列号等。

两者互相指向:`socket->sk` 指向 sock,`sock->sk_wq` 又指回 socket 的等待队列(在 `sock_init_data()` 里建立,`net/core/sock.c:3302`)。

还有两张"函数表"很关键,贯穿全文:

- **`proto_ops`**(如 `inet_stream_ops`,`net/ipv4/af_inet.c:1019`):BSD 层的操作表,`bind/connect/accept/listen/sendmsg...` 都在这。
- **`proto`**(如 `tcp_prot`,`net/ipv4/tcp_ipv4.c:3019`):协议层的操作表,`connect/sendmsg/recvmsg/close/get_port...` 都在这。

> 记住这条调用链规律:**系统调用 → `sock->ops->xxx`(proto_ops)→ `sk->sk_prot->xxx`(proto)→ TCP 具体实现**。后面每个 API 都是这个套路。

---

## 1. `socket()` —— 开一个"网络文件"

**一句话**:申请一个 `struct socket` + `struct sock`,挂上 TCP 的两张函数表,再包装成一个文件描述符 fd 返回。

**调用链**(`net/socket.c`):
```
socket() → SYSCALL_DEFINE3(socket)      :1647
        → __sys_socket()                :1631
        → __sock_create()               :1444   ← 核心
        → sock_map_fd()                 :478    ← 变成 fd
```

**核心步骤**:

1. **分配 `struct socket`**:`sock_alloc()`(`net/socket.c:622`)从一个专用的伪文件系统 `sockfs` 里分配一个 inode。巧妙之处:socket 和 inode 是"打包"在一起分配的(`struct socket_alloc`,`include/net/sock.h:1498`),一次内存分配拿到两个结构,用 `SOCKET_I()`/`SOCK_INODE()` 宏互相转换。

2. **找协议族**:内核有个全局数组 `net_families[]`(`net/socket.c:224`)。`family=PF_INET` 就找到 `inet_family_ops`(`net/ipv4/af_inet.c:1110`),调用它的 `.create = inet_create`。

3. **`inet_create()` 选具体协议**(`net/ipv4/af_inet.c:245`):在 `inetsw_array[]`(`:1119`)里按 `type/protocol` 匹配。`SOCK_STREAM + IPPROTO_TCP` 命中这一项:
   ```c
   { .type = SOCK_STREAM, .protocol = IPPROTO_TCP,
     .prot = &tcp_prot,            // 协议层函数表
     .ops  = &inet_stream_ops, }   // BSD 层函数表
   ```
   于是 `sock->ops = &inet_stream_ops`,并用 `sk_alloc()` 分配 sock,`sk->sk_prot = &tcp_prot`。

4. **关联 socket 与 sock**:`sock_init_data()`(`net/core/sock.c:3302`)让 `sock->sk = sk`,设置初始状态 `sk->sk_state = TCP_CLOSE`,默认收发缓冲区大小,以及一堆回调(`sk_data_ready`、`sk_write_space` 等)。

5. **变成 fd**:`sock_map_fd()` → `get_unused_fd_flags()` 拿一个 fd 号,`sock_alloc_file()` 造一个 `struct file`(`file->private_data = sock`),`fd_install()` 装进进程的 fd 表。

> **通俗理解**:`socket()` 就像去政府大厅"开一个业务账户"。前台(socket)给你建档,后台业务部门(sock=TCP)分配专员,最后发给你一张"号码牌"(fd)。以后你所有操作都报这个号码牌。

---

## 2. `bind()` —— 给 socket 占一个"地址+端口"

**一句话**:把 IP 地址和端口号记到 sock 上,并通过哈希表确保端口不冲突。

**调用链**:
```
bind() → __sys_bind()       net/socket.c:1762
       → inet_bind()        net/ipv4/af_inet.c:435
       → __inet_bind()      net/ipv4/af_inet.c:460
       → sk->sk_prot->get_port() = inet_csk_get_port()   inet_connection_sock.c:366
```

**关键点**:

- **地址拷贝**:`move_addr_to_kernel()` 把用户态的 `sockaddr` 拷进内核。
- **权限检查**:绑定 1~1023 的"保留端口"需要 `CAP_NET_BIND_SERVICE` 能力(`__inet_bind` 里检查)。
- **记录地址**:`inet->inet_rcv_saddr = inet->inet_saddr = 绑定的IP`。
- **端口分配/查重**(`inet_csk_get_port`):
  - 如果端口为 0,自动找一个空闲端口(`inet_csk_find_open_port`)。
  - 否则到 **bind 哈希表** `hinfo->bhash[]` 里查这个端口有没有被占,处理 `SO_REUSEADDR`/`SO_REUSEPORT` 兼容(`inet_csk_bind_conflict`)。
  - 成功后 `inet_bind_hash()` 把 sock 挂到该端口的桶上,`sk->sk_num = port`。

> **通俗理解**:`bind()` 像"申请一个固定门牌号"。服务器才需要(客户端一般不 bind,`connect` 时自动分配临时端口)。哈希表就是物业的"门牌登记册",避免两家挂同一个号。

---

## 3. `listen()` —— 把 socket 变成"接待窗口",并准备两个排队队列

**一句话**:状态从 `CLOSE` 改成 `LISTEN`,初始化"全连接队列",并把 socket 放进监听哈希表。

**调用链**:
```
listen() → __sys_listen()           net/socket.c:1796
        → inet_listen()             net/ipv4/af_inet.c:193
        → inet_csk_listen_start()   inet_connection_sock.c:1040
```

**关键点**:

- `backlog` 参数会被内核参数 `somaxconn` 截断(`__sys_listen` 里),然后存进 `sk->sk_max_ack_backlog`。
- `inet_csk_listen_start()` 做三件事:
  1. `reqsk_queue_alloc()` 初始化 **全连接队列** `icsk_accept_queue`。
  2. 状态置为 `TCP_LISTEN`。
  3. `get_port` + `hash` 把 socket 加入监听哈希表,这样后续到来的 SYN 才能找到它。

### 两个队列(面试高频!)

| | 半连接队列(SYN queue) | 全连接队列(accept queue) |
|--|----------------------|--------------------------|
| 装什么 | 收到 SYN、握手没完成的连接 | 三次握手完成、等 accept 取走的连接 |
| 连接状态 | `TCP_NEW_SYN_RECV` | `TCP_ESTABLISHED` |
| 长度上限 | `sysctl_max_syn_backlog` | `sk_max_ack_backlog`(=listen 的 backlog) |
| 满了怎么办 | 触发 SYN cookie 或丢弃 | 丢弃,计 `LISTENOVERFLOWS` |
| 判满函数 | `inet_csk_reqsk_queue_is_full` | `sk_acceptq_is_full`(`sock.h:965`) |

> **通俗理解**:`listen()` 把柜台从"关闭"变成"营业"。门口有两条队:**半连接队列**是"还在填表登记的人",**全连接队列**是"表填好了、等着被叫号办业务的人"。`accept()` 就是柜员叫号。

---

## 4. `connect()` —— 客户端发起 TCP 三次握手

**一句话**:选路由、选源端口,状态置 `SYN_SENT`,发出 SYN 包,然后睡眠等待握手完成。

**调用链**:
```
connect() → __sys_connect()              net/socket.c:1985
         → inet_stream_connect()         net/ipv4/af_inet.c:718
         → tcp_v4_connect()              net/ipv4/tcp_ipv4.c:200
         → tcp_connect()                 net/ipv4/tcp_output.c:3825
```

**客户端关键步骤**(`tcp_v4_connect`):

1. `ip_route_connect()` 查路由,确定走哪个网卡、源 IP。
2. `tcp_set_state(sk, TCP_SYN_SENT)` —— **状态变为 SYN_SENT**。
3. `inet_hash_connect()` 自动分配一个临时源端口,并把连接登记进 ehash(established 哈希表)。
4. 生成初始序列号 ISN(`secure_tcp_seq`,带随机性,防序列号预测攻击)。
5. `tcp_connect()` 构造一个带 SYN 标志的 skb,放进重传队列,`tcp_transmit_skb()` 发出去,并**启动重传定时器**(默认 1 秒,没收到 SYN-ACK 会重发)。

**然后睡眠等待**:回到 `__inet_stream_connect`,调用 `inet_wait_for_connect()`(`af_inet.c:580`)。只要状态还在 `SYN_SENT|SYN_RECV` 就睡眠,直到被唤醒或超时。

**收到 SYN-ACK 后**(软中断里):`tcp_rcv_synsent_state_process()`(`tcp_input.c:6155`)校验 ACK → `tcp_finish_connect()` 把状态改为 **`TCP_ESTABLISHED`**(`tcp_input.c:6042`)→ 唤醒睡眠的 `connect()`。

### 服务端是怎么配合的?(被动握手)

虽然服务端不主动调 `connect`,但内核在软中断里处理客户端的包:

1. **收到 SYN** → `tcp_conn_request()`(`tcp_input.c:6889`):创建一个轻量的 `request_sock`,生成服务端 ISN,**放入半连接队列**,回 SYN-ACK。
2. **收到最后的 ACK** → `tcp_check_req()`(`tcp_minisocks.c:563`)校验 → `tcp_v4_syn_recv_sock()` 基于 listener "克隆"出一个**真正的新 sock**(`tcp_create_openreq_child`)→ `inet_csk_reqsk_queue_add()` **放入全连接队列** → 唤醒在 `accept()` 上等待的进程。

### 三次握手状态总表

| 报文 | 客户端状态 | 服务端状态 | 关键代码 |
|------|----------|----------|---------|
| ① SYN→ | CLOSE→**SYN_SENT** | LISTEN | `tcp_ipv4.c:275` |
| ②←SYN-ACK | SYN_SENT | LISTEN→**SYN_RECV**(半连接队列) | `tcp_input.c:7016` |
| ③ ACK→ | SYN_SENT→**ESTABLISHED** | SYN_RECV→**ESTABLISHED**(进全连接队列) | `tcp_input.c:6042 / 6538` |

> **通俗理解**:`connect()` 就是打电话。你拨号(SYN)、对方回"喂?能听到吗"(SYN-ACK)、你说"能听到"(ACK),三句话确认双方收发都正常,通话(连接)才算建立。期间你一直"举着电话等"(睡眠),接通了才返回。

---

## 5. `accept()` —— 从全连接队列里"叫号"取出一个连接

**一句话**:从全连接队列摘下一个已完成握手的连接,为它分配新的 fd 返回;队列空就阻塞等待。

**调用链**:
```
accept() → __sys_accept4()        net/socket.c:1921
        → do_accept()             net/socket.c:1822
        → inet_accept()           net/ipv4/af_inet.c:734
        → inet_csk_accept()       inet_connection_sock.c:475   ← 核心
```

**关键步骤**:

1. `inet_csk_accept()` 检查全连接队列 `icsk_accept_queue`:
   - **空** 且阻塞模式 → `inet_csk_wait_for_connect()`(`:427`)睡眠,等握手完成时被 `sk_data_ready` 唤醒。
   - **空** 且非阻塞 → 直接返回 `-EAGAIN`。
   - **非空** → `reqsk_queue_remove()` 摘下队头,拿到那个新 sock。
2. 回到 `do_accept`:`sock_alloc()` 造一个新的 `struct socket`,`sock_graft()` 把新 sock 接上去,再分配一个**新的 fd** 返回。
3. 如果传了 `upeer_sockaddr`,用 `getname` 取出对端地址拷给用户。

> **关键认知**:监听用的 fd 和 accept 返回的 fd **是两个不同的 socket**。监听 socket 一直在 LISTEN 状态当"接待员",每个客户端连接是一个独立的新 socket。

> **通俗理解**:`accept()` 是柜员喊"下一位"。有人在等(全连接队列非空)就立刻办;没人就趴在柜台上打盹(阻塞),来人了被叫醒。

---

## 6. `send()` / `write()` —— 把数据塞进发送缓冲区

**一句话**:把用户数据拷贝进内核 skb,挂到发送队列,合适时机交给下层发出去;缓冲区满就阻塞。

**调用链**:
```
send()/write() → sock_sendmsg()         net/socket.c:729
             → inet_sendmsg()           net/ipv4/af_inet.c:812
             → tcp_sendmsg_locked()     net/ipv4/tcp.c:1192   ← 核心
```

**发送核心步骤**(`tcp_sendmsg_locked`):

1. **检查发送内存**:`sk_stream_memory_free()` 看 `sk_wmem_queued`(已用)有没有超过 `sk_sndbuf`(上限)。
2. **分配 skb**:`tcp_stream_alloc_skb()`。
3. **拷贝数据**:`skb_copy_to_page_nocache()` 把用户数据拷进 skb 的页面(或走零拷贝路径)。
4. **入发送队列**:`tcp_skb_entail()` 把 skb 挂到 `sk->sk_write_queue` 尾部,更新序列号和内存计数。
5. **决定要不要立刻发**:
   - `forced_push()`(`tcp.c:647`):积压数据超过半个窗口就强制发。
   - `tcp_push()`(`:695`):真正触发发送。**Nagle 算法**就在这一带——小包会被攒一攒再发,减少"一个字节一个包"的浪费;`TCP_NODELAY` 关闭它,`TCP_CORK`/`MSG_MORE` 则进一步攒包。

**缓冲区满 → 阻塞**:跳到 `wait_for_space`,先把已有数据 `tcp_push` 出去,再 `sk_stream_wait_memory()`(`net/core/stream.c:118`)睡眠。等对端 ACK 确认了旧数据、腾出空间后被唤醒。

> **重要认知**:`send()` 返回成功**只代表数据进了内核发送缓冲区**,不代表对方收到了。真正的可靠传输(重传、确认)由 TCP 在后台用重传队列 + ACK 完成。

> **通俗理解**:`send()` 像把信投进"邮局的待发筐"(发送队列)。筐满了你就得等邮差取走一批(对端 ACK)才能再投。Nagle 算法是邮局的策略:"零碎小信攒一攒凑一车再发",省运力。

---

## 7. `recv()` / `read()` —— 从接收缓冲区取数据

**一句话**:从接收队列里把 skb 数据拷给用户;队列空就阻塞等数据到来。

**调用链**:
```
recv()/read() → sock_recvmsg()          net/socket.c:1009
             → inet_recvmsg()           net/ipv4/af_inet.c:840
             → tcp_recvmsg_locked()     net/ipv4/tcp.c:2299   ← 核心
```

**接收核心步骤**(`tcp_recvmsg_locked`):

1. **遍历接收队列** `sk->sk_receive_queue`,按序列号找到该读的 skb。
2. **拷贝到用户空间**:`skb_copy_datagram_msg()`,并推进 `copied_seq`(已交付给应用的序列号)。
3. **队列空 → 阻塞**:
   - 非阻塞 → `-EAGAIN`。
   - 阻塞 → `tcp_cleanup_rbuf()` 更新窗口、必要时回 ACK,然后 `sk_wait_data()`(`net/core/sock.c:2884`)睡眠等新数据。
4. **读完后**:`tcp_cleanup_rbuf()`(`tcp.c:1536`)可能因为腾出了接收缓冲区而发送一个"窗口更新"ACK,告诉对端"我又能收了,继续发"。

**数据是什么时候进接收队列的?** 不是 `recv()` 时才去网卡拿!而是**网卡收到包 → 软中断 → `tcp_v4_rcv()` → `tcp_rcv_established()`**,在那里把按序到达的数据 `__skb_queue_tail()` 进 `sk_receive_queue`(`tcp_input.c:4735`),然后 `sk_data_ready` 唤醒可能在等的 `recv()`。`recv()` 只是个"取货"动作。

> **通俗理解**:数据像快递,网卡和软中断是快递员,趁你不在的时候就把包裹放进了"你家门口的收件箱"(接收队列)。`recv()` 只是你去开箱取件。箱子空你就守着等(阻塞),箱子被快递员塞了新件就叫醒你。

---

## 8. `close()` —— 关闭连接,触发四次挥手

**一句话**:fd 引用计数归零 → 一路下到 `tcp_close` → 发 FIN,走四次挥手,最后进 TIME_WAIT。

**调用链**:
```
close() → filp_close() → fput()  [引用计数减到0]   fs/file_table.c
       → __fput() → sock_close()        net/socket.c:1363
       → inet_release()                 net/ipv4/af_inet.c:404
       → tcp_close() / __tcp_close()    net/ipv4/tcp.c:2908 / 2737
```

**关键点**:

- **引用计数**:`close()` 不一定立刻关连接。`fput()` 把 `file` 引用减 1,只有减到 0(没有别的 fd/进程共享它)才真正触发关闭。
- **`__tcp_close()` 的几种情况**:
  - 接收队列还有没读的数据 → 发 **RST**(粗暴重置),计 `TCPABORTONCLOSE`。
  - 设了 `SO_LINGER` 且超时为 0 → 发 **RST**。
  - 正常情况 → `tcp_close_state()` 改状态并 `tcp_send_fin()` 发 **FIN**。
- **状态机精髓**:`tcp_close_state()` 查一张 `new_state[]` 表(`tcp.c:2645`)决定下一个状态和是否发 FIN。

### 四次挥手状态流转

**主动关闭方**:
```
ESTABLISHED --发FIN--> FIN_WAIT1 --收ACK--> FIN_WAIT2 --收FIN/回ACK--> TIME_WAIT --2MSL--> CLOSE
```
**被动关闭方**:
```
ESTABLISHED --收FIN--> CLOSE_WAIT --应用close()发FIN--> LAST_ACK --收ACK--> CLOSE
```
- 被动方收到 FIN 时,`recv()` 会返回 0(读到 EOF),提示应用"对方关了,该收尾了"。
- `CLOSE_WAIT` 堆积通常意味着**应用代码忘了调 `close()`**,是常见 bug。

### TIME_WAIT 与 2MSL

- 主动关闭方最后进入 `TIME_WAIT`,等待 `TCP_TIMEWAIT_LEN = 60*HZ`(约 60 秒,`include/net/tcp.h:123`)。
- 为啥要等?① 防止最后那个 ACK 丢了,对端重发 FIN 时还能回应;② 让网络里旧连接的残留报文自然消亡,避免污染用新端口建立的连接。
- TIME_WAIT 用的是轻量结构 `inet_timewait_sock`(不是完整 sock,省内存),由 `tcp_time_wait()`(`tcp_minisocks.c:246`)创建并挂进哈希表。

### `close()` vs `shutdown()`

| | `close()` | `shutdown()` |
|--|----------|--------------|
| 释放 fd | 是 | 否 |
| 方向 | 收发都关 | 可只关读、只关写、或都关 |
| 引用计数 | 减引用,可能不立刻断开 | 不管引用,直接操作 TCP |
| 典型用途 | 彻底关闭 | `shutdown(SHUT_WR)` 发 FIN 但还能继续收数据(半关闭) |

> **通俗理解**:四次挥手像两人挂电话要各说一次"我说完了"+"好的"。主动挂的一方要在 `TIME_WAIT` 多等一会儿(2MSL),确保对方真听到了"再见",免得线路里的旧话被下一通电话误听。

---

## 9. 一图总结:三大函数表如何串起一切

```
            用户态: socket() bind() listen() accept() connect() send() recv() close()
                                       │
   ┌───────────────────────────────────┼────────────────────────────────────┐
   │  net/socket.c  __sys_xxx()  ——把 fd 换成 struct socket,做安全检查        │
   └───────────────────────────────────┼────────────────────────────────────┘
                                        │ sock->ops->xxx
   ┌───────────────────────────────────┼────────────────────────────────────┐
   │  proto_ops = inet_stream_ops (af_inet.c:1019)                            │
   │  inet_bind / inet_listen / inet_accept / inet_stream_connect / ...       │
   └───────────────────────────────────┼────────────────────────────────────┘
                                        │ sk->sk_prot->xxx
   ┌───────────────────────────────────┼────────────────────────────────────┐
   │  proto = tcp_prot (tcp_ipv4.c:3019)                                      │
   │  tcp_v4_connect / inet_csk_accept / tcp_sendmsg / tcp_recvmsg / tcp_close│
   └─────────────────────────────────────────────────────────────────────────┘
```

**核心数据结构速记**:
- `struct socket`(BSD层) ↔ `struct sock`(协议层),互相指向。
- 收发缓冲:`sk_write_queue`(发) / `sk_receive_queue`(收);上限 `sk_sndbuf`/`sk_rcvbuf`。
- 连接队列:半连接(`request_sock` + `TCP_NEW_SYN_RECV`)/ 全连接(`icsk_accept_queue` + `ESTABLISHED`)。
- 状态机:`include/net/tcp_states.h:12` 的 12 个 TCP 状态,贯穿握手与挥手。

**最该记住的几个"反直觉"结论**:
1. 一个 socket = `struct socket` + `struct sock` 两个对象。
2. `listen` socket 和 `accept` 返回的 socket 是不同对象。
3. `send` 成功 ≠ 对方收到,只是进了内核发送缓冲区。
4. 数据是软中断在你 `recv` 之前就放进接收队列的,`recv` 只是取货。
5. `close` 因引用计数,未必立刻断开;主动关闭方要经历 `TIME_WAIT`。
