Welcome to the PythonQt wiki!

For compile on Mac OS X - Yosemite using clang-64, need:
in Qt files,change all error "protected XXX" related member to "public" as following:
```
//Add "public" by openthings. This got error by PythonQt,change to public member.
public:
    enum Extension {
        UserExtension = 0x80000000
    };
```
Using QT Creator 5.4 on Yosemite 10.10, compile/run examples success!
But, cmake still problems.

Please reference: http://my.oschina.net/u/2306127/blog/371605