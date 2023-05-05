# VLSI Design Cycle
![image](https://user-images.githubusercontent.com/126642704/235579494-31edef18-bbff-45a6-b490-eebd6840549e.png)

* Large number of devices
* Optimization requirements for high  performance	
* Time-to-market competition	
* Cost

## VLSI	Design	Cycle

1. System	specification	
 2. Functional	design	 
3. Logic design	 
4. Circuit design	
 5. Physical design	
 6. Design verification	 
7. Fabrication	
 8. Packaging,	testing,	and	debugging

## VLSI Design Flow
![flw chArt drawio (2)](https://user-images.githubusercontent.com/126642704/235839867-39735cd3-c5af-47b2-adb8-ec1f59cd1e57.png)

## System specification

* The system specification stage is critical for ensuring the success of the VLSI design project.
* It provides a clear understanding of the project requirements, and serves as a roadmap for the subsequent stages of the design flow.

## Functional specification
* Functional design is a crucial stage in the VLSI (Very Large Scale Integration) design flow, where the functional behavior of the integrated circuit 
  (IC) is defined in terms of a hardware description language (HDL) such as Verilog or VHDL.
* In this stage, the functionality of the system is decomposed into smaller functional blocks that can be described in the HDL.
 
## Logic design
* Logic design is a key stage in the VLSI (Very Large Scale Integration) design flow, where the behavior of the integrated circuit (IC) is translated into a network of logical gates and their interconnections.
* The logic design stage builds upon the functional design stage, where the functional behavior of the system is defined in terms of a hardware description language (HDL) such as Verilog or VHDL.

* The logic design stage is critical for ensuring that the integrated circuit correctly implements the desired functionality, while optimizing for performance, power consumption, and manufacturing process.
* It lays the foundation for the subsequent stages of the VLSI design flow, including physical design and verification.

## Logic verification
* Logic verification is a crucial stage in the VLSI (Very Large Scale Integration) design flow, where the logic design is rigorously tested to ensure that it correctly implements the desired functionality. 
* The goal of logic verification is to catch any errors or bugs in the design before the integrated circuit (IC) is fabricated, which can save significant time and cost.

## Circuit design
* Circuit design is a key stage in the VLSI (Very Large Scale Integration) design flow, where the logic design is translated into a physical layout of 
  interconnected transistors, resistors, capacitors, and other components. 
* The goal of the circuit design stage is to create a physical implementation of the logic design that meets the desired performance, power consumption, 
  and area requirements.

## Circuit verification
* Circuit verification is an essential stage in the VLSI (Very Large Scale Integration) design flow, where the physical implementation of the circuit is 
  rigorously tested to ensure that it meets the desired functionality, performance, and reliability requirements.
* The goal of circuit verification is to catch any errors or bugs in the design before the integrated circuit (IC) is fabricated, which can save 
  significant time and cost.

## Physical Design 
* Converts	a circuit description	 into	a geometric	description.	
     This	description	is	used	for	fabrication	of	the	chip.

* Basic	steps	in	the	physical	design	cycle:	 
1. Partitioning,	floorplanning 	and	placement	
 2. Routing	
 3. Static timing analysis
4. Signal	integrity	and	crosstalk	analysis	
 5. Physical	verification	and	signoff

1.**Partitioning,	floorplanning 	and	placement**

**Partitioning**: 
* The first step is to partition the chip into smaller blocks or cells, which can be more easily handled during the design process. 
* The partitioning is based on the functional blocks of the chip and their connectivity.

**Floorplanning**: 
* The floorplanning step involves defining the overall physical layout of the chip, including the placement of the cells, power and ground connections, and other components.
* The floorplan takes into account the chip size, the number of cells, and the routing of the interconnects.

**Placement**: 
* The cells are placed on the chip in accordance with the floorplan. 
* The placement is optimized to minimize wire length and signal delay, while ensuring that the chip meets the desired performance and power consumption 
 requirements.

2. **Routing**:
* Once the placement is complete, the routing of the interconnects between the cells is performed. 
* This involves determining the best paths for the wires, minimizing the number of vias and other routing obstacles, and ensuring that the design meets 
  timing and other constraints.

3. **Static timing analysis**
* After completing the placement and routing it needs to check whether the design meets timing constraints or not if not go back and change.

4. **Physical verification  and signoff**
* Physical verification signoff is the final stage in the physical verification process of VLSI (Very Large Scale Integration) design flow.
* It involves a thorough review of the physical verification results, followed by a formal approval of the design for manufacturing. 
* Physical verification signoff is a critical milestone in the design process as it ensures that the chip layout is ready for fabrication and meets the 
  foundry's manufacturing requirements.

## Various Design Styles 
* **Programmable	Logic	Devices**

 *Field	Programmable	Gate	Array	(FPGA)

  *Gate	Array	
* **Standard	Cell	(Semi-Custom	Design)**	
* **Full-Custom	Design**

## Which Design Style to Use? 
* Basically a	tradeoff among several design parameters.

 *Hardware	cost
	
 *Circuit	delay	
 
 *Time required




## Optimizing	on these parameters is often conflict

# Field	Programmable Gate Array	(FPGA)
## What	does	FPGA	offer?
* **User	/Field	Programmability**.	
  * Array	of	logic	cells	connected	via	routing channels.

*  **Different	types	of cells**:
* Special	I/O	cells.
	
* Logic cells	(Mainly lookup tables(LUT) with	associated	registers).

* **Interconnection	between cells**:
* Using SRAM based switches.	
* Static RAM means inside these there are  small memories from outside we can store some bit pattern in this memory zeros and ones.
* If we store a 0 some switch will be open If we store one some switch will be closed.
* In this way we can program an interconnection.

* **Using anti-fuse elements**
* Anti fuse is one time by passing a high current between two points so either we can blow out or we can connect a connection .
* Anti-fuse  means normally there is no connection so if a high current is flowing then material will be fusing will be melting and a connection will be 
  established.

## Ease of  Use
* **FPGA chips	are manufactured by a number of  vendors**
 * Xilinx, Altera,	Actel,	etc.	
* Products vary widely in capability.	
* **FPGA development boards and	CAD software available from many sellers**.	
* Allows rapid prototyping in the laboratory.

![image](https://user-images.githubusercontent.com/126642704/236113665-bf624e1e-acee-4339-983b-ee6e4ad25cbd.png)

## XC4000E Configurable Logic Block

![image](https://user-images.githubusercontent.com/126642704/236113844-2622a385-1024-4766-bcf1-413580d1c87e.png)

* It consists of 2 Look UP Tables of 4 inputs

## CLB Functionalities
* Two	4-input function generators	
  *Implemented using Lookup Tables using **16x1 RAM**

<img src="https://user-images.githubusercontent.com/126642704/236114620-cf08c217-c987-48c7-adec-3669c950c7a7.png" height="500" width="500">

* In **16*1 RAM** there are 16 words each containing 1 bit.
* So there will be 4 address lines and one data input or output.
* In memory locations there will be 16 locations
* By considering the 4 variable functions **A,B,C,D** based on the truth table there will be 16 columns.
* To realize some function f of 4 variables construct the truth table and fill up the memory location by output column of the truth table.
* By applying the input corresponding location will be selected and corresponding output will be generated.
* So just by modifying the memory we can implement any arbitrary function of 4 variables this is how the programmability comes into CLB’s.


* Can	also	implement	16x1	memory.
* Two	1-bit	registers	
* Each can be configured	as flip-flops or latch.
* Independent clock polarity.	
* Synchronous and	 asynchronous Set/Reset.  

## Look Up Tables(LUT) 

![image](https://user-images.githubusercontent.com/126642704/236116511-fc6724d7-fa71-43d7-a989-ad0c043937bf.png)


* Combinatorial Logic is stored in	**16x1 SRAM**	Look	Up Tables(LUTs) in	a **CLB**.
* Capacity is limited by number of inputs, not	complexity.
* Choose to use each function  generator as 4-input logic (LUT) or	as  high-speed	RAM. 

## LUT Mapping: Example
* A function:  **f= A’.B+B’.C.D**	
* **The mapping process**:
	 *  Create the	truth	table	of the	4-variable function.
	 *  Load the output column	into the SRAM corresponding to the LUT.
	 *  Apply the	function inputs to the LUT	inputs.
	 * Any	4-variable function	can be realized.
	 * Netlist to LUT mapping	is an	interesting design tradeoff. 
## Area-Delay Trade Off

![image](https://user-images.githubusercontent.com/126642704/236118806-e237d63a-1657-497a-b5b2-161044947571.png)

* **map the given netlist to look up table** 
* **Possibility 1**

![image](https://user-images.githubusercontent.com/126642704/236119171-365c27be-bd91-46c7-9593-547f398fb16d.png)


* Maximum up to 4 inputs and one output can be mapped to the LUT.
* There are 3 LUT with delay 2.

* **Possibility 2**

![image](https://user-images.githubusercontent.com/126642704/236380600-eab3fc6c-abd8-4216-bc1b-90fd70195d5d.png)

* In this we have a 4 LUT with delay 3.
* This is a bad way of mapping .






## XC4000X I/O  Block	Diagram 

![image](https://user-images.githubusercontent.com/126642704/236119743-b3db5a5a-2394-4797-bed0-8181a37cb04f.png)

## Xilinx	FPGA	Routing

![image](https://user-images.githubusercontent.com/126642704/236119925-4c9fe960-4a10-4fd1-9ffb-157d821e4120.png)
* There are switch matrices with a finite number of wires that are connected and the switch matrix is also programmable.
* CLB’s are connected to the wire

## FPGA	Design Flow
* **Design Entry**	
	 * In	schematic,	VHDL,	or	Verilog.	
	
* **Implementation**	
 * Placement 	&	Routing
	* If we have a good placement routing will be easy  if  a placement is not good routing will fail.
 * **Bitstream	generation**
* Is a programming so whatever you  want to program ultimately it is generated in the form of stream of bits 
		
 * Analyze	timing, view	layout,	simulation,	etc.













	


 









