## Debugging class loading issues

`Xlog:class+load=debug` prints every time a class is loaded, where it was loaded from, and what classloader actually loaded the class.

This doesn't store the output in any log files - instead you'll need to look at your launcher log (or IDE console)