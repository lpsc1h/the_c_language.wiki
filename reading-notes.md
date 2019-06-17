Welcome to the the_c_language wiki!
### stack and heap memories in C

    https://www.gribblelab.org/CBootCamp/7_Memory_Stack_vs_Heap.html

### 5.2 pointers and function arguments

**since C passes arguments to functions by value, there is no direct way for the called function to alter a variable in the calling function.** 

    /* this is the wrong code to swap two elements */
     swap(a,b);
     void main (int x, int y){
        int temp;
        temp = x;
        x = y;
        y = temp;
     }

    /* this is the correct code to swap two elements */
     swap(&a,&b);
     void main (int *x, int *y){
        int temp;
        temp = *x;
        *x = *y;
        *y = temp;
     }

the first way only swaps **copies of a and b** because of call by value that swap cannot affect the arguments a and b in the routine that called it. in the second way, the parameters are declared to be pointers and the called function is passed by the (copies of) variable address (but since these copies are still pointing to the real values *x, *y, so we can swap these two values in the memory).

note: so if we want to modify something in by calling a function, should we always use the pointers and by changing the values pointed by these pointers?

### 5.3 pointers and arrays
any operations that can be achieved by array subscripting can also be done with pointers. the pointer version will in general be faster.
**pointers are arrays, arrays are pointers (be careful, they are actually different things)**

    int a[10]; // define an array with size of 10
    int *pa;
    pa = &a[0]; // pa points to the element 0 of a, hence *(pa+1) is a[1]
    
**by definition, the value of a variable or expression of type array is the address of element zero of the array.** thus, pa and a have the identical values after the following assignment:

    pa = &a[0];
since the name of an array is synonym for the location of the initial element, the following also true:
    
    pa = a; // now a[i] = *(pa+i) = *(a+i);
    pa[i]=a[i] = *(pa+i)
in short: an array-and-index expression is equivalent to one written as a pointer and offset.

note: a pointer pa is a variable, so pa++ is legal; but the array name is not, so a++ is illegal.

when an array is passed to a function, what is passed is the location of the initial element. within the called function, this argument is a local variable and so an array name parameter is a pointer that contains an address.
    