# First Capstone Meeting (Summer)
All members present.

* Can map existing design into FPGA
* Goal: build an accelerator that supports some framework “well” 
    - 1st. correctly
    - Expect some ramp up time on cards

* Have some boards (or buy new ones)
* FPGA accelerators on the cloud (Amazon)
    - Could be a good experience
    - Not guaranteed
    - No work done on FPGAs, but possibly Jason Anderson may have done something with FPGAs
* For the time being, pick a basic network: 
    - Lenet
    - Alexnet
    - Squeezenet
* Pick a design that works for all networks
* Build a simple accelerator (one layer, with ALUs, get the output on the computer)
    - Load it to SRAM
    - Get the accelerator to load it
    - Save it to SRAM

In regards to the papers:
* Stripes-less complex
* Bit-pragmatic is the most complex one

Do not dismiss the application. Set the goal; implementations, provide candidates but we will revisit this again later in this term

# Second Meeting, September 20
All members present.
* machine leraning accelerator as a baseline
* start looking at optimized ones
* fully-connected and convolutional layers

* multipliers and an adder tree (that's what we are trying to achieve) and an accumulator
* can try to build this and then see how it behaves -- sanity check and to make sure this works well

* option 2: take somemthing that is advanced and then map that
* LOOM - can try this
* for fpgas; this bit serial stuff can be great/horrible
* fpga has a lot of DSPs, but this might not be good with bit serial too...
* DaDianNao - fully connected layers and convolutional layers - multiple filters. 16 activations being broadcasted on the units each one has a different filter. convolution layers will have more than one filter. 256 of those underneath 

* FCL every input activation is used (exactly once ) for every output activation
* How much can we fit on chip? i.e. what is chip memory 
* LOOM goes for off chip (HBM)

LeNet - this should fit on chip (3 bit of precision) : can try this
more interested in the fundamentals: the tradeoffs
With something like LOOM, not so obvious what is good or bad
Depends on what the project is -- what is our scope? 
Do we want to make an FPGA accelerator (practical)? 
Do ASIC nn accelerator designs map well to FPGA (not immediately practical, but room for publication)?

# Third Capstone Meeting, October 4

* Design the improvement and compare to the baseline of a different architecture (which?)
* Ideally prove that our implementation is faster 
* Research option: compare baseline design against the improvement that is in the papers

* **Goal:** mapping a design to FPGA and iteratively improving the implementation so that it either 
    a. beats the CPU of the zedboard 
    b. comparable (other) mobile ARM chip (Samsung Exynos) in primarily, performance, and secondarily efficiency

* How about LeNet first -- and then check other networks such as SqueezeNet. Newer ones seem to focus on depth rather than size (envelope calculation? based on number of cycles. CPU is 1 GHz, FPGA is 30-50 MHz.)
* But CPU has a lot of overhead. We have overhead from memory accesses
* Parallelism is our friend

Questions to ask
1. how do you feel about this
2. is it realistic to go against the CPU of a modern mobile chip (or even the CPU on the Zedboard)
3. would you recommend setting any technical requirements on chip area, power efficiency (pick an application (neural network) then do an envelope calculation of how much chip area it will take, then promise 50% of it).
**NOTE: might have power related issues **
_(in parallel, get NN working on CPU. For benchmarking reasons)_

aside: at the RELU layer, cut off all zeros
4. we are thinking of the following technical requirements:
    - supports generic neural networks
    - outperform the baseline design
    - regarding constraints, what are some you can suggest (currently have none)
5. confirm the schedule

# Fourth Capstone Meeting, October 18
All meetings present

SqueezeNet - 50x fewer parameters but matches AlexNet accuracy
Pretrained caffemodel, solver.prototxt all there
Pre-decode stuff from the desktop, and then send it to the FPGA and compare, see if that works

start with 2 multipliers, then an adder tree,
keep adding multipliers (just do the dot product)