# Chapter Seven -- The Solved Problem

*Warp and Weft -- An Audio Course in GPU Programming*

## Three Lines

Good day, sir.

I left you with a question. A matrix multiplication can be written in three lines, and those three lines will be correct. What is it that the rest of a vendor's library is doing?

The short answer is that the three lines get the arithmetic right and the bytes wrong, and that the rest of the library is about the bytes. The long answer is this chapter.

Two debts fall due in it. In our second chapter I billed one multiplication twice. Done carelessly, it stood at an operational intensity of one half. Done with care, it stood at the width of the matrix divided by three. And I said that the road from the one to the other belonged to a later chapter. This is the chapter. Then in our fifth I showed you a pattern: a block copies a tile into shared memory, waits at the barrier, and works from the copy. I said you would meet it again, applied to tiles of two matrices. You are about to.

We shall climb in three steps. The careless kernel, which is the three lines. The tiled kernel, which is the one every tutorial teaches, NVIDIA's included. And the library's kernel. At each step I shall ask the same two questions: how many bytes did it ask memory for, and where does that put it under the roof? Then the tensor cores, which I have owed you since the second chapter. And then the question the title begs: if this problem is solved, what precisely is left?

One word first. The trade calls this operation **GEMM**. It is the name given to general matrix-matrix multiplication by the standard set of linear algebra routines, the BLAS, and you will find it in every vendor's documentation. I shall say matrix multiplication, and GEMM where a source does.

## Part One -- The Careless Kernel

NVIDIA's programming guide prints both of the kernels we need, a few pages apart, and I shall follow it, since it is the text everybody learns from.

The first is the three lines. The launch gives every element of the result its own thread. That thread has a row number and a column number, and its whole task is one sum. It walks along its row of the first matrix and down its column of the second, multiplying as it goes, and adding each product into a running total, which it keeps in a register. When it reaches the end it writes the total to the result. That is all.

It is correct. And every thread is independent of every other, so there is no race, no barrier, none of our last chapter's difficulties. As a piece of parallel programming it is beyond reproach.

Now bill it. The guide's matrices are in single precision: four bytes a number. For each step of its walk a thread asks global memory for two numbers, which is eight bytes, and does one multiplication and one addition with them. Two operations for eight bytes. An operational intensity of one quarter.

That is the careless bill of our second chapter. There I had the numbers in half precision, two bytes apiece, and it came to one half; the kernel is the same, and so is the fault. The guide states the fault itself: the first matrix is read from global memory as many times over as the second is wide, and the second as many times over as the first is tall. Every number is fetched afresh by every thread that wants it. For a matrix four thousand wide, each number is carried from memory four thousand times.

Where does one quarter stand? Take the H one hundred of our second chapter. For ordinary single-precision arithmetic its maker prints sixty-seven teraflops, and for memory bandwidth three point three five terabytes a second. Divide the one by the other, and by my division the ridge point for this kind of arithmetic is twenty operations per byte. The careless kernel offers one quarter. It is at the bottom of the slope, eighty times short of the ridge, and the roof permits it less than one teraflop of the sixty-seven.

I must enter one qualification, and it will follow us through the chapter. The bill I keep counts what the threads ask of global memory. The roofline, as its authors defined it, counts only the bytes that actually travel from the memory chips, after the caches have had their chance to answer. And on the device there are caches between: the L one and the L two of our fifth chapter. So a request need not become a journey.

Will a cache rescue the careless kernel? NVIDIA's guide to best practices, discussing a kernel of this kind, is not encouraging about the nearer of the two. When many warps run on the same multiprocessor at once, as they generally do, a line fetched for one turn of the loop, it says, "may easily be evicted from the cache" before the next. That is said of the L one, the cache nearest the threads. Of what the L two does for such a kernel the guide says nothing. So a cache may help, and it cannot be counted on; what it does on a given card is a thing to measure, and one of this chapter's labs is written to measure it. One quarter is the bill if nothing is filtered. It is the bill the kernel deserves.

## Part Two -- The Tile

The repair is the pattern of our fifth chapter, and the reasoning runs so.

Why is each number fetched four thousand times? Because four thousand threads want it, and no thread can see what another has fetched: a register is private. But shared memory is not private. It belongs to a block. If the threads of a block could agree to fetch each number once, and put it where all of them can reach it, the block would pay once for what its threads now pay for severally.

