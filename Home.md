#### Overview  
Sockerl is an advanced Erlang/Elixir socket library for TCP protocols and provides fast, useful and easy-to-use API for implementing server, clients and connection pools.  




#### Features  
* By implementing `sockerl` behavior, you have robust and fast server or connection pool.  

* In server and client implementation every connection has its own process and Sockerl provides useful and simple API for accessing them and sending data through them or sending Erlang message to them, closing them etc.  

* Every process calls `handle_call` function of your callback module for call requests, calls `handle_cast` function for cast requests, calls `handle_event` function for incoming events, calls `terminate` function for termination, calls `timeout` function for timeouts, calls `srtimeout` function for socket-receive-timeouts, etc. Also you don't need to handle [system messages](http://erlang.org/doc/design_principles/spec_proc.html#msg). 

* Acceptors and Connectors have been written as `Special Erlang process` and they are faster than `gen_server`, `gen_fsm`, etc.  

* Blocking and non-blocking sockets are supported with doing a few changes in your code.  

* SSL is supported too (you can define your own `sockerl_transporter` behavior for any protocol like SSL).  

* Clean and human-understandable error outputs.  

* Accepts standard OTP [sys` debug options](https://github.com/erlang/otp/blob/OTP-20.0/lib/stdlib/src/sys.erl#L46) for Acceptors and Connections for generating clean debug output.  

* Simple API for controlling crash of connection processes.  

All features not listed here.  