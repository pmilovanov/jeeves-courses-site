# Chapter Three -- Threads, Blocks and Warps

*Warp and Weft -- An Audio Course in GPU Programming*

## A Million Threads

Good day, sir.

NVIDIA's programming guide contains a sentence that anyone who has administered a Linux machine ought to find alarming. "When an application launches a kernel," it says, "it does so with many threads, often millions of threads."

Millions. On the host, sir, a thread is a considerable thing. It has a stack of its own, the operating system keeps a record of it, and to take one thread off a processor and put another on is a small ceremony. NVIDIA's guide to best practices makes the comparison itself. A server with two processors of thirty-two cores, it observes, can run only sixty-four threads at once, or some small multiple of that. Threads on a central processor, it says, "are generally heavyweight entities", and switching between them is "slow and expensive". And then: "By comparison, threads on GPUs are extremely lightweight."

That is the claim, and today we find out what stands behind it. How can a machine be handed a million threads and not collapse under the bookkeeping? The answer is that it never treats them as a million individuals. It organises them, three levels deep, and each level is there for a reason. The programmer arranges threads into *blocks*, and blocks into a *grid*. The hardware takes each block and cuts it into *warps*. Grid, block, warp. By the end of this chapter you will know what each is for, what each costs, and what happens when thirty-two threads that are obliged to march together would rather not.

One word before we begin, on how I shall say things. This chapter settles the spoken names for the rest of the course, and where the page spells something that the voice cannot manage, I shall say so once and then keep to the spoken form.

## Part One -- The Grid and the Block

Let us begin with what the programmer sees, which is two levels of organisation, and with the question of why there are two and not one.

When you launch a kernel, you do not simply say *a million threads*. You say how many threads shall be in a group, and how many groups there shall be. The group is called a **thread block**, or simply a block. And the whole collection of blocks is called the **grid**. The guide's summary is brief: the threads "are organized into blocks", "thread blocks are organized into a grid", and all the blocks of a grid are the same size. The numbers you give at the launch, first among them so many blocks, of so many threads each, have a name too. They are the **execution configuration**.

Now why two levels? Why not a million threads in one long row?

Because of a bargain, sir, and it is the most important design decision in the whole model, so let me lay out both sides of it.

On one side: threads sometimes need to work together. Not in the kernel we wrote two chapters ago, where each thread minded its own element and spoke to nobody. But in many kernels, threads must share partial results, and wait for one another at agreed points. That is cooperation, and cooperation needs two things: a memory the cooperating threads can all reach quickly, and a way of making them all pause at the same line. The model provides both, and we shall use them in later chapters.

On the other side: cooperation is expensive to provide across a whole machine. A memory that a million threads can all reach quickly does not exist. A pause that a million threads must all observe would stop the entire device.

So the model draws a line. *Within a block, threads may cooperate. Between blocks, they may not.* The guide states the second half as a requirement, and I shall give it to you exactly: "Thread blocks are required to execute independently. It must be possible to execute blocks in any order, in parallel or in series."

Everything follows from that line. Since the threads of a block may cooperate, they must be near one another, physically, on the same piece of hardware, and that is why a block has a maximum size. The guide gives the reason in one sentence, which uses a term we shall come to in a moment: "all threads of a block are expected to reside on the same streaming multiprocessor core and must share the limited memory resources of that core." On current devices the limit is one thousand and twenty-four threads to a block.

And since blocks may not cooperate, the machine is free to do as it likes with them. It may run them in any order. It may run four at once or four hundred at once. A device with more hardware simply runs more blocks at a time, and your program neither knows nor cares. That is how one kernel runs unaltered on a small card and a large one.

Within a block, cooperation, and so a limit of size. Between blocks, independence, and so no limit worth the name. Hold that, sir, because the hardware is built along exactly the same line.

Now, how does a thread find its work? In the first chapter I told you each thread is told its number. That was a simplification, and here is the truth: each thread is told where it stands in its block, where its block stands in the grid, and how large a block is, and works out its number from those.

There are four pieces of information that every thread can ask for, and here I must settle how to say them. On the page they are spelled as single words with the letters run together: thread I D X, block I D X, block dim, grid dim. I shall say them as what they abbreviate, and I shall say them the same way for the rest of the course.

