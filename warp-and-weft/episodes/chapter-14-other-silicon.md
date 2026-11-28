# Chapter Fourteen -- Other Silicon

*Warp and Weft -- An Audio Course in GPU Programming*

## Another Maker's Names

Good day, sir.

I left you with a question. Nearly everything I have told you has borne one maker's names: the warp, the thread block, the tensor core, NVLink. Suppose that tomorrow the device is another maker's. Which of what you have learned goes with you, and which stays behind?

The answer depends on how far you travel, and I shall take you to four places, each further than the last. At the first, AMD's, the machine is the same machine, and the first thing to change is a number. At the second, Apple's, the model is the same and every number becomes a question you put to the device. At the third, Google's, the machine is of another kind, and a compiler stands where you stood. And at the fourth, the machines built for decoding alone, there is nothing left for a programmer to write.

Through all four one thing travels, and it is our second chapter. Ask for the two numbers, and ask where the bytes are.

One rule governs the whole of today. Every figure of a machine's that I give is its maker's own, as its page stood this autumn of two thousand and twenty-six, for a product I name or describe; where I divide one figure by another, the division is mine. And I shall not once set one maker's figure beside another's to say which is the faster. No maker has printed such a comparison, with its arrangement, on any page I have read. The comparisons that are printed are advertisements.

## Part One -- The Same Machine, Renamed

AMD makes devices of the kind we have studied. Its software for them is called ROCm, which its own page describes as "the AMD open software stack for GPU-accelerated computing", and the language in which kernels are written is called HIP, said as the word hip. AMD describes HIP as "an interface closely aligned with NVIDIA CUDA", and closely is no exaggeration. A kernel is called a kernel. It is launched over a grid of thread blocks. Shared memory is declared by the same keyword, and the barrier is spelled as ours was. There are streams, and work is enqueued on them. Coalescing is there by its name, and occupancy, and the warp scheduler, and bank conflicts in shared memory. AMD's own table sets sixteen of CUDA's names beside their counterparts, and every one is the same name with the word hip where the word CUDA stood.

So I must correct my own question. I supposed that the names stay behind. At AMD, by design, most of them do not.

What AMD has of its own is names for the hardware underneath, and for most of them its documentation gives the name beside ours. A warp, its page says, is the word in HIP; in the terms of AMD's own instruction set the same group of threads is a **wavefront**. A thread block is a **work-group**, a word AMD credits to another standard, called Open C L. The unit the device is made of is a **compute unit**: our streaming multiprocessor, by my pairing. And of the thread block's scratch memory the page says, in so many words: "Shared memory corresponds to the Local Data Share". The **local data share** is a fast memory on the chip, inside each compute unit.

Now for what does stay behind, and it is a number. How many threads to a warp? Thirty-two, I told you in our first chapter, and I built on it in our third and our fifth. On the architecture AMD builds for high-performance computing and machine learning, which it calls C D N A, a warp is sixty-four threads. On the one it builds for graphics, thirty-two. AMD's advice is to assume neither; and it says what the assumption costs. Code that assumes thirty-two will run where the warps are sixty-four, but, in AMD's words, "it only utilizes half of the compute resources".

Thirty-two was never a law of the device, sir. It was one maker's choice.

The tensor cores have a counterpart too. AMD calls them **matrix cores**, and formally M F M A units, the letters standing for matrix fused multiply-add. Like ours they take a small tile of a matrix whole, in one instruction. But the way in is different. AMD's page: "HIP does not support warp matrix types or functions." The warp matrix functions of our seventh chapter are not there. AMD offers a separate library for its matrix cores, and compiler intrinsics beneath it.

And here is what I most wanted you to hear. AMD's documentation has a page on performance, and that page teaches the roofline. By that name; with a ridge point; with kernels memory bound to the left of it and compute bound to the right; and with saxpy and the matrix multiplication for its examples. One clause of it might have been lifted from this course: "modern GPUs deliver far more arithmetic throughput than memory bandwidth". It names a third limit beside the two, the host's scheduling and the overhead of launching kernels, which was our fourth chapter. It names the trade of our ninth, gradient checkpointing in training: fewer bytes stored, more work done again. And AMD's library for neural networks fuses its operations, it says, for the sake of memory bandwidth and of launch overheads: our sixth chapter and our fourth.

