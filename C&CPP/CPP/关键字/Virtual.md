Virtual关键字引出了两个概念：虚函数和接口（纯虚函数）。
## 虚函数
虚函数是指这个函数在子类中可以被重写，以实现新的功能。当然也可以不重写，那么就是继承父类的函数了。
```CPP
#include <iostream>

class Entity
{
public:
	virtual void Print()
	{
		std::cout << "Entity!\n";
	}
};

class Player : public Entity
{ 
	void Print() override
	{
		std::cout << "Player!\n";
	}
};

void Showcase(Entity& entity)
{
	entity.Print();
}
int main()
{
	Player player;
	Showcase(player);
}
```
## 接口（纯虚函数）
```CPP
#include <iostream>

class Printable
{
public:
	virtual std::string GetClassName() = 0;
};

class Entity : public Printable
{
public:
	std::string GetClassName() override
	{
		return "Entity";
	}

};

class Player : public Entity
{
	
};
class A : public Printable
{
	std::string GetClassName() override
	{
		return "A";
	}
};

void PrintClassName(Printable* obj)
{
	std::cout << obj->GetClassName() << std::endl;
}

int main()
{
	Entity* e = new Entity;
	Player* p = new Player;
	PrintClassName(e);
	PrintClassName(p);
	PrintClassName(new(A));
}
```
在CPP中，接口就是指代一个具有纯虚函数的类，他保证了子类中必须具有此函数（否则无法实例化）。我们的基类接口是Printable函数，他一定具有一个打印方法，在子类中强制override。