Which numbers do the threads of a block have in common? Give a block a square of the result to compute. In the guide's kernel the square is sixteen by sixteen, one element to a thread, two hundred and fifty-six threads. The sixteen threads along one row of that square all want the same row of the first matrix. The sixteen threads down one column all want the same column of the second. So the block as a whole wants sixteen rows of the first matrix, at their full width, and sixteen columns of the second, at their full height. Call them the block's two bands; the literature of the host would say panels.

The bands are far too large for shared memory: a band is sixteen numbers one way and four thousand the other. So the block takes its bands a square at a time: sixteen by sixteen from the one band, and the matching sixteen by sixteen from the other. Each such square is a tile, and taking the work a tile at a time is called **tiling**. The older literature, written for the host and its caches, calls the same thing **blocking**, and so, in one sentence, does the guide. I shall say tiling, since on the device the word *block* is spoken for.

Let me walk it, and slowly, because the order is the whole of it.

The cast, before anything moves. One block of two hundred and fifty-six threads, arranged sixteen by sixteen. Each thread owns one element of the result, and keeps a running total for it in a register, which begins at zero. Two arrays in the block's shared memory, each sixteen by sixteen: one to hold a tile of the first matrix, one to hold a tile of the second. And the two bands, out in global memory.

First move: the load. Each thread fetches one number of the current tile of the first matrix, the one at its own position in the square, and sets it down at that position in the first shared array. Then it does the same for the second matrix and the second array. Two hundred and fifty-six threads, two numbers apiece. Both tiles are now in shared memory, and each number in them was fetched exactly once.

Second move: the barrier. Every thread waits until every thread has arrived. The guide's comment on this line reads: "Synchronize to make sure the sub-matrices are loaded before starting the computation".

Third move: the multiplication. Each thread takes its own row of the first tile and its own column of the second, sixteen numbers of each, out of shared memory. It multiplies them in pairs and adds the sixteen products to its running total. Notice what the thread is reading. Fifteen of the sixteen numbers in its row were fetched by other threads. That is the cooperation, and it is why the barrier had to come first.

Fourth move: the barrier again. The guide's comment: "Synchronize to make sure that the preceding computation is done before loading two new sub-matrices of A and B in the next iteration".

Then the block steps along its bands to the next pair of tiles, and does the four moves again. Load, barrier, multiply, barrier. For a matrix four thousand wide, some two hundred and fifty times. And at the last, each thread writes its one total to the result.

Two barriers, and each guards against a different accident. The guide has names for accidents of this sort, and I shall fit them to ours. Each name says what ought to happen. Without the first barrier, a thread may begin multiplying while a neighbour has not yet set its number down: it reads a cell before the write it was waiting for. The read ought to come after the write, and so this is a **read-after-write hazard**. Without the second, a thread that has finished its sixteen products may go on to the next load, and overwrite a cell that a slower neighbour has not yet read. The write ought to come after the read: a **write-after-read hazard**. Either way some thread multiplies by a number from the wrong tile, and nothing announces it.

I can report this from the bench, and not only from the page. The bench's kernels can be tried on an ordinary processor, with each thread of a block a real thread and the barrier a real barrier. Run so, the tiled kernel agrees exactly with the careless one. With either barrier taken out it went wrong, and wrong almost everywhere. On a device the same sabotage awaits its run; and a race, as we learned last time, is under no obligation to show itself.

Now the bill. In one round of the four moves, each thread fetched two numbers from global memory: eight bytes. And it did sixteen multiplications and sixteen additions: thirty-two operations. Thirty-two operations for eight bytes is an intensity of four. The careless kernel stood at one quarter. The gain is a factor of sixteen, which is the width of the tile, and the reason is plain. Every number fetched is now used sixteen times, by sixteen threads, where before it was used once.

So here is the rule, and it is the chapter's first. *In single precision, the intensity of the tiled kernel is the width of its tile divided by four.* In half precision, where a number is two bytes, it is the width divided by two. The arithmetic has not changed by one operation. What changed is how many times each byte is used once it has been brought. Bring a byte once, and use it many times: that is the whole of tiling.

The guide to best practices has kernels of its own on this pattern, and says of them where the gain does not come from: "Note that the performance improvement is not due to improved coalescing in either case, but to avoiding redundant transfers from global memory."

## Part Three -- How Wide a Tile

Four is better than one quarter. Is it enough?

