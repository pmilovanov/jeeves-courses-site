# Chapter Five -- Where the Bytes Live

*Warp and Weft -- An Audio Course in GPU Programming*

## Twelve Point Eight

Good day, sir.

NVIDIA keeps, beside its programming guide, a second and shorter book of advice, which it calls the best practices guide; and in that book's chapter on memory there is a table of three lines which I should like to read to you, because it is this whole course in miniature.

The kernel in the table multiplies a matrix by its own transpose. The card was a V one hundred, two generations older than the H one hundred we have been pricing. And the guide measures the kernel by what it calls its **effective bandwidth**: the bytes the program asked to read and to write, divided by the time it took. Written in the obvious way, that kernel achieved twelve point eight gigabytes a second. The memory of that card, on NVIDIA's own figure, can deliver nearly nine hundred. The kernel was running, by my division, at about a seventieth of its roof.

Then the authors changed where the kernel fetched its bytes from. They did not change the arithmetic. The same multiplications, the same additions, the same answer. The figure rose from twelve point eight to a hundred and forty point two.

Then they made a second change, which amounts to altering one number in one line, and it rose to a hundred and ninety-nine point four.

From twelve point eight to a hundred and ninety-nine point four, sir. The division is mine and not the guide's: fifteen and a half times, for the same arithmetic on the same numbers.

I said at the end of our last chapter that the same bytes, reached in a different order, can cost many times as much. There is the instance. By the end of today you will be able to say what each of those two changes was, and what kind of fault each removed. You will also be able to answer two questions that sound as though they belonged to another subject, and do not: why a training run can die for want of memory with gigabytes of memory apparently free; and what it costs an engine that serves a model to keep each request's stored context in pages. They are all one subject. Where the bytes live, what it costs to reach them, and what it costs to hold them.

## Part One -- The Shelves

We begin with geography.

You know the arrangement on the host, and I shall only remind you of it. A processor keeps its data on a series of shelves, each further away than the last, each larger, each slower: the registers, inside the processor itself; then two or three levels of cache; then main memory; then the disk. And the caches manage themselves. The hardware guesses what you will want next, keeps it near, and you are not consulted.

The device has shelves of the same kind, and one great difference in how they are run. Let me take them from the nearest outward.

The nearest is the registers. We met them in our third chapter: each multiprocessor has sixty-five thousand five hundred and thirty-six of them, thirty-two bits apiece, divided among all the threads resident on it, and no thread may have more than two hundred and fifty-five. A value in a register costs nothing to reach. The best practices guide says that accessing a register generally "consumes zero extra clock cycles per instruction". It is simply there.

The second shelf is **shared memory**, and it is the one with no counterpart on the host. It is a small memory on the multiprocessor itself, and it belongs to a thread block. The guide's sentence is exact: "Each thread block has shared memory visible to all threads of the block and with the same lifetime as the block." Every thread of the block may read it and write it. No thread of any other block can see it. When the block finishes, it is gone. You ask for it inside the kernel, by declaring an array with the word *shared* in front of it, written between two pairs of underscores. And it is small: on the generation of the H one hundred, a block may have at most two hundred and twenty-seven kilobytes.

What is it for? The guide says it is "equivalent to a user-managed cache", and adds: "The application explicitly allocates and accesses it." There is the great difference. On the host, the cache is the hardware's business. On the device, there is a cache which you run yourself. We shall spend the third part of this chapter on how.

The third shelf is the caches proper, and here there is a fact that surprises people. Each multiprocessor has a first-level cache, the L one cache, managed by the hardware in the ordinary way. But the L one cache and shared memory are the same physical memory. NVIDIA calls the whole of it the **unified data cache**. On the H one hundred's generation it is two hundred and fifty-six kilobytes for each multiprocessor, and whatever a kernel takes as shared memory is taken out of that. The current guide says so in terms: using shared memory, it says, "reduces the size of the usable" L one cache "for a kernel." So the cache you run yourself is carved out of the cache that runs itself. Behind those there is a second-level cache, the L two cache, which is larger and is shared by all the multiprocessors of the card: fifty megabytes on the H one hundred, by the preliminary figure NVIDIA published with the card.

The fourth shelf is the one that matters most, because nearly everything lives there. It is the device's own main memory, and its proper name is **global memory**. The current guide says that the memory attached to the device "is called global memory, because it is accessible" to every multiprocessor. Eighty gigabytes, on the card we have been using. This is where the weights of a model are, and its activations, and the stored context of every request being served. And the memory bandwidth of our second chapter, the sloping part of the roof, is the rate at which bytes can pass between this memory and the chip. Every byte we counted in that chapter was a byte of global memory.

