#### **Library module name 'foo' does not match calling module 'foo_meck_original'?**
See [#59](https://github.com/eproxus/meck/issues/59). Are you mocking a [NIF](http://www.erlang.org/doc/tutorial/nif.html)? This error message comes from [erlang:load_nif/2](http://www.erlang.org/doc/man/erlang.html#load_nif-2). A simple workaround is to rewrite
```erl
foo() ->
    some_nif:some_func().
```
as
```erl
foo() -> 
    ?MODULE:some_nif_some_func().

some_nif_some_func() ->
    some_nif:some_func().
```
Note the `?MODULE:` above.

---

#### **I've mocked a helper function, yet when another function calls it, it's not mocked!!**
See [#120](https://github.com/eproxus/meck/issues/120). The Erlang compiler generates a local function jump when compiling local functions. You must export the function and use a fully qualified function call, i.e. prefix it with the module name. For example, if you wish to mock `bar`, Rewrite
```erl
foo() -> 
    bar().
```
as
```erl
-export([bar/0]).

foo() -> 
    ?MODULE:bar().
```

---

#### **Passthrough is not working.**
See [#14](https://github.com/eproxus/meck/issues/14). Your module must be compiled with `debug_info`. Either add `+debug_info` as a flag to `erlc` or include the atom `debug_info` when calling the Erlang compiler. Rebar automatically adds `debug_info` when your application is compiled for testing.