The H one hundred's ridge point, for this arithmetic, was twenty. The guide's tile of sixteen gives four. So the kernel the tutorial teaches as the careful one is still on the slope: still memory bound, by a factor of five. The roof permits it some thirteen teraflops of the sixty-seven.

Very well: widen the tile. The rule says a tile of eighty would reach twenty. And here the tutorial's design runs into a wall from our third chapter. It gives one thread to each element of the tile, and a block may hold at most a thousand and twenty-four threads, which is thirty-two by thirty-two. A tile of thirty-two gives an intensity of eight. That is the best this design can do on any card: eight, where this card wants twenty.

Notice that the limit is not shared memory. Two tiles eighty wide are some fifty kilobytes, and a block on this generation of device may have over two hundred. The limit is the rule of one thread, one element. To go wider, a thread must be responsible for more than one element of the result. It must keep several running totals in its registers, and not one. Hold that thought; it is the door to the library.

But first let me pay the debt properly, because we now have what is needed.

The careful bill of our second chapter supposed that every number crossed from memory exactly once. For a tiled kernel that would need a tile as wide as the matrix: the whole problem held close at hand at once. Neither the registers nor shared memory will hold a matrix four thousand wide. So the width of the matrix over three was a ceiling and not a destination. I said then that a real kernel approaches it and does not arrive.

What a real kernel can reach is set by how much it can hold close. This is old knowledge, older than the device. I read the classical analysis of blocked matrix multiplication in a set of Berkeley lecture notes of nineteen ninety-six. In it, the operations done for each fetch grow as the square root of the size of the fast memory. And the notes cite a theorem of Hong and Kung, of nineteen eighty-one, that no blocking of this algorithm does better than that order. The square root, because a tile is a square: to double its width you must hold four times as much.

And here is the part of the answer that I think matters most. The kernel does not need to arrive. Under the roof, intensity is worth something only up to the ridge point. Past it the kernel is compute bound, the memory has stopped being the limit, and a wider tile buys nothing. So the task was never to reach the width of the matrix over three. It was to pass twenty.

The authors of the roofline remark on dense matrix problems in particular. They say that there are kernels whose operational intensity grows with the size of the problem, and they name dense matrices among them. And they give the advice in a sentence: "The advice is generally to improve operational intensity of the kernel before other optimizations."

That, then, is the road from one half to the width over three. It is tiling. Each widening of the tile is a step along it. And one walks it only as far as the ridge point of the machine in hand.

## Part Four -- What the Library Does

Now the library. And I must say at once which library, because the obvious one will not tell us.

The library a program actually calls is cuBLAS, NVIDIA's implementation of the BLAS. Its documentation says what its multiplication promises, and nothing of what its kernels look like inside. Of how it picks one, it says little more than that it will "Apply Heuristics to select the GEMM algorithm". But NVIDIA publishes a second library, in source: CUTLASS, a collection of the parts from which such kernels are built, with a document on how it is done. So what follows is the CUTLASS account of a kernel of the library's grade. I think it a fair guide to the species. I cannot tell you that it describes cuBLAS line for line, and nor does NVIDIA.

The idea is our door of a moment ago, walked through. The tutorial tiled once: at the step from global memory into shared memory. But a byte takes two more steps before it is multiplied. From shared memory it goes into a warp's registers; and from the registers it goes to the arithmetic. CUTLASS tiles at each of the three.

The outermost is the **thread-block tile**: the part of the result that one block computes, with the tiles of the two inputs that it brings from global memory into shared memory. This is the tutorial's tile, and it obeys our rule. CUTLASS gives the motive in our own terms: "A larger threadblock means fewer fetches from global memory, thereby ensuring that DRAM bandwidth does not become a bottleneck." DRAM is the memory chips: our global memory.

Inside it is the **warp tile**: the share of the block's tile that one warp computes. The warp fetches its share of the two input tiles out of shared memory into its registers, and keeps in its registers the running totals for its share of the result. Remember the warp tile. It is the unit the tensor cores will work on, when we come to them.

And inside that is the **thread tile**. Here is the departure. Each thread holds a small rectangle of running totals in its registers, and not one total. CUTLASS, like the rest of the trade, calls a running total an **accumulator**. The thread fetches a few numbers of each input, and multiplies every one of the first by every one of the second, each product going to its own accumulator. Four numbers of the one and four of the other are eight fetches and sixteen products. CUTLASS calls it an accumulated outer product. And so the reuse that the tile bought at the first step is bought again at the last: each number a thread holds is used several times before it is let go.

