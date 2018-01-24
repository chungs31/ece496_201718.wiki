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
* All members present

* SqueezeNet - 50x fewer parameters but matches AlexNet accuracy - wow it actually worked
* Pre-decode stuff from the desktop, and then send it to the FPGA and compare, see if that works

* start with 2 multipliers, then an adder tree,
* keep adding multipliers (just do the dot product)

# Fifth Capstone Meeting, October 25 
All members present, day before Final Proposal is due

Regarding splitting of tasks for accelerator implementation:
* Would start by building the simplest thing: one term serial powers of 2 
* Then try to expand into a bit parallel accelerator (mult and addition)
* Then bit-pragmatic 

There's a bunch of things within bit-pragmatic that are involved implementations by themselves, such as dealing with positive and negative numbers, the two-stage sifters. Stripes: don't have to deal with this, it's just precision

1. One term (powers of two)
2. Add more terms
3. Lots of units horizontally, then vertically
4. Sync

Add that with the given hardware platform, might not be able to achieve our functional requirements but may be able to extrapolate our findings.

Tip: Start with stripes first and then bit-pragmatic.

# Sixth Capstone Meeting, November 8th
Hopefully by the December review, we have something to show
Meeting again 22nd 

# Seventh Capstone Meeting, November 30th
Re-run benchmark on a desktop/laptop
Have to come up with the driver code for Caffe to send and receive from FPGA
Have to write HLS code for general dimension MM

Have CPU take the activation and weights to the FPGA

For future:
- Start looking at fixed point
- Have the accelerator grab data on its own
- Trying to use on-chip memory

# Eighth Capstone Meeting, January 10

CPU: doesn't know what an mm is
With an accelerator you have larger primitives, and then reduction

May want to do dot product and addition rather than GEMM

Within a week or two, have a better idea of what we're talking about and get more work done 
And then talk about what's feasible for the rest

We bought a RPI to compete against the thing

# Ninth Capstone Meeting, January 24
filters are static - should not have to repeat loading/saving every time 
computation has reuse in filters, weights... know the access pattern
what is a nice way of exploiting reuse

next question: what's a better way of doing this
generally: might need to do tiling

programming language HiLide (use for graphics cards)
GPU programming: there is a scratch memory (not reactive, have to bring things there)  
this programming language figures out how to perform the tiling  
or rather, assists ability to check other tiling schemes quickly. Don't have to keep rewriting code when changing tiling scheme  

expect a different meeting time  
Send an email next Tuesday to verify meeting time  