The **thread index**: where this thread stands within its own block.

The **block index**: where this thread's block stands within the grid.

The **block dimensions**: how large a block is. The same for every thread.

The **grid dimensions**: how many blocks there are. Also the same for every thread.

Two of these differ from thread to thread, the thread index and the block index, and two are the same for all. And from them the thread computes its place in the whole launch, by the one line of arithmetic that appears in nearly every kernel ever written. Take the block index. Multiply it by the size of a block. Add the thread index. A thread that is number one hundred and eighty-eight in block number two, with blocks of two hundred and fifty-six, stands at two times two hundred and fifty-six, plus one hundred and eighty-eight: seven hundred. That is the thread we followed in the first chapter. Now you know how it knew.

One refinement, and then the hierarchy is complete. Each of these four is not one number but three: an X part, a Y part and a Z part. A block may be a row of threads, or a rectangle of them, or a box; and the grid likewise may be a row, a rectangle or a box of blocks. So if your data is an image, or a matrix, you may launch a rectangular grid of rectangular blocks, and each thread finds its column from the X parts and its row from the Y parts, by the same line of arithmetic done twice. The guide is careful to say what this is worth: it "is for convenience only and does not affect performance." Underneath, the threads of a block are simply numbered in order, the X index running fastest: across the first row, then across the second, and so on. The guide calls that single number the thread I D, which is not the same thing as the thread index, and we shall want it presently.

And one housekeeping matter, which you met in the first chapter in a single sentence. A grid is a whole number of blocks. If you have a million elements and blocks of two hundred and fifty-six, you must launch three thousand nine hundred and seven blocks, which is a hundred and ninety-two threads too many. Those surplus threads compute a place that lies beyond the end of the data, and every kernel begins by checking for that and doing nothing. The guide remarks that such idle threads cost little. A whole block of idle threads, it says, should be avoided.

## Part Two -- The Streaming Multiprocessor

Now the hardware, and you will see the same line drawn in silicon.

The guide describes the device in a sentence: "The NVIDIA GPU architecture is built around a scalable array of multithreaded Streaming Multiprocessors." The **streaming multiprocessor** is the unit the whole device is made of. The page abbreviates it SM, the two letters, and I shall say multiprocessor when the full name grows tiresome. A device is some number of these, all alike, side by side; a larger device has more of them.

What is in one? The guide lists it, generation by generation. NVIDIA gives each generation of device a version number, which it calls the **compute capability**, and for the compute capability to which the H one hundred belongs, one multiprocessor contains a hundred and twenty-eight units for single-precision arithmetic, sixty-four for double precision, sixty-four for integers, four tensor cores, sixteen units for the special functions, and four warp schedulers, of which more shortly. Beside those it has its registers, sixty-five thousand five hundred and thirty-six of them, each of thirty-two bits, known together as the **register file**; and a modest data cache, part of which serves as the small fast memory that the threads of a block may share.

Notice what kind of thing that is, sir. It is a great deal of arithmetic, and a pool of registers, and a little cache, and very little else. It is the second machine of our first chapter, in a single cell. And the guide confirms the other half of that picture in a sentence I should like you to have: unlike the cores of a central processor, the multiprocessor's instructions "are issued in order and there is no branch prediction or speculative execution." All the machinery we named in the first chapter, the guessing and the running ahead, is simply absent. A thread on this machine does one thing and then the next.

Now, how do blocks and multiprocessors meet? Here is the guide, and it is worth hearing whole. "When a CUDA program on the host CPU invokes a kernel grid, the blocks of the grid are enumerated and distributed to multiprocessors with available execution capacity. The threads of a thread block execute concurrently on one multiprocessor, and multiple thread blocks can execute concurrently on one multiprocessor. As thread blocks terminate, new blocks are launched on the vacated multiprocessors."

Let me walk that, because it disposes of the alarm with which we began.

The cast. A launch of a million threads, in three thousand nine hundred and seven blocks. A device of some number of multiprocessors. And a scheduler for the whole device, which deals out blocks, and which is not to be confused with the warp schedulers inside each multiprocessor.