Three tiles, one inside another, one for each step. Global memory to shared memory. Shared memory to registers. Registers to the arithmetic. That is the structure, and the rest is consequence.

How wide does it get? The CUTLASS documentation prints an example, in its account of a profiler. It names no card, so I take from it only the shape of the kernel: for single precision on the ordinary arithmetic units, which NVIDIA's own documents call CUDA cores, a thread-block tile of a hundred and twenty-eight by a hundred and twenty-eight. By our rule that is an intensity of thirty-two. The tutorial's kernel gave four. The H one hundred wanted twenty. And by my reading of the same example's settings, that tile is computed by eight warps. Eight warps are two hundred and fifty-six threads. The tile is some sixteen thousand accumulators. Sixteen thousand among two hundred and fifty-six is sixty-four apiece, where the tutorial's thread had one.

Now the consequences. They come as a chain, and each link is a sentence of the CUTLASS document.

Recall the division of our third chapter: thirty-two registers to a thread fill a multiprocessor, and sixty-four fill half of it. A thread with sixty-four accumulators has spent its sixty-four before it has kept anything else. "The accumulator elements typically occupy at least half a thread's total register budget." Recall from our third chapter that registers are one of the four budgets of occupancy. So: "Consequently, occupancy -- the number of concurrent threads, warps, and threadblocks -- is relatively low compared to other classes of GPU workloads." And recall what occupancy was for. The multiprocessor hides a wait for memory by turning to another warp. With few warps resident there is nobody to turn to. "This limits the GPU's ability to hide memory latency and other stalls by context switching to other concurrent threads within an SM."

So the kernel must hide its own waits. "To mitigate the effects of memory latency, CUTLASS uses software pipelining to overlap memory accesses with other computation within a thread." **Software pipelining** means that the fetch for the next round is under way while the arithmetic of this round is done. The bytes in flight need somewhere to land, and so everything is kept twice, which the document calls **double buffering**. Two tiles in shared memory: one being worked from, the other being filled for the next round. And likewise two sets of registers within a warp.

Compare the tutorial. It loads, stops at the barrier, multiplies, stops at the barrier. While it loads, no arithmetic is done. While it multiplies, nothing is fetched. The library overlaps the two.

A third thing. When the multiplying is over, the result is sitting in the registers of the threads, in whatever arrangement suited the multiplying. CUTLASS: "The mapping of logical elements in the output tile to each thread is chosen to maximize performance of the matrix multiply computation but does not result in efficient, coalesced loads and stores to global memory." So there is a closing phase with a name of its own, the **epilogue**: "The epilogue is a separate phase in which threads exchange data through shared memory then cooperatively access global memory using efficient striped access patterns." That is the coalescing of our fifth chapter, arranged for on the way out. The tutorial needed none of it, because each of its threads owned one element and simply wrote it.

And a fourth, which is a warning against what I have been saying. I have talked as though a wider tile were always better. CUTLASS, in the sentence that follows its praise of large tiles: "However, large threadblock tiles may not match the dimensions of the problem well." If the result is small, a few large tiles make a few blocks, and a few blocks cannot fill a device. "For small problems, however, there are too few threadblocks to efficiently occupy the entire GPU."

The remedy, when the result is small and the sum behind each element is long, is to divide the long sum among several blocks, each taking a stretch of it, and to add their partial results afterwards. The name is **split K**, K being the letter the trade gives to that third dimension. You will recognise what the adding afterwards is. It is a reduction, our last chapter's subject, turning up inside the multiplication. And you will recognise the question it raises, about the order of a floating-point sum. cuBLAS answers it in its documentation: "When this type of algorithm is chosen by the cuBLAS heuristics or explicitly by the user, the results of each split is summed deterministically into the resulting matrix to get the final result."

So a library is not one kernel. It is many, and a rule for choosing among them. On older cards cuBLAS let a caller pick among two dozen numbered algorithms. On the newer, its documentation says, that choice has no effect: the library decides.

One more name, for use next time. On the Hopper generation, which is the H one hundred's, CUTLASS goes a step further, and divides the warps of a block into two kinds: some that only fetch, and others that only multiply, the two signalling one another as buffers fill and empty. It calls this *warp specialization*. I shall not walk it today. It returns next time, and will have its beat there.

