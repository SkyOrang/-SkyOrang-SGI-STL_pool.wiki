The class used in this scene: 

pool_ptr<T, Array> 

Functions that can be used in this scenario: 

PoolNew

PoolMalloc

PoolDelete

PoolFree

The macro used in this scene: 

ADataType

1. Basic Example 

#include"pool.h"

int main()

{

    // (1) Request memory 

    xzh::pool_ptr<int,Array> ptr=xzh::PoolNew(ADataType(int),10); // This is equivalent to int* ptr = new int[10]; 

    // xzh::pool_ptr<int,Array> ptr=xzh::PoolMalloc(ADataType(int),10); // If initialization is not required, it can be done like this: It is equivalent to int* ptr = (int*)malloc(sizeof(int) * 10) 

    // (2) Assignment 

    *ptr=2; // Directly dereference and assign using the memory pool pointer 

    int* pr=ptr.GetPtr(); // Obtain the native pointer 

    pr[0]=2; // Indirect Assignment 

    // (3) Release memory 

    xzh::PoolDelete(ptr); // Use the memory pool pointer as the parameter to release the corresponding memory, which is equivalent to deleting the memory using "delete[]" operator. 

    //xzh::PoolFree(ptr); // If the destructor function is not needed to be called, it can be done like this, which is equivalent to "free(ptr)"; 

    return 0;

}