And AMD prints the two numbers. For the card it calls the M I three hundred X, its documentation gives a theoretical peak of one thousand three hundred and seven teraflops, in half precision on the matrix cores; and a theoretical peak memory bandwidth, aggregated over the card, of five point three terabytes a second. Divide the one by the other, as our second chapter taught, and by my division that card's ridge point is about two hundred and fifty operations per byte. Saxpy sits far to its left; and a large multiplication, tiled as our seventh chapter tiled it, can be brought to its right.

And NVLink? AMD's cards are joined by links it calls Infinity Fabric. I have read no rate for them.

Nothing in the method needed to know whose card it was. Ask for the two numbers, and ask where the bytes are.

## Part Two -- Every Number a Question

Apple's devices are programmed through a framework called Metal, in the Metal Shading Language, which Apple describes as a variant of C plus plus. Code that runs on the device is there called a shader, the word being an inheritance from graphics; the kind we care about is a **compute function**, which Apple's page says is "also known as a compute kernel".

The shape of it you know. The kernel is the body of a loop with the loop taken away. Its threads form a grid. The grid is cut into groups, and Apple's word for a thread block is a **threadgroup**, one word, whose threads, Apple says, "share a common block of memory". That memory, our shared memory, is **threadgroup memory**.

And then another page of Apple's does the work of this chapter in a single sentence. The threads of a threadgroup, it says, are organized into single-instruction, multiple-data groups, **SIMD groups** for short, "also known as warps or wavefronts". Three makers' names in one line of one maker's documentation. Mark one word of it. Apple says data where our third chapter said thread, and where I kept that phrase for the host's vector instructions. I give Apple's as Apple has it. Divergence is there too, with its bill: let one thread of such a group take another path, and "all threads in that group execute both branches".

So what stays behind at Apple? First the number again, and more instructively than before. The pages I read give no size for an SIMD group on any of Apple's processors; sixteen appears, and only as an example. The size is a property you read from the compiled kernel, called its thread execution width. The most threads a threadgroup may hold is another property. The limit on threadgroup memory is a third. Our third chapter's rule, blocks in multiples of thirty-two, becomes at Apple: make the threadgroup a multiple of the thread execution width, whatever that proves to be.

Each of those numbers I gave you as a fact is, at Apple, a question you put to the device.

Second, and this is the one place today where a part of the machine as I taught it, and not a number or a name, is simply absent. From our first chapter the host had its memory and the device had its own, and a good part of our fifth chapter was the price of crossing between them: pinned memory, the two copies, a bus that on the card we studied was some fifty times narrower than the path from the device's memory to its own arithmetic. Now Apple's page: "Apple GPUs have a unified memory model in which the CPU and the GPU share system memory." One memory. The host writes its numbers where the device will read them; and M L X, an array library from Apple's own researchers, says its operations run on either processor "without performing data copies".

Two phrases want guarding, because you own both in another sense. Unified memory, in our fifth chapter, was NVIDIA's arrangement: one address good on both sides, while the pages still live on one side or the other and move when they are touched. Apple's unified memory is one physical memory. The same two words, and opposite facts. And at Apple the words *shared memory* mean memory shared by host and device; what we have called shared memory is threadgroup memory.

Mark also what the missing copy does not give you. The host must still enqueue the work: Metal's commands are written into a buffer and committed to a queue, and run asynchronously, as on a stream. A kernel bound by the host, as in our fourth chapter, is no less possible there. And the two sides must keep their reads and writes in order, since nothing else now stands between them.

And the roof? I must be plain. For Apple's processors I have read neither of the two numbers on any page of Apple's, nor a word on coalescing, on occupancy, or on any unit like the tensor cores; and of training and inference, only that its libraries serve both. I looked in Metal's documentation and M L X's, and no further; so that is a statement about my reading, and not about Apple. By the roofline's own generality a kernel there has an intensity and the processor a ridge point. I cannot tell you where the ridge is.

## Part Three -- No Threads at All

Google's device is the **tensor processing unit**, the TPU, and it is a different kind of machine. Our first chapter was called two kinds of machine. Here is a third.

Google's documentation calls it "a matrix processor specialized for neural network workloads". At its heart is the counterpart of our tensor cores, the **matrix-multiply unit**, which Google shortens to M X U. Google's page says how it is built: "thousands of multiply-accumulators that are directly connected to each other to form a large physical matrix". That is called a **systolic array**. AMD's page uses the word of its own matrix cores, in miniature; here it is the whole unit, and on the newer chips two hundred and fifty-six multiply-accumulators on a side. The weights are loaded into it; the data follows; each product is handed to the next unit along. And Google adds the sentence that says what the design is for: "No memory access is required during the matrix multiplication process."