The scheduler takes the first block and gives it to a multiprocessor. That block will, in all but unusual cases, live its whole life there: all its threads run on that one multiprocessor, which is exactly what allows them to cooperate. It takes the second block and gives it to another multiprocessor, or to the same one if there is room. A multiprocessor may hold several blocks at once.

It goes on dealing until every multiprocessor is full. *Full* has a precise meaning, to which we shall come: a multiprocessor can hold only so many threads at a time. The threads it holds are called its **resident** threads, and NVIDIA's guide to best practices puts their number, for modern devices, at up to two thousand and forty-eight. The figure differs from one compute capability to another, and the guide tabulates it.

And then the scheduler stops, with most of the three thousand nine hundred blocks not yet begun. They are not running. They are not even waiting on the multiprocessors. They are simply a count of work not yet handed out.

When a block finishes, its multiprocessor has room again, and the scheduler hands it the next block. And so on until the grid is exhausted.

So the million threads never exist at once, sir. What exists at any moment is, on each multiprocessor, at most a couple of thousand threads; the best-practices guide works the example of a device with eighty multiprocessors and arrives at something over a hundred and sixty thousand threads active together. The rest of the million are an intention. That, on my reading, is the first reason a device thread is light: most of them, at any instant, have not started.

The second reason is what happens to the threads that *have* started, and it is the mechanism behind something I asserted in the first chapter without explaining. I said that this machine, having declined to build great caches, deals with slow memory by running some other thread while one waits. Here is how.

On the host, to switch from one thread to another, the processor must save the first thread's registers somewhere and load the second's. That is the expensive ceremony. On a multiprocessor there is no ceremony, because nothing is saved and nothing is loaded. Every thread that is resident on the multiprocessor has its own registers, in that register file of sixty-five thousand, for as long as it lives. The guide says so directly: the state of each warp "is maintained on-chip during the entire lifetime of the warp. Therefore, switching from one execution context to another has no cost."

No cost. And so the multiprocessor switches constantly. That is the work of the **warp schedulers**, of which there are four. The guide's phrase is that "at every instruction issue time, a warp scheduler selects a warp that has threads ready to execute". Every time there is an instruction to issue, each scheduler picks whoever is ready. A thread whose bytes have not arrived is simply not picked, and loses nothing by it, and nobody else loses anything either. The guide calls this **hardware multithreading**.

And it gives the numbers that make it matter, for an older generation than the H one hundred's, the one called Volta. The guide's word for such a wait is a *latency*. After an ordinary arithmetic instruction, a thread there must wait typically four clock cycles before it can use the result. But if what it needs is in the device's main memory, the guide says, "the latency is much higher: typically hundreds of clock cycles." Hundreds of cycles in which that thread can do nothing. A latency machine would have built great caches to avoid that wait. This machine fills the wait with other threads' instructions, and the wait is said to be hidden; the guide's phrase for the practice is latency hiding.

But observe the condition, sir, for the rest of the chapter turns on it. The wait is hidden only if there are other threads ready. A multiprocessor with too few threads resident has nobody to turn to, and its arithmetic stands idle. How many threads are resident is therefore not a detail. It has a name, and it is the last thing we shall do today.

## Part Three -- The Warp

I have been saying that the multiprocessor picks a *thread*. It does not, and I have been careful, where I quoted the guide, to let it say *warp*. Here is the third level, and it is the hardware's own.

The programmer makes blocks. The multiprocessor, on receiving a block, cuts it into groups of thirty-two threads, and each group is a *warp*. You met the word in the first chapter, and its origin at the loom. Now its definition, very nearly in the guide's words: the multiprocessor "creates, manages, schedules, and executes threads" in groups of thirty-two parallel threads called warps.

The cutting is entirely mechanical. The guide says that each warp "contains threads of consecutive, increasing thread IDs", the first warp beginning with thread zero. So in a block of two hundred and fifty-six threads, threads zero to thirty-one are the first warp, thirty-two to sixty-three the second, and so on: eight warps. The numbers meant are those thread I Ds, counted along the rows; so in a block of sixteen threads by sixteen, the first two rows are the first warp, the next two rows the second. Each thread has a fixed place in its warp, one of thirty-two, and the current guide has a name for the place: a **warp lane**. Lanes zero to thirty-one.

