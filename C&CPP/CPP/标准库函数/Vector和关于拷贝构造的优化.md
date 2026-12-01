```CPP
#include <iostream>
#include <vector>

class Vertex
{
private:
	int m_x, m_y, m_z;
public: 
	Vertex(int x, int y, int z)
		: m_x(x), m_y(y), m_z(z) {}
	Vertex(const Vertex& vertex)
		: m_x(vertex.m_x), m_y(vertex.m_y), m_z(vertex.m_z)
	{
		std::cout << "Copied!\n";
	}
	friend std::ostream& operator<<(std::ostream& stream, const Vertex& other);
};

std::ostream& operator<<(std::ostream& stream, const Vertex& other)
{
	std::cout << other.m_x << " " << other.m_y << " " << other.m_z << "\n";
	return stream;
}
```
我们有以上的类定义和输出流重载。
## 这样的动态数组
```CPP
int main()
{
	std::vector<Vertex> vertices;
	vertices.push_back({1, 3, 7});
	vertices.push_back({12, 4, 9});
	vertices.push_back({7, 5, 9});
	for (Vertex& v : vertices)
	{
		std::cout << v;
	}
}
```
假如说我们的主函数是这样的，那么我们会得到六次`Copied`的输出提示。这六次是怎么产生的呢？
### 六次复制
首先我们的`Vertex`对象创建在主函数中，然后要被复制到`vertices`中，共计创建三次，对应三次`Copied`。那么剩下的三次呢？那是因为`vertices`的默认容量是`1`，每次加入新的元素的时候，容量会加一，然后他将搬去新的内存，将老的东西全都拷贝构造过来，那么对应的三行中有`0+1+2=3`次拷贝构造，这样的话六次`Copied`就齐了。
## 针对此的优化
我们发现了如下的基本问题：
- 容量不足，要频繁移动构造
- 先在主函数中创建，再拷贝构造
针对这两点，我们有对应的解决方案：
- 用`vertices.reserve(3);`提前预留容量3
- 用`vertices.emplace_back(1, 2, 3);`直接在对应内存上构造，避免拷贝构造
以下是完整的主函数代码：
```CPP
int main()
{
	std::vector<Vertex> vertices;
	vertices.reserve(3);
	vertices.emplace_back(1, 2, 3);
	vertices.emplace_back(12, 4, 9);
	vertices.emplace_back(7, 5, 9);
	for (Vertex& v : vertices)
	{
		std::cout << v;
	}
}
```