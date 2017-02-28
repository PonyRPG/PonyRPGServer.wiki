#Compiling#

##Dependencies##
- Lua 1.5 or LuaJIT 2.0.3
- Boost
- Gmp
- libxml2
- sqlite, mysql or postgresql

##Lua##
The server *requires* lua 5.1.X. This *should* be chosen automatically over other versions if it is installed, even if lua 5.2 or 5.3 also coexist on the system. The build will fail at both the compilation and link stages if a different version is selected.