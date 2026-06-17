The classes used in this scenario: pool_ptr or pool_ptr<T,Normal> 

Functions that can be used in this scenario: 

PoolNew

PoolMalloc

PoolDelete

PoolFree

The macro used in this scene: 

DataType

1.Basic Example 

    #include"pool.h"

    int main()

    {

      // (1) Request memory 

      xzh::pool_ptr<int> ptr=xzh::PoolNew(DataType(int)); // This is equivalent to int* ptr = new int; 

      // xzh::pool_ptr<int> ptr=xzh::PoolMalloc(DataType(int)); // If initialization is not required, it can be done like this: It is equivalent to int* ptr = (int*)malloc(sizeof(int)); 

      // (2) Assignment 

      *ptr=2; // Directly dereference and assign using the memory pool pointer 

      int* pr=ptr.GetPtr(); // Obtain the native pointer 

      *pr=2; // Indirect Assignment 

      // (3) Release memory 

      xzh::PoolDelete(ptr); // Release the corresponding memory using the memory pool pointer as a parameter, which is equivalent to deleting the pointer; 

      //xzh::PoolFree(ptr); // If the destructor function is not needed to be called, it can be done like this, which is equivalent to "free(ptr)"; 

      return 0;

    }