Our seventh chapter spent its length bringing a tile into fast memory once and using it many times. Here the tile is loaded into the array itself, and no memory is touched until the product is out.

One trap in the names. Google calls a whole processor core of the chip a TensorCore, in one word: it holds the matrix units, a vector unit and a scalar unit. That is not our tensor core. The counterpart of our tensor core is the matrix unit, and I shall say matrix unit.

Now, where are the threads? By one account there are none of our kind. The documentation of JAX, one of the two frameworks Google names for its newest chips, says it outright: "TPUs are sequential machines with a very wide vector register"; rather like a CPU, it adds. That is to say, one stream of instructions, each working on a great many numbers at once: the host's vector instructions of our third chapter, grown enormous. I find on Google's pages no warp, no thread block and no occupancy; and of branching, only the warning that much of it does not suit the machine. On my reading, our third chapter does not come with you at all.

And who writes the kernel? As a rule, nobody. Code for these machines, Google says, must be compiled, and the compiler is X L A, which you met in our twelfth chapter behind another framework, and whose letters, I can now tell you, stand for accelerated linear algebra. It takes the graph of operators the framework hands it, and it tiles each multiplication to fit the matrix unit. It is our twelfth chapter's division of labour carried to its end: you hand over not the thread but the kernel.

The price is the one our twelfth chapter named, enlarged. The compiler wants shapes that hold still. Google's page says flatly that "any model that has tensors with dynamic shapes isn't well suited to TPUs". Where a multiplication does not fill the matrix unit, the compiler pads it with zeros; and let a shape change, and JAX's page says it compiles again. Set that beside our tenth chapter, where sixty-four requests of sixty-four lengths were handed to one kernel and nobody was padded. That, on my reading, is the very thing this machine's documentation warns against. How Google's own serving copes with it, no page I have read says.

And here is our thesis, seen from the other side. Google lists what the machine does not suit: frequent branching; custom operations in the training loop. And it warns that a program "dominated by non-matrix operations" will make poor use of the matrix unit. On this machine the multiplication is not merely the solved part. It is the part the silicon was built for, and everything that is not multiplication is what the maker warns you about.

Yet a kernel can be written, and I should not let you think otherwise. JAX has a language for it, called Pallas. Its page says it is "for writing custom kernels for GPU and TPU". The part for the TPU, by its own account, is still experimental. I have read no such kernel and shall walk none. Two things are worth carrying, one from its pages and one from Google's. Pallas has a grid too, and the word has changed its meaning: its grid is as a rule walked, in its words, "sequentially", one block of data after another, and not by a crowd of threads. And beside the matrix unit there is a scratch memory on the chip, which Google calls vector memory: sixty-four mebibytes to each of a chip's two processor cores in the newest generation, and in Google's words "a high-speed scratchpad for custom kernels". It does shared memory's office, by my pairing, in a machine with no threads to share it.

And the roof? It comes with you entire. Google's pages speak of arithmetic intensity, of work that is compute bound or memory bound, of approaching the roofline. And Google prints both numbers in one table. For the generation it calls Ironwood, the table gives a peak of two thousand three hundred and seven teraflops to a chip in B F sixteen, and a memory bandwidth of some seven point four terabytes a second. By my division, a ridge point of a little over three hundred operations per byte. Do not set that beside AMD's, or beside the one I drew in our second chapter. Each is a peak from its own maker's sheet, and nobody has measured one against another. And between chips, the collectives of our last chapter keep their very names: all-gather, reduce-scatter, all-to-all.

## Part Four -- The Weights on the Chip

Last, the machines built for one thing, which is decoding.

Recall the bound from our second chapter. At decode, for one request, each new token must read every weight once. So a step cannot take less time than the reading: the bytes of the weights, over the memory bandwidth. Decode is memory bound.

A maker called Cerebras gives that bound as the reason for its machine, and nearly in our words: each word generated must pass through the whole model, and so, it says, "all its parameters must be moved from memory to computation". Its remedy is not to fetch the weights from a separate memory at all. Keep them in **static memory**, static RAM in the trade's speech, the fast kind of which caches are made, on the same silicon as the arithmetic. Cerebras builds a single chip the size of a wafer, carrying, by its page of two thousand and twenty-four, forty-four gigabytes of static memory. A maker called Groq, which names its machine a language processing unit, builds on the same principle, though its page speaks of data and never of weights: its processors, it says, "include both memory and compute on-chip".