## Part Five -- Tensor Cores

Everything so far could have been said of the ordinary arithmetic units. Now the special ones.

In our second chapter I read you two figures from the H one hundred's sheet: sixty-seven teraflops for ordinary single-precision arithmetic, and one thousand nine hundred and seventy-nine for half precision on the tensor cores. That second figure is marked, you may recall, as counting sparsity; so this course takes half of it, and says each time that the halving is its own reading. Even halved, it is some fifteen times the ordinary figure. Not all of that is the tensor cores: the numbers are half the size as well. NVIDIA's own table for the A one hundred, the card before, puts its tensor cores at eight times the ordinary units on single-precision numbers, and at sixteen times on half precision. What is a tensor core, that it should do that?

NVIDIA introduced them with the V one hundred, in two thousand and seventeen, and described them then as programmable units for matrix multiplication and accumulation. A tensor core does not multiply two numbers. It takes small matrices whole, multiplies two of them, and adds the product to a third, as one operation. On the V one hundred, by that description, the matrices were four by four. The trade's name for the operation is **matrix multiply-accumulate**, shortened to M M A. I give the four by four as NVIDIA gave it for that card. For later generations I have found no such statement, and shall not make one.

What matters to a programmer is how the thing is addressed, and here our third chapter earns its keep again. The tensor cores are not driven by a thread. They are driven by a warp. The programming guide calls the interface the **warp matrix functions**, which you will see abbreviated W M M A, and says of them: "This requires co-operation from all threads in a warp." In the form of the guide's own example the whole warp, thirty-two threads together, presents a tile of sixteen by sixteen from each input, and receives sixteen by sixteen accumulators.

And where is such a tile kept? In the registers of the thirty-two threads, a piece in each. The guide's word for a tile so held is a **fragment**: "An overloaded class containing a section of a matrix distributed across all threads in the warp." Which thread holds which element? You are not told, and may not ask. "The mapping of matrix elements into fragment internal storage is unspecified and subject to change in future architectures." A kernel loads a fragment from memory, multiplies fragments, stores a fragment back, and never asks which element is where.

Set that beside the hierarchy of the last part, and it fits without a seam. The thread tile, the innermost level, is replaced by the warp's fragments, and the multiplying of every number by every other is done by the tensor cores, in one instruction. The outer levels stay as they were. The guide's own example multiplies one tile in one warp. NVIDIA's tutorial of two thousand and seventeen fetches every tile straight from global memory. They are tutorial kernels again, and what turns one into a library's kernel is the same list as before.

Which precisions? The guide's table has half precision, with accumulators in half or in single; an alternate sixteen-bit format, which NVIDIA writes B F sixteen; double precision; and eight-bit integers. And it has one more, which has consequences for anyone who trains or serves in single precision. It is **TensorFloat thirty-two**, written T F thirty-two. The numbers stay in single precision in memory. At the moment of multiplication each input is rounded to ten bits of mantissa, the significant digits of the number, where single precision keeps twenty-three. The products are formed without further loss. And the sum is accumulated in single precision. NVIDIA's account is that it is exposed only as a mode of operation of the tensor cores, and not as a type. Of the formats themselves, and what each costs in accuracy, there is a chapter to come.

How does a program reach all this? Two ways. It may call the warp matrix functions itself. Or it may call a library, which is what nearly everyone does. Of cuBLAS the documentation says: "It should be noted that the library will pick a Tensor Core enabled implementation wherever it determines that it would provide the best performance."

Now put the tensor cores under the roof, for this is where they bear on our thesis. They do not move a byte any faster. They raise the flat part of the roof, some fifteenfold on my reading of the sheet, and they leave the slope where it was. So the ridge point moves to the right: from twenty operations per byte, for the ordinary units, to about three hundred, which is the figure we carried through the second chapter. The faster the arithmetic, the more intensity it demands before it can be used. In half precision our rule gives the width of the tile over two. To reach three hundred, a square tile would have to be some six hundred wide.

No block holds that. Its accumulators alone would want more than five times the registers that the guide allows a block. The tensor-core kernel in the CUTLASS example -- again no card is named, and again I take only the shape -- has a thread-block tile of two hundred and fifty-six by a hundred and twenty-eight. The rule, extended at the desk to tiles that are not square, gives it some eighty-five operations per byte. That is short of three hundred. So here the tiles alone do not carry the kernel under the flat. If it is to get there, something else must be holding bytes close.