Before the fifth shelf, a trap, which I mention because the name sets it. A thread's private variables normally live in registers. But if a kernel declares a large array of its own, or simply uses more variables than it has registers for, which is called **register spilling**, the overflow goes to what is called **local memory**. The name suggests somewhere near. It is not near. The best practices guide is blunt about it: "Local memory is so named because its scope is local to the thread, not because of its physical location. In fact, local memory is off-chip." It is a piece of global memory, and it costs what global memory costs. Local means private. It does not mean near.

And the fifth shelf is not on the device at all. It is the host's memory, and between it and the device lies a bus, called P C I Express. For the H one hundred NVIDIA's preliminary figure for the bus is sixty-four gigabytes a second in each direction. Set that beside the three point three five terabytes a second of our second chapter, between the device's memory and its own chip, and the ratio, by my division, is some fifty to one. The guide says of transfers between host and device only that they "have much lower bandwidth". Fifty times lower, on that card.

So: five shelves. The registers. Shared memory, with the L one cache it is carved from. The L two cache. Global memory. And the host, across the bus. In size they run from kilobytes, to megabytes, to gigabytes. And in cost?

Here I must be careful, sir, because this is where folklore supplies numbers and the makers do not. The best practices guide gives an order: global and local memory "have the greatest access latency", followed by shared memory and the register file. I looked for a figure of latency for each shelf on NVIDIA's own pages, and found none, and so I shall give you none. What NVIDIA does print is of two kinds: measurements of whole kernels, like the three with which we began; and rules by which the cost of a pattern of access can be counted. The rules are the substance of this chapter.

One remark before we count. Registers and shared memory hold kilobytes. A model holds gigabytes. So nearly every byte that matters begins in global memory and ends in global memory, and there are exactly two crafts to learn. The first is to fetch from global memory in the cheapest pattern. The second is to fetch each byte as few times as possible, by keeping what you will need again on a nearer shelf. Part Two is the first craft. Part Three is the second.

## Part Two -- Thirty-Two Bytes at a Time

Here is the fact on which the first craft rests. Global memory is not read one number at a time.

It is read in pieces of a fixed size, and the current guide gives the size in a sentence: global memory is accessed in transactions of thirty-two bytes. A **memory transaction** is one fetch, and what it fetches is a whole segment of thirty-two bytes. The segments are fixed in place: bytes zero to thirty-one are one segment, bytes thirty-two to sixty-three the next, and so on through the whole of memory. A thread that wants a single number of four bytes does not get four bytes. The segment that contains them is fetched, all thirty-two.

Now bring in the warp. You recall from our third chapter that the thirty-two threads of a warp execute the same instruction together. When that instruction is a read from global memory, there are thirty-two addresses to be served at once; and the device does not serve them one by one. It looks at all thirty-two, works out which segments they fall in, and fetches each of those segments once. That merging has a name, and it is the term of this chapter: **coalescing**. The best practices guide: "Global memory loads and stores by threads of a warp are coalesced by the device into as few as possible transactions."

How few? That depends entirely on where the thirty-two addresses are. Let me walk three cases.

The cast. One warp: thirty-two threads, numbered from zero to thirty-one. And an array of numbers in global memory, which begins on a segment boundary; each number is of four bytes, so that eight of them lie in each segment.

The first case. Each thread reads the element of its own number: thread zero reads element zero, thread one reads element one, and so on. The thirty-two elements lie side by side. Thirty-two elements of four bytes are a hundred and twenty-eight bytes, and a hundred and twenty-eight bytes are four segments. So the device makes four transactions. It moves a hundred and twenty-eight bytes, and the warp uses a hundred and twenty-eight bytes. Nothing is wasted.

The second case. Each thread reads every *second* element: thread zero reads element zero, thread one reads element two, thread two reads element four. The distance from one thread's element to the next thread's is called the **stride**, and here the stride is two. Now the thirty-two elements are spread across sixty-four, which is eight segments. Eight transactions. Two hundred and fifty-six bytes moved, and still only a hundred and twenty-eight used. Half of what was moved was never wanted. The best practices guide says of exactly this case that half the elements in each transaction "are not used and represent wasted bandwidth".

The third case. Each thread reads every *eighth* element, or anything further apart than that. Now no two threads share a segment. Each thread's four bytes sit in a segment of their own. Thirty-two transactions. One thousand and twenty-four bytes moved, for a hundred and twenty-eight used. One byte in eight. The older guide gives the consequence in five words: throughput is divided by eight.

