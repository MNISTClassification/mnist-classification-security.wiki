# Iteration 1

## Added smart pointers

# Iteration 2
## #1 Added bounds checking 

* added bounds checking to ensure that the array (input tensor) is the proper size. This ensures that when the array is copied into the input tensor there will not be a buffer overflow. 

[commit](https://github.com/MNISTClassification/MNIST/pull/4/commits/e2f326aedec50110995202197d71ec18c46fe6e3)

## #2 Added dynamic allocation or tensor_arena

* Dynamically allocated tenor_arena to avoid possible stack overflow, given the large size of the arena (20KB+).

* To avoid version conflict, added error handling if schema versions do not match that exits the program.

[commit](https://github.com/MNISTClassification/MNIST/pull/4/commits/f7ec257f983139782dea80bb127ab50696be828d)

## #3 Created organization

* Allows for access control (private and public members) to ensure security of data being stored in TensorFlow model (weights and biases). 
