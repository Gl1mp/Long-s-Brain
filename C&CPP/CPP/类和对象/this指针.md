```CPP
#include <iostream>

class Entity;
void PrintFun(Entity* p);

class Entity
{
private:
	int x, y;
public:
	Entity(int x, int y)
	{
		// Entity* p = this;
		this->x = x;
		this->y = y;
		PrintFun(this);
	}
	int GetX() const
	{
		// const Entity* p = this;
		return x;
	}
	int GetY() const
	{
		return y;
	}
};

void PrintFun(Entity* p)
{
	std::cout << "X:" << p->GetX() << "\n" << "Y:" << p->GetY();
}

int main()
{
	Entity e(2, 3);
}
```
我们还是以一段示例代码引入。
## 不同类型的this
- 在`普通成员方法`中，`this`指针的类型是`Entity*`，也就是这个对象的普通指针；
- 而在`const方法`中，`this`指针的类型是`const Entity*`，也就是说这是一个常量指针，无法修改他指向的对象的内容。
如果我们想要在类内部调用以自身对象为参数的外部函数，那么也可以用到`this`指针。