## UDP Clients

### `connect`

To connect to a remote UDP server, call the `Socketry::UDP::Socket.connect` method:

```ruby
udp_socket = Socketry::UDP::Socket.connect("8.8.8.8", 53)
```

### `send`

To send a datagram to a remote server, call `#send` on the `Socketry::UDP::Socket` instance with a message:

```ruby
query = Resolv::DNS::Message.new
query.id = 1
query.rd = 1
query.add_question "github.com", Resolv::DNS::Resource::IN::A

udp_socket.send query.encode
```

### `recvfrom`

To receive a response from a remote server, call `#recvfrom` on a `Socketry::UDP::Socket` instance with the maximum length of a packet you wish to receive:

```ruby
datagram = udp_socket.recvfrom(512)
```

This will return a `Socketry::UDP::Datagram` instance containing the received message. Calling `#message` on the datagram object returns the underlying message:

```
>> Resolv::DNS::Message.decode(datagram.message)
=> #<Resolv::DNS::Message:0x007fd65d082ab0 @id=1, @qr=1, @opcode=0, @aa=0, @tc=0, @rd=1, @ra=1, @rcode=0, @question=[[#<Resolv::DNS::Name: github.com.>, Resolv::DNS::Resource::IN::A]], @answer=[[#<Resolv::DNS::Name: github.com.>, 177, #<Resolv::DNS::Resource::IN::A:0x007fd65d0818e0 @address=#<Resolv::IPv4 192.30.253.112>, @ttl=177>], [#<Resolv::DNS::Name: github.com.>, 177, #<Resolv::DNS::Resource::IN::A:0x007fd65d080d50 @address=#<Resolv::IPv4 192.30.253.113>, @ttl=177>]], @authority=[], @additional=[]>
```

## UDP Servers

Coming soon!