So here is the rule, and it is the whole of the first craft. For one read by one warp, count the segments that its thirty-two addresses touch. The device moves thirty-two bytes for every one of them, whether the warp wanted them or not.

And now connect that to our second chapter, because this is where it bites the arithmetic we did there. The memory bandwidth of a card is a limit on the bytes it can *move*. It knows nothing of which bytes you wanted. In our second chapter we counted the bytes a kernel needed, divided by the bandwidth, and called the result the least time the kernel could take. We were assuming, without saying so, that every byte moved was a byte needed. Coalescing is the name of the condition under which that is true. Where it fails, the roof over your kernel comes down: to a half, at a stride of two; to an eighth, at a stride of eight or more.

Let me put it as the rule of this chapter, sir. *You are billed for the bytes you move, not for the bytes you use.*

What makes a read coalesce? One thing: neighbouring threads must read neighbouring memory. The order within the neighbourhood does not matter; the best practices guide observes that the threads may take their elements in any permuted order and the transactions are the same four. What matters is that thirty-two threads, between them, touch as few segments as they can.

That has three consequences, and the first pays a debt. In our third chapter the best practices guide gave two reasons why a block should be a multiple of thirty-two threads, and I told you that the second reason, coalescing, must wait. Here it is. The device's allocator hands out memory that begins on a segment boundary. If the blocks are multiples of thirty-two threads, every warp's hundred and twenty-eight bytes begin on a boundary too, and fall in exactly four segments. If they are not, a warp's bytes may straddle the boundaries, and fall in five. NVIDIA measured a copy displaced in just that way, on the same V one hundred. Five transactions where four would do suggests the loss of a fifth of the speed; what they observed was the loss of about a tenth, because neighbouring warps made use of segments their neighbours had already fetched. A tenth, then, for misalignment. A small price, and an entirely needless one.

The second consequence is about how data is laid out. Suppose each record you keep has eight numbers in it, thirty-two bytes, and your kernel wants one of the eight from every record. If the records are stored whole, one after another, then the number you want from one record is eight numbers away from the number you want from the next. A stride of eight. One byte in eight. If instead you keep each of the eight kinds of number in an array of its own, the ones you want lie side by side. This is why, on the device, one keeps a **structure of arrays** and not an **array of structures**; and the desk has a kernel broken in just this way for you to mend.

The third consequence concerns anything with two dimensions. A matrix is stored row after row. Thirty-two threads that run along a row read neighbouring memory. Thirty-two threads that run down a column are each a whole row's width from the next.

And with that, sir, you can read the first of the three figures. To multiply a matrix by its transpose, the kernel in NVIDIA's table had its warps running down the columns of a matrix stored by rows. The best practices guide describes what followed as "a strided access of global memory" with a stride of the whole width, "resulting in plenty of wasted bandwidth." Twelve point eight gigabytes a second, on a card good for nine hundred.

One caution, of the same kind as we attached to the roofline. This rule counts transactions and nothing else. It leaves out the caches, which sometimes spare you a fetch, as they did in that measurement of nine tenths; and it leaves out whatever else the memory does. It is a way of counting, and a kernel may do somewhat better than the count.

## Part Three -- A Cache You Run Yourself

The second craft is to fetch each byte only once.

Suppose every thread of a block needs the same piece of data from global memory, and needs it many times over. Multiplying matrices is the standard case. A block is given a *tile* of the matrix to work on, which is to say a square of it, thirty-two numbers by thirty-two; and each number in the tile is wanted by thirty-two different threads. If the kernel is written innocently, each time a number is used is another read from global memory. The hardware's own cache may save you, or it may not; the best practices guide warns that when many warps are executing on the same multiprocessor, "as is generally the case", a line of the cache "may easily be evicted" between one use and the next.

So you do the cache's work yourself, in shared memory. The guide gives the pattern in five steps, and they are worth having in order. Load the data from global memory into shared memory. Synchronize. Process the data in shared memory. Synchronize again if need be. Write the results back to global memory.

Let me walk it, because the second step is the one that needs explaining.

The cast. A block of a thousand and twenty-four threads, which is thirty-two warps. A tile of data in global memory, a thousand and twenty-four numbers. And an array of the same size in the block's shared memory, at first empty.

Step one. Each thread copies one number from global memory into shared memory: thread zero the first, thread one the second, and so on. Neighbouring threads, neighbouring memory. The reads coalesce perfectly.

