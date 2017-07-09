#### Features 
* In server, client and client pool implementation every connection has its own process and Sockerl provides useful and simple API for accessing them and sending data through them or sending Erlang message to them, closing them etc.  

* Every connection process calls `handle_call` function of your callback module for call requests (requests that have made using `gen_server:call/2-3` or `gen:call/3-4`), calls `handle_cast` function for cast requests (requests that have made using `gen_server:cast/2`), calls `handle_event` function for incoming events (messages in form of `{'$gen_event', Event}`), calls `terminate` function for termination, calls `timeout` function for timeouts, calls `srtimeout` function for socket-receive-timeouts and calls `handle_disconnect/2` for disconnecting. Good news is taht you don't need to handle [Erlang system messages](http://erlang.org/doc/design_principles/spec_proc.html#msg) too. 

* Acceptors and Connectors have been written as `Special Erlang process` and they are faster than `gen_server`, `gen_fsm`, etc.  

* Blocking and non-blocking sockets are supported with doing a few changes in your code.  

* SSL is supported too (you can define your own `sockerl_transporter` behavior for any protocol like SSL).  

* Connects to multiple address and has multiple connection to every address in client pools.  

* Clean and human-understandable error outputs.  

* Accepts standard OTP [sys debug options](https://github.com/erlang/otp/blob/OTP-20.0/lib/stdlib/src/sys.erl#L46) for Acceptors and Connections for generating clean debug output.  

* Simple API for controlling crash of connection processes.  

All features not listed here.  