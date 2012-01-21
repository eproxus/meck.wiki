# Build and Install
# Build

To build meck, simply type:

    ./rebar compile

Make sure meck works on your platform (requires the `eunit` application):

    ./rebar eunit

# Install

To use meck, add the `meck/ebin` directory to your Erlang load path:

    Eshell V5.7.5  (abort with ^G)
    1> code:add_patha("/path/to/meck/ebin").
    true

It is also possible to add this call to your `.erlang` file in your home directory.

To properly install meck, put it in your project directory where Erlang applications are located and make sure that the load path to the `meck/ebin` folder is set up correctly.