Step two. Every thread stops, and waits. Why? Because thread seven is about to use a number that it did not fetch. Thread nine hundred fetched it. And thread nine hundred is in a different warp, and you will remember from our third chapter that the warps of a block run in whatever order the multiprocessor's schedulers please. Nothing whatever guarantees that thread nine hundred has done its copying before thread seven wants the result.

So there is a call that makes them wait for one another. It is the pause I promised you in our third chapter, and its name is a **barrier**. On the page it is written *sync threads*, as one word, with two underscores in front of it. The guide defines it: the call "waits until all threads in the thread block have reached this point" and until all the accesses to memory they made before it "are visible to all threads in the block." Every thread of the block, on reaching the barrier, stops. When the last one has arrived, they all go on together; and each may now rely on the shared array's being complete.

Step three. The threads compute, reading from shared memory as often as they like and in any order they like. And that last phrase matters as much as the first. The best practices guide: "Aside from memory bank conflicts, there is no penalty for non-sequential or unaligned accesses by a warp in shared memory." In shared memory there are no segments of thirty-two bytes and no stride to fear.

So shared memory does two jobs, and they are the two crafts. It saves fetching the same bytes twice. And it is the place to *reorder*. You fetch from global memory in the order that coalesces, whatever order the arithmetic would have liked; and then you take the numbers out of shared memory in the order the arithmetic does like.

One rule about the barrier before we go on, since it catches people. The guide permits a barrier inside a branch only if the branch goes the same way for every thread of the block; "otherwise the code execution is likely to hang or produce unintended side effects." You can see why. A barrier waits for all. If some threads took the other path and will never arrive, it waits for ever.

Now, sir, the first of the two changes in NVIDIA's table, and it is exactly this reordering. Let me walk it.

The cast. One warp. One row of the matrix, in global memory. And one column of a tile, in shared memory.

The warp reads thirty-two neighbouring numbers along the row. Four transactions, and nothing wasted.

And it sets those thirty-two numbers down one beneath another, down a column of the tile. The turning of the matrix is done in the setting down.

Then the barrier. And after it, every thread takes what it needs along the rows of the tile, where there is no stride to pay for.

So the kernel that had been running down the columns of its matrix in global memory now never does so. It reads global memory only along rows, and does its turning in shared memory. Twelve point eight became a hundred and forty point two.

And the second change needs one more fact about shared memory, which is the exception the best practices guide made a moment ago: bank conflicts.

Shared memory is built as thirty-two separate memories side by side, called **banks**. Successive numbers go to successive banks: the first number to the first bank, the second to the second, and after the thirty-second, round again to the first. Each bank can serve one request at a time. So if the thirty-two threads of a warp ask for numbers in thirty-two different banks, they are all served at once. But if two of them ask for different numbers that happen to lie in the same bank, there is a **bank conflict**, and they are served one after the other. If all thirty-two ask for numbers in the same bank, they are served in thirty-two turns. The guide: throughput falls "by a factor equal to the number of separate memory requests."

When do thirty-two threads all land in one bank? When their numbers are exactly thirty-two apart. And that is exactly what happens when a warp runs down a column of a tile that is thirty-two numbers wide. Which is what the rewritten kernel was doing, as it set its numbers down the columns of its tile. The best practices guide: "every thread of the warp hits the same bank."

The remedy is almost comic. Declare the tile thirty-three wide instead of thirty-two. One column is wasted. But now a step down a column is a step of thirty-three numbers, and thirty-three, going round thirty-two banks, lands one bank further on each time. Every thread in a different bank. No conflict.

A hundred and forty point two became a hundred and ninety-nine point four.

So there are your three figures, sir. Twelve point eight: strided reads from global memory, at one byte used in every eight moved. A hundred and forty: the reads coalesced into shared memory, but colliding in the banks. A hundred and ninety-nine: neither. And notice that both faults were the same fault. Thirty-two threads whose addresses were spaced wrongly: too far apart for global memory, and exactly thirty-two apart for shared memory. In neither case was there anything the matter with the arithmetic.

Shared memory has its price, and you already know what it is. It is small. It is taken out of the L one cache. And it is the fourth of the budgets that limit occupancy, in our third chapter: a block that takes a great deal of it leaves room for fewer blocks beside it. A cache you run yourself is also a cache you must pay for yourself.

You will meet this pattern twice more, grown larger. A matrix multiplication done properly, in our seventh chapter, is this pattern applied to tiles of two matrices. And the attention kernels of our eighth are this pattern with considerable ingenuity added.

