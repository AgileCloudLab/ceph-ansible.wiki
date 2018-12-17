To use CEPH in C and C++ it is needed to use [librados](http://docs.ceph.com/docs/master/rados/api/librados-intro/). Here we describe the usage of librados which is not easy to grasp for the librados documentation. 

# Strins are not strings C++ 

Depending on the version of librados you have there will be to version of the method `write_full`, one that takes `const char*` as an input and one that takesd `std::string` as input. However, both reference the method with the character pointer as input. For this reason everything in librados are C strings and thus does not contain a `\0` termination. 

The above results in that when you read the result from a rados `bufferlist` you will need use `c_str()` function and the length of the original data, construct a C++ string like so: `auto res = std::string(bufferlist.c_str(), length)`.

  