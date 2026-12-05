[![Build Status](https://github.com/pqrs-org/cpp-cf-run_loop_thread/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-cf-run_loop_thread/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-cf-run_loop_thread/blob/main/LICENSE.md)

# cpp-cf-run_loop_thread

`pqrs::cf::run_loop_thread` provides a thread for `CFRunLoop`.

## Requirements

cpp-cf-run_loop_thread depends the following classes.

- [pqrs::cf::cf_ptr](https://github.com/pqrs-org/cpp-cf-cf_ptr).
- [pqrs::gsl](https://github.com/pqrs-org/cpp-gsl).
- [pqrs::thread_wait](https://github.com/pqrs-org/cpp-thread_wait).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
