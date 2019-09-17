## Welcome to the RLE wiki! 

RLE stands for Rogue-Like Engine, and it will be used for my game CyberPunkRL. The advantage of RLE for a developer is high levels of generalization in its algorithms, so that all sorts of games could theoretically be accommodated.

Some of the features of RLE:
 * An unique ECS system based on Lua scripts. There are no config files in RLE, only Lua code. This allows an ease 
   of use for rapid development

 * All data in RLE is stored in C++ containers. All reading and writing is done in C++. In fact, lua is simply a 
   vehicle for the C++ API.

 * RLE uses few dependencies. SDL2/SDL2_image, Lua 5.3 are main modules that are needed. LuaBridge, an open source 
   C++ binding, is included as a one-header-library.  
