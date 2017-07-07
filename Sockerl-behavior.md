 In Erlang, a behavior is a design pattern implemented in a module/library. It provides functionality in a fashion similar to inheritance in object-oriented programming. A number of callback functions must be defined for each behavior to work in a module called callback-module.  
When you want to start a server or client, you should specify your module which has some callbacks for Sockerl application.  
Sockerl will call functions of your module in different states for different things. For example in server or client implementation, when connection process receives a packet from socket, calls `YourModule:handle_packet` with some arguments and assumes that your function will return some valid values which it can understands.  
 **sockerl** behavior has some optional and some mandatory callbacks which you may want to define in your callback module.



#### listen_init/2
A server can be started with one of `sockerl:start_link_server/3-4-5` functions. One of mandatory arguments is `InitArgument` which can be any Erlang term you want.  
Sockerl server will pass this argument to `YourModule:listen_init/2` as first argument. Second argument is listen socket for the server.  
`listen_init` should return one of `'ok'`, `{'ok', State}`, `{'stop', Reason}` and `'ignore'`.  
`State` is your own data which you want to use or change or increase or decrease, etc in future.  
For executing other callbacks, Sockerl will give them `State`.  
If it returns `{'stop', Reason}`, entire server will crash with reason `Reason`.  
This callback is mandatory for server implementation.  




#### connector_init/2
Every server or client implementation must define this function.  
In server side when a server-acceptor accepts new connection, gives connected socket to its pool supervisor for starting:

![sockerl_server.png](https://github.com/Pouriya-Jahanbakhsh/sockerl/blob/master/priv/architectures/server.png)

Pool supervisor gives this socket to new process for controlling its different behaviors, (handling calls, cast, received packets, etc) so every connected socket has its own process. New process before doing anything calls `connector_init/2` once.  
It passes returned `State` of `listen_init/2` as first argument. If `listen_init/2` returns just 'ok', It passes `InitArg` instead. Second argument is `Metadata` that i will explain it blow.  
In Client side (When you implemented client) first argument always is your `InitArg`.  
Return values of `connector_init/2` can be `'ok'`, `{'ok', CallbackRetOpts}`, `{'stop', Reason}`, '{'stop', Reason, CallbackRetOpts}`, `'close'`, `{'close', CallbackRetOpts}` and `'ignore'`.  
Metadata is an Erlang record containig useful values.  
```erlang
#sockerl_metadata{socket         % Socket connection.
                 ,timeout        % last defined timeout, default is 'infinity'.
                 ,length         % how much byte passive socket should read from socket.
                 ,srtimeout      % passive socket receive timeout.
                 ,transporter    % transporter module, 'sockerl_tcp_transporter' for TCP 
                                 % and 'sockerl_ssl_transporter' for SSL.
                 ,options        % your start options.
                 ,last_message   % in connector_init/2 it's 'undefined' because process 
                                 % did not receive any Erlang message, but in other 
                                 % callbacks is the last message that process receives.
                 ,last_callback} % in connector_init/2 it's 'undefined' because process 
                                 % did not call other callbacks, but after this it will
                                 % be 'connector_init' and after that it's last callback
                                 % which process calls.
```