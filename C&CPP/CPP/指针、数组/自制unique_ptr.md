我们通过栈的作用域生命周期来自制一个极其简单的unique_ptr，但是他并不包含unique_ptr的unique特性，我们并没有禁止他的拷贝构造。当这个包装成智能指针的对象离开他的作用域的时候，析构函数就会调用delete关键字来删除掉堆上分配的内存。
## 样例代码
```CPP
class uniquePtr
{
private:
	Entity* ptr;
public:
	uniquePtr(Entity* p)
		: ptr(p) {}
	~uniquePtr()
	{
		delete ptr;
	}
};

int main()
{
	{
		uniquePtr p = new Entity;
	}
	std::cin.get();
}
```
实际上这个是相当基本且简单的一个版本。