## Running minicap

You can then use the included [run.sh](run.sh) script to run the right binary on your device. If you have multiple devices connected, set `ANDROID_SERIAL` before running the script.

To run manually, you have to first figure out which ABI your device supports:

```bash
ABI=$(adb shell getprop ro.product.cpu.abi | tr -d '\r')
```
```powershell
# For powershell
$ABI=(adb shell getprop ro.product.cpu.abi) -replace '\r'
```

_Note that as Android shell always ends lines with CRLF, you'll have to remove the CR like above or the rest of the commands will not work properly._

_Also note that if you've got multiple devices connected, setting `$ANDROID_SERIAL` will make things quite a bit easier as you won't have to specify the `-s <serial>` option every time._

Now, push the appropriate binary to the device:

```bash
adb push libs/$ABI/minitouch /data/local/tmp/
```

Note that for SDK <16, you will have to use the `minitouch-nopie` executable which comes without [PIE](http://en.wikipedia.org/wiki/Position-independent_code#Position-independent_executables) support. Check [run.sh](run.sh) for a scripting example.

At this point it might be useful to check the usage:

```bash
adb shell /data/local/tmp/minitouch -h
```
## Useage
### show help  
`minitouch -h`
### test minitouch via stdin  
`minitouch -i`


Then input to adb shell
```
d 0 10 10 50
c
u 0
c
```
Should tap on (10, 10) with 50 pressure using a single contact.
See [Examples](https://github.com/QZLin/minitouch/blob/master/README.md#examples)