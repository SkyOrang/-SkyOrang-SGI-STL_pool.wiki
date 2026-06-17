如果想像C一样，malloc()空间的字节数由程序员自己决定的话则可以借助pool_ptr<char,Array>达到这样的效果：

#include"pool.h"

int main()

{

    //（1）申请内存

    xzh::pool_ptr<A，Array> ptr=xzh::PoolMalloc(ADataType(char),4); //这样申请空间,char一个字节，要多少字节数量就写多少

    int* pr=(int*)(ptr.GetPtr());//获取原生的指针

    *pr=2;//赋值

    //（3）释放内存

     xzh::PoolFree(ptr); //释放空间,
    
    return 0;

}