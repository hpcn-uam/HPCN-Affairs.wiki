If you can't load Chipscope on Ubuntu edit the bash files located in:

`/opt/Xilinx/1x.x/ISE_DS/ISE/bin/lin64/unwrapped/analyzer`

`/opt/Xilinx/1x.x/ISE_DS/ISE/bin/lin64/unwrapped/inserter`

(or equivalent Xilinx installation path).

## What to do?

The analyzer script uses bash syntax and features but has an incorrect line at start: #!/bin/sh instead of #!/bin/bash. To permanently solve this issue change the first line of the script to #!/bin/bash.


That's it. Thanks to someone on Internet.