And now the rule that gives the chapter its subject. A warp does not run its thirty-two threads as thirty-two separate programs. The guide: "A warp executes one common instruction at a time." One instruction is fetched, and all thirty-two lanes perform it together, each on its own data. Thirty-two additions, in thirty-two lanes, at one stroke, from one instruction. That is the loom, sir: the whole rank of the warp lifted in a single motion.

The designers' name for this, which I gave you in the first chapter, is **single-instruction, multiple-thread**. The trade writes it by its four initials, SIMT, and you will meet it everywhere in the manuals. I shall generally say it in full.

Why build it so? The guide does not argue the economics, so this much is my own gloss, though it follows from what we have seen. The costly part of a processor is not its arithmetic but the machinery that decides what the arithmetic shall do: fetching an instruction, decoding it, keeping track of where the program is. In a warp, that machinery is provided once and serves thirty-two lanes. It is the bargain of the first chapter carried to its conclusion: spend on arithmetic, and share everything else among as many threads as will hold still for it.

*As will hold still for it.* There is the difficulty. For each of those thirty-two threads is, to the programmer, a free agent. You wrote the kernel as code for one thread. That thread may test its own data and go one way while its neighbour goes another. And the guide insists that this freedom is real: the threads of a warp "start together at the same program address, but they have their own instruction address counter and register state and are therefore free to branch and execute independently."

So we have a contradiction to resolve. Thirty-two threads that must perform one common instruction at a time. And thirty-two threads that are each free to go their own way. Both are true. How they are reconciled is the next part, and it is not free.

Before that, let me set this beside something you know. You have met vector instructions on the host: one instruction that adds eight numbers to eight numbers. That is called single instruction, multiple data, written SIMD, and the resemblance is plain. The guide draws the distinction carefully, and it is worth having. With vector instructions the programmer, or the compiler, must know the width of the vector and arrange the data to fit it. With a warp, you write code for one ordinary thread and never mention the number thirty-two at all. In the guide's words, such instructions "specify the execution and branching behavior of a single thread."

And from that comes the most useful sentence in the whole section. "For the purposes of correctness, the programmer can essentially ignore the SIMT behavior; however, substantial performance improvements can be realized by taking care that the code seldom requires threads in a warp to diverge."

For correctness, ignore the warp. For speed, never forget it. The guide offers a comparison from the host that you will recognise at once: it is like the cache line. You may write correct code without ever thinking of cache lines, and you cannot write fast code without them.

One small consequence before we go on. Since a block is cut into warps of thirty-two, a block whose size is not a multiple of thirty-two leaves a warp partly empty. A block of a hundred threads makes four warps, and the fourth has only four threads in it: twenty-eight lanes that will carry nothing for the whole of the kernel. The first rule of choosing a block's size, in the guide to best practices, is therefore: make it a multiple of thirty-two. It gives two reasons, of which the second, something called coalescing, must wait for the fifth chapter. Our own kernels have used two hundred and fifty-six, which the guide calls "quite often a good value to start with".

## Part Four -- When Threads Disagree

Now the reconciliation. Thirty-two threads, one instruction at a time, and a branch in the code at which some wish to go one way and some the other. This is called **divergence**, and I shall walk it slowly, because once you have seen it happen you will see it in every kernel you read.

The cast, before anything moves. One warp: thirty-two threads, in lanes zero to thirty-one. A kernel that contains a branch: a fork in the road, if you like. At the branch each thread examines its own data, and takes either the first path or the second. Each path is some stretch of instructions; then the two paths rejoin, and the kernel continues.

To make it concrete: suppose each thread is attending to one position in a batch of sequences, in training or in inference alike. Some positions hold real tokens and need the work done. Some hold padding, put there to make the sequences the same length, and need something else: a different, shorter treatment. Suppose that in our warp, lanes zero to nineteen hold real tokens, and lanes twenty to thirty-one hold padding. Twenty and twelve.

It moves.

All thirty-two threads arrive at the branch together, and all thirty-two perform the test together. That is one common instruction, and no difficulty arises. Twenty find that they want the first path. Twelve find that they want the second.

Now the warp must issue its next instruction, and there is no single next instruction, for twenty threads want one and twelve want another. It cannot issue both. So it chooses. It takes the first path.