## Part Four -- Memory Apparently Free

We turn now from reaching bytes to holding them.

Global memory has to be asked for. The device has a call that allocates a piece of it and another that gives it back, and the best practices guide says of the pair that they are "expensive operations". A training step creates and discards tensors by the hundred. No framework could afford to go to the device for each one.

So the frameworks do not. PyTorch's notes say that it "uses a caching memory allocator to speed up memory allocations", and add, in a phrase you will now hear with the ears of our fourth chapter: "This allows fast memory deallocation without device synchronizations."

A **caching allocator** works like this. When a tensor is discarded, its memory is not given back to the device. The framework keeps it, in a pool of its own, against the next tensor that can use it. From which it follows that there are two different amounts of memory to speak of, and most confusion about memory comes from running them together. There is the memory **allocated**: what the living tensors occupy. And there is the memory **reserved**: what the framework is holding from the device, in use or not. Reserved is never less than allocated, and is often a great deal more.

The first lesson is immediate. NVIDIA's monitoring tool, the one everybody watches, which is called NVIDIA S M I, sees what the framework holds and cannot see what the tensors occupy. PyTorch's notes: "the unused memory managed by the allocator will still show as if used". The monitor does not tell you what your model needs.

Now the rules by which the pool is run. They are in the allocator's source, most of them stated at its head, and each is perfectly sensible. PyTorch calls the things in its pool blocks; we have blocks enough already, and I shall say pieces. When a request arrives, find the smallest piece in the pool that will fit it. If that piece is larger than the request, it may be split: serve the request from one part and keep the remainder in the pool. If nothing in the pool fits, ask the device for a new piece. And when a piece is given back, if its neighbour from the same original piece is free as well, join them together again.

Let me walk those rules to a death, slowly.

The cast. The pool. The device's memory, which this training run has nearly filled. And one layer of a model, which at each step needs two tensors, a smaller and a larger.

The first step of training. The layer asks for its smaller tensor, of forty megabytes. The pool is empty, so it asks the device, and gets a piece of forty. Then the layer asks for its larger tensor, of sixty-four, and the pool gets a piece of sixty-four. At the end of the step both tensors are discarded. Both pieces stay in the pool. So far, admirable: at the next step the same pieces will be used again, and the device need not be troubled.

The next step. But at this step the batch is a little larger. Perhaps one sequence more; perhaps the sequences are longer. Every shape has grown slightly.

The layer asks for its smaller tensor, which was forty megabytes and is now forty-eight. The piece of forty is too small. The smallest piece in the pool that fits is the sixty-four. So the pool splits it. Forty-eight are in use; sixteen remain, free.

Then the layer asks for its larger tensor. It was sixty-four last time. It is seventy-two now. The pool has a free forty and a free sixteen, and neither will do. So it asks the device for a new piece of seventy-two.

Now do that for layer after layer. Every layer leaves behind a sliver of sixteen megabytes, and an old piece of forty which nothing now fits. A model of fifty layers could leave fifty slivers: eight hundred megabytes of free memory, and not one piece of it larger than sixteen.

Somewhere along the way, the device has no more to give. A request for seventy-two megabytes arrives, and fails.

The pool has a last resort, and the source describes it: give back to the device every piece in the pool that is wholly unused, and try again. The old forties are whole, and they go back, and that buys a few layers more. But the slivers are not whole pieces. Each one is the tail of a piece whose head is still in use. They cannot be given back. The source has a comment at exactly this point, and it reads like an epitaph: the only memory remaining in the pool "is split from a larger block that is partially in-use."

So the run dies, and it prints a message, and now you can read that message. It says how much it tried to allocate. It says how much the device has, and how much of that is free, which is next to nothing. It says how much is allocated by PyTorch. And then comes the line to look for: how much "is reserved by PyTorch but unallocated."

*So that is why a training run dies with memory apparently free.* The memory is free. It is free in pieces, no piece is large enough, and the pieces can neither be joined nor given back, because every one of them is tied to a neighbour that is still in use. The name for this condition is **fragmentation**. And it is the rule of this chapter with one word changed: you are billed for the bytes you *hold*, not for the bytes you use.

I have not invented the mechanism, sir. It is PyTorch's own account of the matter, in its notes, and its own example is a batch that changes size in inference; the mechanism does not care which workload it kills. A batch goes from one size to the next size up. The new tensors fit into the pieces left by their predecessors, but not exactly, "leaving unusable free slices of memory at the end of these segments"; and with a model of fifty layers and more, the notes say, the pattern might repeat fifty times and more, "creating many slivers".