And I remind you of the qualification of the first part. My bill counts requests. The roof counts journeys. Between them is the L two cache, which the blocks share. A block's band of the first matrix is the very band that its neighbour along the row will ask for. CUTLASS arranges for this on purpose, by choosing the order in which blocks take up their tiles, and gives the reason: "To maximize reuse of data held in the last level cache, CUTLASS defines several functions to affect the mapping of threadblocks to logical partitions of the GEMM problem."

How much of the difference the cache makes up, and on which card, no source I have read measures, and I shall not guess. But the shape of the thing is clear, and it is our thesis in small. The arithmetic got an order of magnitude faster, and every part of the kernel that was about bytes had to get better to keep up.

## Part Six -- What Is Left to the Caller

So in what sense is this the solved problem?

In this sense: you will not write this kernel. Somebody has written it. CUTLASS says of its own parts: "When used to construct device-wide GEMM kernels, they exhibit nearly optimal utilization of peak theoretical throughput." Of cuBLAS I have no such sentence to read you; I have a division of my own, which I shall come to. You call it. When a training step multiplies a batch of activations by a matrix of weights; when its backward pass does two more multiplications of like size; when prefill does the same with the tokens of a prompt: that is the kernel that runs. It took a chapter to say what it does. It takes one line to use.

But *solved* is not *finished with*. Three things are left to the caller, and they are the same three for training and for serving.

The first is precision, and it is a switch you may not know you hold. In PyTorch, the use of T F thirty-two for matrix multiplication has been off by default since version one point twelve, and for convolutions it is on. PyTorch's documentation times one multiplication both ways: two matrices of ten thousand two hundred and forty square, on an A one hundred. Sixteen thousandths of a second with the mode on; a hundred and ten thousandths with it off. About seven times faster, it says, with a relative error, measured against double precision, about two orders of magnitude larger. And then it adds a caution, which I give you in substance because it is our second chapter in a sentence: the ratio will differ from one generation of hardware to another, since it depends on such things as the ratio of memory bandwidth to compute.

And here is the division I promised. That multiplication is some two million million operations. Done in a hundred and ten thousandths of a second, with the mode off, that is about nineteen and a half teraflops. And nineteen and a half teraflops is the peak that NVIDIA's table prints for the A one hundred's ordinary single-precision arithmetic. The note does not say how its times were taken, and two figures are a thin thing to divide. But on that showing the library's kernel was at the flat of its roof, which is where the tutorial's kernel could not get.

For training, NVIDIA's own study, of two thousand and twenty-one, reported that every one of the dozens of networks it tried matched its single-precision accuracy. That is the maker's study of the maker's feature, and should be weighed as such. For serving, a model held in single precision is subject to the same flag; one held in half precision is not, and by the default of cuBLAS it has had the tensor cores all along. The point for today is narrower than either. The same call, on the same card, with the same matrices, is one of two different kernels, according to a flag set somewhere else in the program.

The second is reproducibility. Will the same multiplication give the same bits twice? cuBLAS promises it, and the promise is worth hearing whole. "By design, all cuBLAS API routines from a given toolkit version, generate the same bit-wise results at every run when executed on GPUs with the same architecture and the same number of SMs." Count the conditions. The same version of the toolkit, which is to say of NVIDIA's software. The same architecture. The same number of multiprocessors. And the documentation adds a fourth: the guarantee is given while a single stream is active, and with several the library may choose differently.

Change the card, or the version of the toolkit, and a different kernel may be chosen; and if it is built as the CUTLASS kernels are, that means a different tile and a different split, and so a different order of addition. Our last chapter said what follows from that. Nothing is wrong. But a result that differs in its last bits between two machines is not evidence of a fault, and it is as well to know so before the day one goes looking.

The third is shape, and it is the largest. Everything in this chapter worked by one device: bring a byte once, and use it many times. The tile of sixteen used each byte sixteen times. That needs a multiplication with many uses in it, which is to say one that is large in all three of its dimensions. Not every multiplication is. The documentation of cuBLAS, advising on many small matrices, concedes that even with millions of them one will not reach the rate of one large one.

