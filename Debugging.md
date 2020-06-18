There are plenty of debugging hocks in the sketch

They look like this

`log_i("New block arrived; Value count: %d, serial %d", block.kvCount, block.serial);`

* log_i for level "info"
* log_e for level "error"
* log_w for level"warn"
* log_d for level "debug"

You can set the level of printed information in the Arduino IDE in

`Tools-> "Core debug Level"`

after setting the level you have to compile and flash the firmware again. 

You will see the messages coming on the console.