What is to be done? Three things, and the order of preference is mine.

The first is to keep the shapes fixed. If every step asks for exactly the sizes the last step asked for, every request finds a piece that fits it exactly, and nothing is ever split. The notes say the allocator "works well when the program makes many requests of exactly the same size". So one pads the batches to a small number of fixed sizes. You will notice that this is the third time fixed shapes have been the answer. A captured graph required them, in our last chapter. So did an engine's graphs for each size of batch. And now the allocator.

The second is a setting the error message itself recommends, called *expandable segments*, which the notes still mark as experimental. With it, the allocator keeps one region that it lengthens as needed, where before it kept many separate pieces; so that what is freed lies together and can be joined.

The third the notes call a last resort: a limit on the size of piece that may be split at all.

And one thing that helps less than people hope, though it is the first thing everybody tries. There is a call named *empty cache*, which gives the pool's unused pieces back to the device. But only whole pieces. In the middle of a step, with the slivers held fast by their neighbours, it recovers nothing; PyTorch's own reference says that the call "doesn't increase the amount of GPU memory available for PyTorch", and adds that it may help with fragmentation in certain cases. Between two steps, when every tensor has been discarded and every piece is whole again, is such a case.

A caution, lest I leave you seeing fragmentation everywhere. Many a run that dies for want of memory has simply run out of it. The first cause PyTorch lists is the dullest: holding on to things. Add each step's loss to a running total, without first turning it into an ordinary number, and you keep alive the whole history of every step. So when a run dies, compare the two amounts. If the memory allocated is close to all the device has, you are full, and no setting will save you. If the memory reserved stands far above the memory allocated, you are fragmented. The message gives you both figures; it is a pity not to read them.

How much a training step must truly hold, and for how long, is a debt I issued in our first chapter and renew here. It falls due in the ninth, when we run the step backwards.

## Part Five -- Pages

Inference has the same disease, and has it worse, and its cure is the more interesting.

In our second chapter I spoke of the stored context that every request being served must keep. It has a name in the trade, which it is time you had: the **K V cache**, K for keys and V for values, the two quantities that each layer of the model stores for every token it has seen, so that it need not compute them again. It grows by one token's worth at every step of decoding. And nobody knows, when a request arrives, how long it will run.

The authors of the engine called vLLM, whom we met last chapter, published the figures for one model of thirteen billion parameters. The K V cache of a single token takes eight hundred kilobytes. That model may run to two thousand and forty-eight tokens. So one request's K V cache may come to one point six gigabytes; and it may stop at a twentieth of that.

The older engines dealt with this in the obvious way. They reserved memory for every request in advance; at the simplest, one unbroken region large enough for the longest the request could possibly become. The vLLM authors measured three such ways of reserving. Under them, only between twenty and thirty-eight percent of the memory given over to K V caches was, in their words, "used to store the actual token states". The rest was held and empty.

They name the two ways memory is lost, and the names are worth having, for they apply to the last part as well. **Internal fragmentation** is waste inside what has been reserved: a region big enough for two thousand tokens, holding two hundred. **External fragmentation** is waste between reservations: free memory in pieces of the wrong sizes, which is exactly what killed our training run.

Their remedy is one you know from operating systems, and they say so. Cut the K V cache into blocks of a fixed size; sixteen tokens to a block is the engine's default. Let a request hold its blocks wherever blocks happen to be free; they need not be together. And keep for each request a small table, the **block table**, which says where each of its blocks is. First block: there. Second block: over there. It is paging, and the authors call their arrangement PagedAttention, written as one word. In their own words: "one can think of blocks as pages, tokens as bytes, and requests as processes."

See what it buys. Every block is the same size, so any free block will serve any request, and external fragmentation is abolished outright. A request wastes at most the unfilled end of its last block, so internal fragmentation is under one block. The authors report ninety-six percent of the memory holding real tokens, where the older arrangements managed twenty to thirty-eight. More requests fit in the same memory. A larger batch can be served. And you remember from our second chapter what a larger batch is worth at decode, where a step is paid for chiefly in reading the weights, however many requests share it. The authors report from two to four times the throughput, at the same latency.

And now the question we came for. What does it cost?

It costs an indirection. The kernel that computes attention can no longer simply run along a request's K V cache from one end to the other. It must look in the table to find where a block is, and then go there. Reading memory at an address that was itself fetched from memory has a name: a **gather**. And we have, since Part Two, the means to price one.

