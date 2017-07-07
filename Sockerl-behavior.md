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
Example:  
```erlang
-module(my_server).
-behaviour(sockerl).
-export([start_link/2
        ,listen_init/2
         ...]).


start_link(ServerName, ServerPort) ->
    InitArg = ServerName,
    sockerl:start_link_server(?MODULE, InitArg, ServerPort).


listen_init(ServerName, ListenSock) ->
    io:format("Server ~p binded to Socket ~p~n", [ServerName, ListenSock]),
    State = {ServerName, 0},
    {ok, State}.
```
You will see usage of `State` in above code in explaining next callback function.  
This callback in mandatory for server implementation.  




#### connector_init/2