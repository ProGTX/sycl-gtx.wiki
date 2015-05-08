**Target: Version 1.2, 2014-09-16**

# 1. Introduction

The chapters follow the specification for easy look-up.

Probably the most important thing to note is that sycl-gtx tries to implement the SYCL specification using only the C++11 standard library and OpenCL 1.2, without a special compiler. This exposes some inherent limitations, described here [TODO: provide link].

But the most important goal remains: **SYCL enables OpenCL kernels to be written inside C++ source files**.

The following chapters will use the tags !TODO, DONE and DIFF to illustrate those features that are not or only partially implemented, those that are fully implemented, and those that consciously differ from the specification, respectively. The !TODO tag uses an exclamation mark for better visibility.