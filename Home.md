Welcome to the MIPS_Archituctre- wiki!

This is final design of Computer architecture lab project at UofTehran
data-path width = 16 bits
pipeline stages = 5
number of registers = 12
instruction supported 12 +NOP

  
Project on Altera DE2 board with Altera Cyclone II FPGA 
![](https://github.com/zetem/MIPS_Archituctre-/blob/master/MIPS.JPG)
The files hierarchy is a follow:
* MIPS.v 
* 	datapath.v
* 		IF_stage.v
* 			instMem.v
* 			PC.v
* 			PCALU.v
* 		ID_stage.v
* 			Controller.v
* 		EX_stage.v
* 			Alu.v
* 		MEM_stage.v
* 			Cache.v
* 			SRAM_Controller.v
* 		WB_stage.v
* 		reg_file.v
* 		hazard_detection_unit.v
* 		Forwarding.v

Instructions that this architecture supports:
![](https://github.com/zetem/MIPS_Archituctre-/blob/master/inst.JPG)
