# AXI Convolution Engine
This repository is for verifying integer only convolution for ResNet18 after quantization. The hardware and software parts are verified on ultra96v2.
Some of the codes are modified from [This repo](https://github.com/alexforencich/verilog-axi?tab=readme-ov-file).
## Convolution Engine detail
<img width="837" height="273" alt="image" src="https://github.com/user-attachments/assets/e7b56e97-d8f7-4258-a5cc-0b70b8f279dd" />\
The engine is for some specific layers in ResNet18, but the dimension could be adjust easily\
<img width="303" height="293" alt="image" src="https://github.com/user-attachments/assets/9b54d1d7-278a-4ffe-b21d-1879d91eeacd" />\
Convolution engine unit
## System Diagram
<img width="428" height="226" alt="image" src="https://github.com/user-attachments/assets/98c816a9-6ace-4646-8f3b-ac5e2d1f6ea0" />\
FPGA System Diagram
 
<img width="372" height="327" alt="image" src="https://github.com/user-attachments/assets/8a71602d-0d94-49fe-bf88-1850ff7e3b3c" />\
The convolution engine is wrapped as memory interface and bridged to the AXI interface
## Proposed connection architecture to avoid data transfer overhead
<img width="522" height="324" alt="image" src="https://github.com/user-attachments/assets/9a985ae8-27ad-45a5-970e-747399f342e7" />
<img width="384" height="327" alt="image" src="https://github.com/user-attachments/assets/70180bca-1b7d-4190-9a3f-858961f02111" />

The current implementation takes longer time when loading data from a new layer, supposedly due to the large weight memory loading time. 
To address with the issue, we propose the architecture above to utilize the DDR memory.
This part is not implemented yet.
