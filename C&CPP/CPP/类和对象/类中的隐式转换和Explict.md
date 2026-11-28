```CPP
#include <iostream>
#include <string>

class Entity
{
private:
	int m_Age;
	std::string m_Name;
public:
	Entity(int age)
		: m_Age(age), m_Name("Unknown") {}
	Entity(const std::string& name)
		: m_Age(-1), m_Name(name) {}
};

void PrintAge(const Entity& e)
{
	;
}

int main()
{
	Entity e1(3);
	Entity e2("Jack");
	Entity e3 = 6;
	Entity e4 = std::string("123");
	PrintAge(3);
	PrintAge(std::string("123"));
}
```
在CPP中，编译器允许一次类型相关联的隐式转换。
## 代码解读
### e3和e4
编译器首先看`e3`右边是`int`类型，左边是`Entity`类型，他们不匹配。编译器尝试转换，他找到了`Entity(int age)`来帮助他转换类型，这被称为**隐式转换构造**。
- 对于`e3`，发生了隐式转换构造，相当于`Entity e3 = Entity(6);` 。数值`6`隐式转成`Entity`，再用来初始化`e3`；
- 要是`e4`不强制类型转换为`string`的话，会因为发生了两次隐式类型转换而无法正常编译。
### PrintAge函数
这个函数要求传入一个Entity类型的const引用，但是我们传入的是`3`或`std::string("123")`。类型不匹配的情况下依旧发生了**隐式转换构造**，这样就可以正常传入了。
## Explict
这个关键字介绍在[[../关键字/Explicit|Explicit]]，他用于构造函数前。当我们添加此关键字时，必须要显式构造对象，不可以隐式构造例如`e3`、`e4`以及函数中的两种传入。