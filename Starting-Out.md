PonyRPGServer is a C++ project and requires compilation and configuration before it is able to run. The following is a guide for getting a development environment up and running.

#Dependencies#
Before doing anything else, ensure the following are installed and able to be found on the path:

- Lua 1.5 or LuaJIT 2.0.3
- Boost
- Gmp
- libxml2
- sqlite, mysql or postgresql

##Lua##
The server *requires* lua 5.1.X. This *should* be chosen automatically over other versions if it is installed, even if lua 5.2 or 5.3 also coexist on the system. The build will fail at both the compilation and link stages if a different version is selected.

#Compiling#

The PonyRPG Server uses CMake as the primary build system. By default cmake generates makefiles for performing a compilation from the command line, however it may build project files for some IDEs as well. 

##Compilation Parameters##
There are several options that need to be passed to cmake in order to configure the build. The following parameters are available with the provided defaults:

- `USE_MYSQL=OFF` -- Set to true if MySQL should be used as the backing database.
- `USE_SQLITE=OFF` -- Set to true if Sqlite should be used as the backing database.
- `USE_PGSQL=OFF` -- Set to true if PostgreSQL should be used as the backing database.
- `USE_LUAJIT=OFF` -- Set to true in order to use LuaJIT (the lua just-in-time compiler) instead of the standard lua implementation. LuaJIT is considerably faster than standard lua.
- `USE_DIAGNOSTIC=OFF` -- Set to true to enable server diagnostics.
- `USE_SKULLSYSTEM=ON` -- Set to true in order to enable the skull system.
- `USE_STATIC_LIBS=OFF` -- Set to true in order to statically link dependencies instead of using dynamic linking (*.dll, *.so).

##Building from the Command Line##
For a command line build, a directory `build` should be created inside the root of the repository. Inside of this directory, `cmake ..` should be run with the desired parameters. If successful, this wil generate a Makefile inside of the `build` directory and running `make` should compile the server. A successful compilation will place an executable `otserv` inside of `build/bin`.

After cmake is successfully run once, only `make` needs to be repeated in order to rebuild any changes. `cmake` only needs run in order to change the build configuration.

###Build Profiles###
CMake provides build profiles in order to easily change optimization levels and debugging information. Build profiles are changed in cmake with the `CMAKE_BUILD_TYPE` variable. The following profiles are available

- `Release`
- `Debug`
- `RelWithDebInfo`

If nothing is specified, it defaults to `Debug`.

###Compilation Example###
Assuming that the repository has been freshly checked out, the dependencies are installed and you are in the root directory, the following sequence of commands should start a build:
```bash
mkdir build
cd build
cmake -DUSE_SQLITE=On -DCMAKE_BUILD_TYPE=Debug ..
make
```

##Alternate Compilation Methods##

TODO: If someone ends up not using the command line, write your experience here.

#Configuration#
After compilation, there are a few things that must be done in order for the server to run.

##Create the Configuration File##

The server relies on a `config.lua` file for configuration and will refuse to start without it. A default `config.lua.dist` is provided in the root of the repository. The best strategy is to copy this config file into the `build/bin` directory after compilation and then edit *that* local copy to your own needs. Do not edit the default file for settings local to your environment.

##Build the Database##






