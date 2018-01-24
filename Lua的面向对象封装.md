[Lua的OOD封装](http://blog.csdn.net/evilswords/article/details/6760483)

- 同python不同, LUA并没那么庞大也没提供众多的功能库,适合做相对对立的系统而非整个应用
- LUA官方版本只包括一个精简的核心和最基本的库
- 体积小、启动速度快,从而适合嵌入在别的程序里同时也方便移植
- 5.0版本以前的LUA对面向对象支持不多,这个始于1993年的产物核心思想是用**虚拟栈**作为与**宿主语言**（C/C++）交互的手段，所以主流的封装方式还是以**注册函数**为主
- 但能直接对对象操作一直作为高级语言的一个特征，所以不少lua的第三方库以对象化封装作为扩充lua的封装方式，代表性的是：
  - LuaPlus
  - LuaBind
  - toLua++
  - LuaTinker
- 其中我觉得最能体现lua 精简精髓的应该是luatinker，原因无他，就一个.h和cpp文件。 不像其他的有借助boost这种庞大的库来实现一个对原本袖珍的lua库进行扩展的

- 从下面列举的一一对应来看看lua是如何一步步向C++的类迈进的：
- C++  => LUA
- Class => Table
- this => lightuserdata
- Member data  => metatable 
- Member function => metatable
- Virtual Member function  => metatable



