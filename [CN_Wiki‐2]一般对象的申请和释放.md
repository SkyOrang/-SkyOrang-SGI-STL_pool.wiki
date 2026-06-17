该场景所使用的类：
pool_ptr或pool_ptr<T,Normal>

该场景可以使用的函数：

PoolNew

PoolMalloc

PoolDelete

PoolFree

该场景所使用的宏：

DataType

1.基本示例

    #include"pool.h"

    int main()

    {

      //（1）申请内存

      xzh::pool_ptr<int> ptr=xzh::PoolNew(DataType(int)); //相当于 int* ptr= new int;

      // xzh::pool_ptr<int> ptr=xzh::PoolMalloc(DataType(int)); //如果不需要初始化可以这样,相当于 int* ptr=(int*)malloc(sizeof(int));

      //（2）赋值

      *ptr=2;//直接用内存池指针解引用赋值

      int* pr=ptr.GetPtr();//获取原生的指针

      *pr=2;//间接赋值

      //（3）释放内存

       xzh::PoolDelete(ptr);//用内存池指针作为参数释放相应内存,相当于delete ptr;

       //xzh::PoolFree(ptr); //如果不需要调用析构函数可以这样,相当于 free(ptr);

    
      return 0;

    }