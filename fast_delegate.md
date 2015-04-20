# Use libCppEvent

There's no doubt how important a event/delegate ("signal/slot" in Qt/libsigc++)
mechanism implementation is in a GUI toolkit. There're already many excellent
articles about fast delegate implementation in C++ on the web. For example:
* [Member Function Pointers and the Fastest Possible C++ Delegates](http://www.codeproject.com/Articles/7150/Member-Function-Pointers-and-the-Fastest-Possible) by Don Clugston
* [The Impossibly Fast C++ Delegates](http://www.codeproject.com/Articles/11015/The-Impossibly-Fast-C-Delegates) by by Sergey Ryazanov
* [Fast C++ Delegate: Boost.Function 'drop-in' replacement and multicast](http://www.codeproject.com/Articles/18389/Fast-C-Delegate-Boost-Function-drop-in-replacement) by JaeWook Choi

BlendInt use [libCppEvent](https://github.com/zhanggyb/libCppEvent) to provide
an object-oriented event/delegate framework.

The source code of libCppEvent in BlendInt:

| Folder        | Remark   |
| --------      | --------  |
| <Source Dir>/intern/blendint/include/cppevent     | Header |
| <Source Dir>/intern/blendint/source/cppevent       |   Source   |

So here is a simple quick guide.

## Tiny introduction of events

## Declaring Events

## Connecting Events

## Arguments

## Event Chaining

## Virtual Events
