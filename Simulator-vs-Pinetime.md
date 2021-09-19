Some differences (to be completed):

* Simulator will ignore manifest; make sure to add your app in manifest
* `math.floor()` returns `x-1` for `x.0` in some cases, only on real device
* `quick_start(); set_window(...) ... do things ... set_window(...) ... do things ... quick_end()` will quietly fail on device. Make sure to do `set_window(...); quick_start(); ... do things ... quick_end(); set_window(...); quick_start(); ... do things ... quick_end();`