And the case that matters most to us we met in the second chapter. In a decoding step for a single request, each weight of the model is read once and used once. There is nothing to reuse. No tile, of any width, held on any shelf, can raise the intensity of a job that uses each byte once. That multiplication is not solved by anything in this chapter, and cannot be. It is helped only by being given more to do with each byte, which is to say more requests in the batch.

So that is what *solved* leaves. The multiplication that is large and square is solved. The one that is thin is at the mercy of the memory. And everything that is not multiplication, which was our last chapter's subject, is not touched at all.

## The Bill

Three kernels, one arithmetic. Two matrices multiplied is a fixed number of multiplications and additions, and none of the kernels we billed did one more or one fewer.

The careless kernel, in single precision, asked memory for eight bytes for every two operations: an intensity of one quarter. The tutorial's tiled kernel, with a tile sixteen wide, used each byte sixteen times: an intensity of four. It needs two barriers a round: the first so that nobody reads a tile half loaded, the second so that nobody loads over a tile still in use. The rule is the width of the tile over four in single precision, and over two in half. With one thread to each element the tile can be no wider than thirty-two, and the intensity no better than eight. The H one hundred, for that arithmetic, wants twenty, by my division. So the tutorial's careful kernel is still memory bound. The library's kernel, on the shape that CUTLASS prints, has a tile of a hundred and twenty-eight, which by the same rule is thirty-two, and would be past that ridge.

It got there by tiling three times over, once for each place where bytes can be held. A thread-block tile, from global memory into shared memory. A warp tile, from shared memory into registers. A thread tile within the registers, where each thread keeps many accumulators, and multiplies every number it holds of one input by every number of the other. And that had consequences, in a chain. Full registers. Low occupancy. Nobody to hide the waits. And so software pipelining: the next fetch under way during this round's arithmetic, with everything kept twice. Then an epilogue, to write the result out in coalesced order. And for results too small to fill the device, the long sum split among blocks and reduced afterwards.

The tensor cores are driven by the warp, on tiles held as fragments across the registers of its thirty-two threads. They raise the flat of the roof and leave the slope alone. So the ridge point moves out, from twenty to about three hundred; the tiles alone no longer suffice; and the L two cache, shared among the blocks, is called on to do part of the holding. The faster the arithmetic, the more of the kernel is about bytes.

And the debt. From one half to the width of the matrix over three, the road is tiling: bring a byte once, and use it many times. Nobody walks it to the end, because nobody needs to. One walks as far as the ridge point of the machine in hand, and stops.

The caller keeps three things. Precision: whether single-precision numbers may be rounded to ten bits of mantissa on their way through the tensor cores is a flag, and it changes which kernel runs. Reproducibility: the same bits are promised for the same toolkit, the same architecture, the same number of multiprocessors and a single stream, and for nothing wider. And shape: tiling pays only where a byte can be used many times, and a decoding step for one request uses each weight once.

The reading. NVIDIA's programming guide: the section on shared memory, for the two kernels, and the section on warp matrix functions, for the tensor cores. The CUTLASS document "Efficient GEMM in CUDA": short, and the best account I know of what a library's kernel is. The cuBLAS documentation, on reproducibility, on the numerical behaviour of its multiplication, and on tensor cores: three short sections, each worth its minute. NVIDIA's two articles, "Programming Tensor Cores in CUDA nine" and "Accelerating AI Training with NVIDIA T F thirty-two Tensor Cores". PyTorch's note on CUDA semantics, the part on TensorFloat thirty-two. And, for the classical theory, Goto and van de Geijn, "Anatomy of High-Performance Matrix Multiplication", whose first half does for the caches of the host what this chapter did for the shelves of the device.

At the desk you will find the two kernels; one block traced through two rounds of its four moves; each of the two hazards shown under a schedule that exposes it, and under one that hides it; the rule for a tile of any shape, proved; and the careless and the tiled bills set under the two roofs of our second chapter. At the bench there are two labs for the device and two for the pencil. One device lab times three multiplications, the careless, the tiled and the library's, against the device's own measured bandwidth. The other takes out a barrier, and counts what goes wrong.

That is the multiplication. Next time, the kernel this course was heading for from the start. Attention is, on paper, two matrix multiplications with a softmax between them, and you now know that each of the three is solved on its own: two by the library, and one by the single pass of our last chapter. Here is the question to take away. If every part is solved, why did it take a new kernel, written by hand, to make attention fast -- and what was wrong with calling the library twice?

Mind where the bytes are, sir.

*-- End of Chapter Seven.*
