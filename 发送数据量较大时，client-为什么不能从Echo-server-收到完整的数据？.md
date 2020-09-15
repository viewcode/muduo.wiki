# 问题来源：
https://github.com/chenshuo/muduo/issues/366

# 原因

- muduo不支持 receiver 发送缓冲区的数据清空后，再close，而是直接 disable receiver channel event。

# 相关问题

1. 客户端如何数据发送成功，且安全地关闭tcp？
  - Client如何保证发送出去？
    - 发送最后一条消息后，delete_later(shared_from_this)，待服务器收到消息后，主动关闭连接，client read EOF之后，close和析构自己
    - 如果服务端不主动关闭，或者关闭消息丢失，那么客户端会内存泄露
  - Client何时进行关闭？
    - client收到server 主动关闭连接的消息时，自己可以安全地进行close

2. 在1的前提下，类似echo的服务，服务端能保证数据都能发送到客户端吗？

- 不能。如果想保证服务端发送完整，怎么办？修改server的机制，read EOF之后，检查发送缓冲区是否清空，待清空后，再close(或者定时，延迟close和析构)。

3. destroyChannel 的时候，为什么使用的是shared_from_this 来支持tcp connection 的关闭 connection_callback_(this)？

- Tcp connection何时析构？ connectDestroyed之后，conn.reset()

```
    conn->getLoop()->runInLoop(
      boost::bind(&TcpConnection::connectDestroyed, conn));
    conn.reset();
```
- 为什么使用connectDestroyed(shared_from_this)? 若回调中，有另外一个线程引用了tcp connection，最好是 shared from this，避免访问异常。若在同一个线程中，没有太大必要使用shared_from_this.


