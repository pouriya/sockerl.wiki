# Download

##### Git
```sh
~ $ git clone --branch 17.7.3 https://github.com/Pouriya-Jahanbakhsh/sockerl.git
```


##### Rebar3
Put this in `deps` in `rebar.config`:
```erlang
{sockerl, "17.7.3"}
```


##### Rebar
Put this in `deps` in `rebar.config`:  
```erlang
{sockerl, ".*", {git, "https://github.com/Pouriya-Jahanbakhsh/sockerl.git", {tag, "17.7.3"}}}
```

##### Mix
Put this in deps in `mix.exs`:  
```erlang
{:sockerl, "~> 17.7.3"}
```