See what that is, in our terms. It is no escape from the roof. The bound was the bytes of the weights over the bandwidth, and what these makers offer is more bandwidth: the slope of the roof is moved, and the roof remains. That reading is mine; no maker's page I have read draws a roofline for such a machine.

And see what it costs, by one maker's own figures. Static memory is fast, and it is not plentiful. The worked example on Cerebras's page is a model of a hundred and forty gigabytes; its wafer carries forty-four. The setting side by side is mine. What the page says in general is that models too large for a wafer are split: "we split them at layer boundaries", across several systems. That, by my pairing, is the pipeline parallelism I named last time and left. Capacity is the price of bandwidth.

Who writes the kernel? On Groq's account, nobody. Its page speaks of "a generic, model-independent compiler", and of data whose flow is "statically scheduled by the software during compilation". Set that against our third chapter's warp scheduler, choosing among the warps that are ready. Of Cerebras's machine I read nothing on the point. If Groq's account holds, nothing in our third chapter, or in the five that followed it, is yours to write.

Three cautions, and I have done. These pages are written to sell. Each prints a bandwidth for its static memory. Cerebras names the chip and Groq does not; neither says between what and what the bytes move, or under what arrangement. And each prints comparisons with other makers' devices, with no arrangement at all. I give you none of those figures.

Next, they speak of inference only. Nothing I read concerns training; so this last part, unlike the parts on AMD and Google, has one workload to show.

And the makers themselves move. Groq's page is of March, two thousand and twenty-five. A year later, an article of NVIDIA's own describes a machine bearing Groq's name as a part of NVIDIA's platform; how the one came to bear the other's name, no page I have read says. It calls decode there "a two-engine loop", and it says that in that loop the GPUs run attention, in its words, "over the accumulated" K V cache. Why the stored context stays with them, the pieces I read do not say, and I shall not guess.

## The Bill

What does a change of maker cost, in bytes moved and operations done?

At AMD, if you assumed thirty-two threads to a warp: half the arithmetic, by the maker's own sentence. At Apple, no copy across a bus: host and device share a memory, and what is left is to keep the two sides' reads and writes in order. At Google, padding wherever a shape does not fill the matrix unit, and a compilation done again wherever a shape changes. At the decode machines, capacity: weights that do not fit in static memory are split among systems, and then, by my reckoning, our last chapter's wire is in every step.

The chief points, for the last time.

What goes with you is our second chapter, whole. Ask for the two numbers, and ask where the bytes are. AMD teaches the roofline by name and prints both numbers. Google speaks its language and prints both numbers. Of the decode makers, Cerebras gives the bound as its reason for existing. Tiling goes with you, and fusion, and the collectives, and a unit for matrices fed a tile at a time; under other names, or under the same ones.

What stays behind is our third chapter, by degrees. At AMD the model is the same, and thirty-two becomes sixty-four; a warp there is also a wavefront, the multiprocessor a compute unit, shared memory the local data share, the tensor cores matrix cores. At Apple the model is the same, a thread block is a threadgroup and a warp an SIMD group, and every number is asked of the device. At Google there are no threads of our kind, and a compiler stands where you stood. At the decode machines there is no programmer's model at all.

And one thing I taught as fixed is not fixed: at Apple, host and device are one memory.

And the debt. I asked which of what you have learned goes with you, and which stays behind. The roof and the bytes go with you. What stays behind is the number thirty-two; most of the names, once you are past AMD; and, far enough from home, the thread itself. Paid.

At the desk you will find a single page: a concordance, each of this course's terms beside the other makers' own words for it, and the cells marked where no page I have read says. At the bench there is nothing this time. The chapter has no kernel of its own.

The reading. AMD's documentation for HIP, three pages of it: "Introduction to the HIP programming model", "Hardware implementation", and "Understanding GPU performance", which is the roofline taught again by another hand. Apple's "Creating threads and threadgroups" and "Calculating threadgroup and grid sizes", both short. Google's "TPU architecture", in its Cloud documentation; and "Writing TPU kernels with Pallas", in JAX's, for the franker account. For the numbers, AMD's page on the microarchitecture of the M I three hundred series, and Google's on Ironwood. And of the decode machines, "Introducing Cerebras Inference", and Groq's "What is a Language Processing Unit?", each read as what it is.

And the question for next time, which is the last. You have every piece now. Given one attention kernel as an engine ships it, the source and nothing else, could you read it whole, forward and backward, from its launch to its last write, and say at every line which of these chapters you are in?

Mind where the bytes are, sir.

*-- End of Chapter Fourteen.*
