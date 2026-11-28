## 常量指针和指针常量
```CPP
#include <iostream>
int main()
{
	int a = 3;
	const int *p1;
	p1 = &a;
	int* const p2 = &a;
}
```
- p1是常量（的）指针，const在\*左侧，修饰的是p1指向的内容不允许修改；
- p2是指针常量，const在\*右侧，修饰的是p2这个指针，不允许修改指针的指向；
- 同时CPP要求const对象在定义的时候必须要初始化
## 指针的传递
在这里我们要引入一个核心规则：
>const 只能往"更 const"的方向走

这个就是一种权限收紧的思想，只能越来越安全而非通过新的变量变相修改他。那么很简单，const的数据只能用const变量接受，而非const的数据可以被const和非const变量接受。而在引用中也是同一套的道理，const对象只能被const引用。