A gather of single numbers at scattered addresses is the worst case we counted. Every thread's four bytes in a segment of their own; one byte used in eight moved; and the table to be read besides.

But a gather of *large* things is another matter. A block of sixteen tokens, for that model, is by my multiplication nearly thirteen megabytes. The blocks are scattered. But inside a block, the bytes lie side by side. So if the threads of a warp read side by side *along* a block, every read coalesces, exactly as in our first case. The only scattered step is the jump from the end of one block to the start of the next, once in thirteen megabytes. The vLLM paper has a sentence which is our Part Two applied by people with a system to build: "To ensure coalesced memory access, we assign a GPU warp to read each block."

So here is the rule for a gather, sir. You pay one scattered start for each thing you gather. Whether that matters depends on how large the thing is, beside thirty-two bytes. Gather things of megabytes and the starts vanish in the bill. Gather things of four bytes and the bill is multiplied by eight. And arrange, always, that the threads of a warp run *along* the thing gathered, and never one thread to each thing. The same holds on the training side, wherever a model looks up the rows of an embedding table by token: a row is thousands of numbers long, and it is cheap to fetch exactly so long as the warps run along it.

And yet the measured cost of paging was not nothing, and the authors printed it. Their kernel took between twenty and twenty-six percent longer over attention than the kernel of an established engine, Faster Transformer, reading an unbroken cache; and they say where the time went: "accessing the block table, executing extra branches, and handling variable sequence lengths". I must attach three cautions. That was the kernel of two thousand and twenty-three, and the engine's own documentation now says that the description no longer matches its code. It is the cost on the attention kernel alone, and the other kernels of a step are untouched. And it was measured against one competitor.

But as the price of an idea, it stands. A fifth to a quarter on one kernel, to have ninety-six percent of the memory in use where there had been under two fifths at best.

*So that is what a paged K V cache costs.* An indirection is a trade. It pays in a table to be read, and in branches, to stop paying in bytes held. And the authors themselves say where the trade goes the other way: in training, where shapes are fixed and memory can be laid out in advance, their technique "may rather degrade the performance".

The gather has not finished with us. We shall meet its price again in our tenth chapter, on decoding, where it is paid at every token.

## Part Six -- Across the Bus

The last shelf is the host's, and it lies across a bus some fifty times slower than the device's own memory.

Both of NVIDIA's guides draw the conclusion, and the best practices guide marks it as of high priority: minimize the transfer of data between host and device, "even if it means running some kernels on the device that do not show performance gains". That is a remarkable sentence. It says: once your data is on the device, keep it there, and do on the device even the work the host could do as well, sooner than carry the data back across the bus.

The second rule is that one large transfer beats many small ones, "because of the overhead associated with each transfer". The vLLM authors met that rule from the wrong side, when they tried moving blocks out to the host and back: with small blocks, they report, the "numerous small data transfers" wasted the bus.

Now I owe you a debt from our last chapter. I told you there that memory on the host can be *pinned*, or page-locked, and that a copy from ordinary memory is in fact two copies. Here is why.

Ordinary memory on the host is **pageable**. You know what that means: the operating system is free to move it about, or to write it out to disk, behind the program's back. And a device cannot be told to read from a place that may not be there when it looks. So the driver does not let it. Mark Harris, writing on NVIDIA's developer pages in two thousand and twelve, describes what the driver does when asked to copy from pageable memory: it "must first allocate a temporary page-locked" array, "copy the host data to the pinned array, and then transfer the data from the pinned array to device memory".

Two copies. One from host memory to host memory, made by the host's processor. Then one across the bus. Pinned memory is memory that the operating system has promised not to move, so the device may read it where it lies: one copy. And there is the second advantage, which is the one our fourth chapter needed. Only a copy from pinned memory can be made asynchronously. From pageable memory, the current guide says, an asynchronous copy still works, but it "will revert to a synchronous behavior which will not overlap with other work." The host waits.

How much faster is the pinned copy? I shall give you the honest answer, which is that it depends on the host. Harris measured two machines. On a laptop, pinned transfers were more than twice as fast. On a desktop with a quicker processor, they were faster, by my division, by about a seventh. Harris's guess, and he calls it one, is that the quicker processor makes the host's own copy cheaply; and the host's own copy is what pinning saves. There is no one ratio, and anybody who quotes you one is quoting a machine.

