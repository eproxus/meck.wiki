#### **Library module name 'foo' does not match calling module 'foo_meck_original'?**
See [#59](https://github.com/eproxus/meck/issues/59). Are you mocking a [NIF](http://www.erlang.org/doc/tutorial/nif.html)? This error message comes from [erlang:load_nif/2](http://www.erlang.org/doc/man/erlang.html#load_nif-2). A simple workaround is to rewrite
```
foo() ->
    some_nif:some_func().
```
as
```
foo() -> 
    ?MODULE:some_nif_some_func().

some_nif_some_func() ->
    some_nif:some_func().
```
Note the `?MODULE:` above...

---

#### **I've mocked a helper function, yet when another function calls it, it's not mocked!!**
See [#120](https://github.com/eproxus/meck/issues/120). The Erlang compiler generates a local function jump when compiling local functions. You must fully qualify the function call. For example, if you wish to mock `bar`, Rewrite
```
foo() -> 
    bar().
```
as
```
foo() -> 
    ?MODULE:bar().
```

---

#### **Passthrough is not working.**
See [#14](https://github.com/eproxus/meck/issues/14). Your module must be compiled with `+debug_info`.