It issues the instructions of the first path, one after another. The twenty threads in lanes zero to nineteen perform them. The twelve threads in lanes twenty to thirty-one do nothing. The guide's word for their condition is that they are **masked off**. They are not paused in favour of some other work. They occupy their lanes, the arithmetic in those lanes stands idle, and they wait.

The first path ends. Now the warp goes back and takes the second path. It issues those instructions, one after another. The twelve threads perform them. And now it is the twenty who are masked off, occupying their lanes and waiting.

The second path ends. The paths rejoin, all thirty-two threads are once more at the same place, and the warp, in the model at least, proceeds as one.

That is the whole mechanism, and the guide states it in a sentence: "If threads of a warp diverge via a data-dependent conditional branch, the warp executes each branch path taken, disabling threads that are not on that path."

Now count the cost, sir, because it is not what intuition expects. How long did the warp take to get through the branch? It took the time of the first path *plus* the time of the second. Not the longer of the two. The sum. Every thread in that warp waited through a path it did not take.

And notice what did *not* matter. It did not matter that the split was twenty and twelve. Had it been thirty-one and one, the warp would still have run the first path, and then the second path for the benefit of a single thread, with thirty-one lanes idle throughout. One dissenter makes the whole warp wait. The cost of a path is paid by the warp if *any* of its threads takes it. And had the branch thirty-two ways out, with each thread taking a different one, the warp would run thirty-two paths, one after another, for one thread apiece.

So here is the rule in a form you can carry. *A warp pays for every path that any one of its threads takes.* A warp whose threads all agree pays for one path. A warp with a single dissenter pays for two.

And now the consequence that makes this a matter of programming and not merely of regret. The guide: "Branch divergence occurs only within a warp; different warps execute independently". Divergence is not a property of your data. It is a property of how your data is *arranged* among the warps.

Take a batch in which exactly half the positions are real tokens and half are padding. Arrange it one way: the real ones first, then the padding. Then every warp, but perhaps one at the boundary, is of one mind. The warps of real tokens take the first path only; the warps of padding take the second path only. No warp pays twice.

Arrange the same data another way: real, padding, real, padding, alternating. Now every single warp contains both, and every single warp runs the first path and then the second. Then the branch takes twice as long, whatever the two paths cost; and where the branch is most of the kernel, so does the kernel. The same threads, the same work, the same data. Twice the time. And what changed, once again, was where things were.

That is not a figure I have measured, sir; it is what the mechanism implies, and the desk derives it. It is a model of instructions issued, and it leaves things out: a path that is waiting on memory, for one, is not delayed by idle lanes in the same way, since idle lanes ask for no bytes. At the bench there is a lab that takes two sets of flags, arranges the one three ways and the other two, and times them; it will tell you how near to twice your own card comes.

Three qualifications, each of which you will need.

First: not every branch diverges. If the paths are very short, a few instructions each, the compiler may not branch at all. It issues the instructions of both paths to every thread, and attaches to each a condition, so that a thread performs only the ones that are its own. This is called **predication**, from predicate, and it is not to be confused with the prediction of branches, which this machine does not do. The guide to best practices says that for branches of just a few instructions divergence "generally results in marginal performance losses". So a small conditional, the choosing of one number or another, is nothing to fear. It is a branch with real work down each path that costs.

Second: a loop is a branch too. If each thread runs a loop, and the threads of a warp need different numbers of turns, then the threads that finish early are masked off while the others go round again. A warp runs for as long as its longest-running thread. Think of a batch of sequences of very different lengths, one thread to a sequence, whether they are examples in a training batch or requests at inference: thirty-one short ones wait for the one long one. We shall meet that again when we come to decoding for many contexts of many lengths, and it is one reason that the arrangement of a batch is never an indifferent matter.

Third, and this is about the hardware's history. On devices from the generation called Volta onward, the guide describes something named **independent thread scheduling**. Each thread keeps its own record of where it is in the program, and the hardware may regroup the threads of a warp as it sees fit.

You should know the term, and two things about it. One: it does not, so far as I read the guide, abolish the cost. An instruction is still issued to a group of threads that agree, and threads who disagree still take turns. Two: on such devices a warp is not obliged to come together again the moment the paths rejoin, as it did in my walk; the guide to best practices says it may remain divided for a while. So my rule is a floor on those devices, and not the whole bill.