And pinning has a price. Memory the operating system may not move is memory it cannot manage. The best practices guide: "Pinned memory should not be overused", because it "is a scarce resource"; and the act of pinning is itself "a heavyweight operation". So one pins the buffers that travel, and no others. In a training loop the data loader will do it for you, in a thread of its own, if asked. And PyTorch's tutorial on the subject warns against the obvious improvement: to pin a tensor yourself, just before sending it, gains nothing, because you are asking Python to perform "an operation that CUDA will perform anyway".

One last piece of furniture, and I shall be brief, because in our two workloads you will rarely touch it. The device has virtual memory too. Under the name **unified memory**, a program may allocate memory with a single address that is good on the host and on the device alike. The pages themselves live on one side or the other; and when the side that does not have a page touches it, there is a page fault, as on Linux, and the page is moved across. It even permits a program to allocate more than the device holds.

It is a real convenience, and you should know what it is made of. The guide is candid: "data movement still takes place". Moving a page "can be an expensive operation", and the work grows with the size of the page; and the device prefers large pages, of two megabytes. I found no figure for the cost of a fault on NVIDIA's pages and I offer none. But the principle needs no figure. Unified memory does not abolish the bus. It hides the bus, and sends the bill later.

## The Bill

The account, sir.

A device keeps its bytes on five shelves. Registers, private to a thread and free to reach. Shared memory, private to a block, small, on the chip, and carved from the same two hundred and fifty-six kilobytes as the L one cache. The L two cache, shared by the whole card. Global memory, where nearly everything lives and which the roof of our second chapter measures. And the host's memory, across a bus some fifty times slower than the device's own.

Global memory is fetched in transactions of thirty-two bytes, and a warp's thirty-two reads are coalesced into as few transactions as their addresses allow. Side by side: four transactions, nothing wasted. Eight apart or more: thirty-two transactions, seven bytes in eight wasted. Neighbouring threads must read neighbouring memory. That is why blocks are multiples of thirty-two, why one keeps a structure of arrays, and why a warp runs along a row and never down a column.

Shared memory is the cache you run yourself. Fetch into it in the order that coalesces; wait at the barrier until every thread has done its fetching; then compute from it in any order you please, minding only that thirty-two threads do not all land in the same bank. Those two repairs, and no others, took one kernel from twelve point eight gigabytes a second to a hundred and ninety-nine.

Memory is held as well as reached. A framework keeps a pool, and splits its pieces, and when shapes vary the pool fills with slivers that can be neither joined nor returned: a run dies with memory reserved and unallocated. A serving engine that reserves each request's K V cache ahead of need wastes most of it; one that keeps it in pages wastes almost none, and pays for the indirection with a fifth or a quarter more time in one kernel. A gather costs one scattered start for each thing gathered; make the things large and run the warps along them.

And across the bus: move little, move it in large pieces, and move it from pinned memory, since from any other kind the copy is made twice and the host must wait for it.

In bytes and operations, then. Not one operation in this chapter was arithmetic. Every price was a price in bytes: bytes moved that nobody wanted, bytes held that nobody was using, bytes copied twice. You are billed for the bytes you move and the bytes you hold, and never for the bytes you use.

The reading. NVIDIA's best practices guide, the chapter on memory optimizations: the measurements I have quoted are there, with their kernels, and it is the best twenty-five pages on this subject that I know. The programming guide, on shared memory and on the barrier, and in the current edition its section on coalescing. PyTorch's note called "CUDA semantics", the part on memory management, for the allocator and the story of the slivers. The paper by Kwon and others, "Efficient Memory Management for Large Language Model Serving with PagedAttention", of two thousand and twenty-three, for the paged K V cache and its price. And Mark Harris, "How to Optimize Data Transfers in CUDA C and C plus plus", on NVIDIA's developer pages, for the two copies.

At the desk you will find the shelves drawn, and their sizes set out; a warp's reads counted segment by segment in each pattern; an allocator's pool followed, piece by piece, to its death; and a block table followed to memory. At the bench there are two labs for the device and two for the pencil. One device lab times reads that are coalesced, strided and gathered against the roof. The other makes a fragmentation in a real pool, on purpose, and diagnoses it.

We have now the whole of the machine: how it executes, how it is launched, and where it keeps its bytes. Next time we begin on what it computes, and we begin with everything that is not multiplication. Here is the question to take away. Thirty-two thousand threads have each one number, and the sum of all of them is wanted. No two threads may safely write to the same place at once. How do they add?

Mind where the bytes are, sir.

*-- End of Chapter Five.*
