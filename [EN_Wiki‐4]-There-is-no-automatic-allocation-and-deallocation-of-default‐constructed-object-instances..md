The class used in this scene: 

pool_ptr<T, Special> 

Functions that can be used in this scenario: 

PoolMalloc

PoolFree

The macro used in this scene: 

SDataType

1. Basic Example 

#include"pool.h"

// A structure without a default constructor 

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

    // (1) Request memory 

    xzh::pool_ptr<A, Special> ptr = xzh::PoolMalloc(SDataType(int)); // This is how to allocate space, it's equivalent to A* ptr = (A*)malloc(sizeof(A)) 

    // (2) Assignment 

    ptr->_a=2; // Directly access and assign values to members using the memory pool pointer 

    A* pr=ptr.GetPtr(); // Obtain the native pointer 

    pr->_a=2; // Indirect Assignment 

    //new (pr) A(2); // Or display the call to the constructor for initialization 

    // (3) Release memory 

    xzh::PoolFree(ptr); // Release space, which is equivalent to "free(ptr)"; 

    return 0;

}