And the current guide adds a caution: to exploit knowledge of how warps are really carried out by the hardware, it says, "is discouraged". Write for the model.

For correctness, ignore the warp. For speed, never forget it.

## Part Five -- Occupancy

One thing remains, and it is the condition I left hanging in the second part. The multiprocessor hides the wait for memory by turning to another warp. That works only if another warp is there. How well supplied a multiprocessor is with warps is called its **occupancy**.

The definition is NVIDIA's, from its guide to best practices: "Occupancy is the ratio of the number of active warps per multiprocessor to the maximum number of possible active warps." A multiprocessor that could hold sixty-four warps and holds forty-eight has an occupancy of three quarters.

And the same guide says why it matters, in a sentence that ties this chapter to the first: "executing other warps when one warp is paused or stalled is the only way to hide latencies and keep the hardware busy." The only way, sir. There is no great cache to fall back on. Either another warp is resident and ready, or the arithmetic waits.

So what decides how many warps a multiprocessor holds? Four budgets: threads, blocks, registers, and shared memory. A block must fit within all four before it is admitted. I shall take them one at a time.

The first budget is threads. A multiprocessor has a maximum number of resident threads: in the example the current guide works, which I shall borrow, two thousand and forty-eight, which is sixty-four warps. Launch a kernel with blocks of seven hundred and sixty-eight threads, which is twenty-four warps to a block. Two such blocks are forty-eight warps, and fit. A third would make seventy-two, and does not. So two blocks are resident, and the occupancy is forty-eight warps of a possible sixty-four: three quarters. A quarter of the multiprocessor's capacity for warps is unused, not because anything is scarce but because blocks come only in whole numbers.

The second budget is blocks. A multiprocessor will hold at most so many blocks at a time, whatever their size: in the guide's example, thirty-two. So launch the same kernel with tiny blocks of thirty-two threads, one warp each. Thirty-two blocks are admitted, and no more. That is thirty-two warps where sixty-four would fit, and the occupancy is one half. Blocks too large waste capacity at the edges; blocks too small exhaust the allowance of blocks. The advice of the guide to best practices is a middle course: from one hundred and twenty-eight threads to a block, up to two hundred and fifty-six, as a place to begin.

The third budget is registers, and it is the one the programmer does not directly control. Recall the file of registers: sixty-five thousand five hundred and thirty-six to a multiprocessor. Every resident thread must be given its own, for as long as it lives; that was the price of switching at no cost. How many a thread needs depends on the kernel: the compiler decides it, according to how many values the thread must keep in hand at once.

Do the division. Sixty-five thousand five hundred and thirty-six registers, among two thousand and forty-eight threads, is thirty-two registers apiece. So a kernel that needs no more than thirty-two registers to a thread can fill the multiprocessor. A kernel that needs sixty-four can fill only half of it, for the registers run out when half the threads have been given theirs. The best-practices guide draws the same conclusion: for full occupancy, on such a device, each thread can use at most thirty-two registers.

There is the trade, sir, and it is a real one. A more elaborate kernel keeps more values in hand, wants more registers to a thread, and so admits fewer threads to the multiprocessor. Richness in each thread is paid for in the number of threads.

The fourth budget is the small fast memory that the threads of a block share. Each block takes its portion, and when the portions are gone no further block is admitted. We have not used that memory yet, so I name the budget now and shall price it when we do.

Four budgets: threads, blocks, registers, shared memory. A block is admitted only while all four have room, and the occupancy is whatever results.

Now a caution, because occupancy is a figure that people chase, and the guide to best practices warns against chasing it. "Higher occupancy does not always equate to higher performance", it says; there is a point beyond which more warps buy nothing. And then the other half: "low occupancy always interferes with the ability to hide memory latency".

Set that beside the roof of our last chapter and you will see at once which kernels care. A kernel that is compute bound, with its bytes close at hand, waits only those few cycles between arithmetic instructions. The older guide does the reckoning for that Volta generation: four schedulers, each wanting an instruction to issue in each of four cycles, are satisfied by sixteen warps. But a kernel that is memory bound is, by definition, a kernel that waits for memory, for hundreds of cycles at a time. That is the kernel that needs a multiprocessor full of other warps to turn to. Under the slope of the roof, occupancy is what keeps the memory busy.

