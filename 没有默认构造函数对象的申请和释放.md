该场景所使用的类：

pool_ptr<T，Special>

该场景可以使用的函数：

PoolMalloc

PoolFree

该场景所使用的宏：

SDataType

1.基本示例

#include"pool.h"

//没有默认构造函数的结构体

struct A

{

    A(int a)

    {

        _a=a;

    }

    int _a;

}

int main()

{

    //（1）申请内存

    xzh::pool_ptr<A，Special> ptr=xzh::PoolMalloc(SDataType(int)); //需要这样申请空间,相当于A* ptr=(A*)malloc(sizeof(A))

    //（2）赋值

    ptr->_a=2;//直接用内存池指针访问成员赋值

    A* pr=ptr.GetPtr();//获取原生的指针

    pr->_a=2;//间接赋值

    //new (pr) A(2); //或者显示调用构造函数初始化

    //（3）释放内存

     xzh::PoolFree(ptr); //释放空间,相当于free(ptr);
    
    return 0;

}