And there, sir, is the chapter's argument in one line, joined to the course's. The warp exists so that control may be shared; the many resident warps exist so that the wait for bytes may be hidden. Both are arrangements for a machine in which arithmetic is plentiful and everything else is not.

A last word, on something new. The current edition of NVIDIA's guide describes, beside everything I have told you today, a second way of writing kernels, which it calls the *tile* programming model. In it the programmer does not write code for one thread at all. One writes for a whole block, in terms of operations on collections of data that the guide calls tiles, and the compiler decides how many threads there shall be and what each shall do. The guide notes the consequence that concerns us: in such a kernel, it says, "there is no concept of warp divergence." It does not replace what we have learned; the guide is plain that both ways of writing rest on the same multiprocessors, blocks and grids. When we come to ask who writes kernels nowadays, we shall take it up.

## The Bill

The account, sir.

A launch is organised three levels deep. The programmer gives the execution configuration: a grid of thread blocks, all of one size, each of at most one thousand and twenty-four threads. Within a block, threads may cooperate, and so a whole block lives on one streaming multiprocessor. Between blocks they may not, and so blocks may be run in any order, on any multiprocessor, as room allows. Every thread finds its place from four things it is told: the thread index, the block index, the block dimensions and the grid dimensions. Block index times the size of a block, plus thread index.

The device is an array of streaming multiprocessors, each a great deal of arithmetic and a file of sixty-five thousand registers. Blocks are dealt out to multiprocessors until each is full, and the rest wait their turn; so the million threads of a launch are never alive at once. Those that are alive keep their registers for life, so that to switch from one to another costs nothing, and the multiprocessor switches at every instruction to whoever is ready. That is hardware multithreading, and it is how the wait for memory is hidden.

The multiprocessor cuts each block into warps of thirty-two threads, in lanes zero to thirty-one, and a warp executes one common instruction at a time: single-instruction, multiple-thread. Its price is divergence. When the threads of a warp disagree at a branch, the warp runs each path in turn with the other threads masked off, and so a warp pays for every path that any one of its threads takes. One dissenter costs as much as sixteen. Divergence belongs to the arrangement of the data among warps, and a branch over data arranged so that warps agree can take half the time of the same branch over the same data arranged so that they do not.

And occupancy is the number of warps resident on a multiprocessor, as a fraction of the most it could hold. Four budgets limit it: threads, blocks, registers, and shared memory. On the devices we discussed, thirty-two registers to a thread fill a multiprocessor, and sixty-four fill half of it. Low occupancy hurts most where the wait is longest, which is under the slope of the roof.

In bytes and operations, today's bill is of a different kind from the last two. Nothing in this chapter moved a byte more or did an operation more. What it priced is idleness: lanes masked off while a warp runs somebody else's path; lanes empty in a warp that was never filled; a multiprocessor with nobody to turn to. On a machine of plentiful arithmetic, that is what there is to waste.

For correctness, ignore the warp. For speed, never forget it.

The reading. NVIDIA's programming guide, in its current edition, the sections on thread blocks and grids, on warps, and on the hardware model: now you will know every term in them. Its older edition, the chapter called "Hardware Implementation": three pages, denser and better, and the source of most of what I have quoted. And the guide to best practices, its chapter on execution configurations, for occupancy and for the rules of thumb about the size of a block.

At the desk you will find the hierarchy drawn, a kernel in two dimensions with its launch, a kernel with a branch and one of its warps traced through it, the cost of divergence derived, and occupancy worked through the maker's own examples, one of which the simple arithmetic gets wrong until a rule from the maker's own calculator is added, as the desk shows. At the bench there are two labs for the device. In the first, every thread writes down who it is, and the bookkeeping is checked. In the second, the same work is arranged among the warps in different ways, and timed under each.

Next time we turn round and look at the host. A kernel does not launch itself. Something on the host must start it, hand over its arguments, and at some point wait for it; and in a training loop or a serving engine that something is a program written in Python, of all things. How a slow language manages to drive a fast machine, and where it must stop and wait, is the fourth chapter.

Mind where the bytes are, sir.

*-- End of Chapter Three.*
