# Chapter Fifteen -- A Kernel Read Whole

*Warp and Weft -- An Audio Course in GPU Programming*

## The Source and Nothing Else

Good day, sir.

I left you with a question, and it was the last. Given one attention kernel as an engine ships it, the source and nothing else, could you read it whole, forward and backward, from its launch to its last write, and say at every line which of these chapters you are in?

I have read one, and the answer is in two halves. At every move the kernel makes, yes: you know the chapter. At every line, no; and I shall tell you which lines, for that list is as much the answer as the rest. And there is a third thing, which I did not expect to be telling you in a last chapter. The source corrects me. Three things I told you in our eighth chapter, from the papers, are not the whole of what the code does; and one sentence of our seventh. I shall mend each as we reach it.

The kernel is the second of our eighth chapter's four: FlashAttention, in its second version, of two thousand and twenty-three, as its author's own package ships it today. It is not the newest. I counted the lines of the third and the fourth where they are published: the third's two main loops alone are more than twice the length of this one's two functions, and the fourth's two files more than eight times. This one's forward function is four hundred and forty-four lines, and its step backwards seven hundred and sixteen. It is published under a licence that lets the desk print it, and the desk prints about a thousand lines. Here I read you no code. I tell you what moves.

The multiplication is one call. Everything else is where the bytes are.

## Part One -- The Launch

Begin where our third chapter began: with the launch.

The grid has three dimensions: tiles of queries, by the sequences of the batch, by the heads. So one thread block serves one tile of the queries, of one head, of one sequence. A tile is a hundred and twenty-eight queries. A thread block is a hundred and twenty-eight threads, which is four warps. And the launch goes onto the framework's current stream, and the host returns at once: our fourth chapter.

Now the first thing no chapter taught. The launch has a third argument, which at the desk of our fourth chapter was a zero: the bytes of shared memory the thread block shall have. In this kernel shared memory is declared with no size at all, and sized at the launch. For a head dimension of sixty-four, without dropout, it is three tiles: one of the queries, one of the keys, one of the values, at two bytes a number. That comes to exactly forty-eight kibibytes, a kibibyte being one thousand and twenty-four bytes; and that is exactly the size from which, by the source's own test, a kernel must first be given leave. So this one asks. Our fifth chapter gave you the most a thread block may have; this is another line, below it, and I have read no page of the maker's that says where it comes from.

And now the first correction. In our eighth chapter I said of this kernel that its thread blocks are as many as the tiles of queries, so that one long sequence fills the device by itself. As shipped, the package does not rely on that. At every call without dropout the host does a sum: tiles of queries, times batch, times heads, set against the number of multiprocessors on the device. If the thread blocks would not nearly fill the device, it looks for a number of pieces to cut the keys into; and where that is more than one, it launches a different kernel, with a second kernel to join the pieces. That is the split K of our seventh chapter and our tenth, chosen by the host, at the call. By the source's own rule, on any device of more than ten multiprocessors, one head of one sequence of a thousand tokens does not reach the kernel I read at all.

So our example must be given a batch. A thousand and twenty-four tokens, a head dimension of sixty-four, half precision, as in our eighth chapter; and thirty-two heads, and sixteen sequences; no dropout, and no mask. Four thousand and ninety-six thread blocks.

And see whom each kernel serves. The forward kernel I read serves both workloads: a forward pass over a whole sequence is training's at every step, and it is the prefill of inference. The other kernel, which splits the keys, is inference's: the source's own comment says it expects few queries there, and that is decoding. Dropout, which is training's, changes the launch twice: the host skips its sum, for the split is not written for dropout, and the tile of keys is halved. And the step backwards is training's alone.

Our seventh chapter said that a library is not one kernel: it is many, and a rule for choosing among them. That was said of the vendor's multiplication. It is true of this.

## Part Two -- Forward

First the cast, and where each thing lives; for that is our fifth chapter, and it is most of the file.

In global memory: the queries, the keys, the values; and, to be written, the output and one number for each row. In shared memory: the thread block's tile of queries, and one tile of keys and one of values at a time. And in the registers of each thread: its share of a tile of scores; its share of the partial output; and, for each row it holds, a maximum and a sum. The partial output, the maximum and the sum are the three things our eighth chapter said a query carries; and they stay in the registers until the end.

Who does what? The four warps divide the queries. Each takes a quarter of the tile's queries against all of the keys. So within the loop no warp needs what another has computed; and between the kernel's two multiplications nothing that a warp has computed is set down in shared memory: the weights go from the registers straight to the tensor cores. That is the change our eighth chapter quoted from the paper, and in the source it is one line.

Now the order of events for one tile of keys. The kernel visits the tiles of keys last to first; the author's comment says why, and one of his reasons is that it might save a register. For each tile, eight moves, and I ask you to hear where the loads fall.

First. Wait for the loads already asked for, and then the barrier.

Second. Ask for this tile of the values; and do not wait.

Third. The first multiplication: the queries against the keys, on the tensor cores, into the scores.

Fourth. Wait again, and the barrier: the values have arrived, and every thread has done with the keys.

Fifth. Ask for the next tile of keys, to be written over the tile just used; and do not wait.

Sixth. The softmax, in the registers.

Seventh. The weights are converted from single precision to half.

Eighth. The second multiplication: the weights against the values, into the partial output.

Hear what that is. The values are fetched under the first multiplication. The next keys are fetched under the softmax and the second multiplication. The barrier is our fifth chapter's. The softmax is the online normalizer of our sixth chapter, which our eighth met as the online softmax; and our eighth chapter's four moves are all here: its first is my third, its second and third are inside my sixth, and its fourth is my sixth and my eighth. The conversion is our eleventh chapter: operands in sixteen bits, and sums in thirty-two. And asking early for what will be wanted later is the software pipelining of our seventh.

It is also the second correction. In our eighth chapter, following the authors of the kernel that came after, I told you this one loads a tile, waits at the barrier, multiplies, does the softmax, and loads the next. It does not. Its loads are asynchronous copies from global memory to shared memory: asked for early, and waited for later. I let you think such copies arrived with the generation of the H one hundred. They are in this kernel, written for the generation before; and so loads under arithmetic were not new in the kernel that came after. What stands of what I said: every thread takes its turn at every job, and the multiplication itself is synchronous.

And each of the two multiplications, sir, is one call to a helper; and inside the helper, one line. The multiplication is one call. Everything else is where the bytes are.

The softmax, as shipped, differs from my telling in three small ways, and each is instructive. On my reading of the mask's arithmetic, a row of the tile is spread across four neighbouring lanes of a warp; so its maximum is found by the warp shuffle of our sixth chapter, among those four. The sum is not joined so: each of the four keeps its own piece until the very end, and the author's comment says why, that until then nobody needs it. And the exponential is not e to a power. It is two to a power, with the scale folded into the exponent, so that the compiler may do the multiplying and the subtracting in one fused instruction. There is no step anywhere that divides the scores by the square root of the head dimension. The same number; fewer instructions.

Then the end, which the source calls the epilogue, as our seventh chapter did. One division for each row. The logarithm of the sum, added to the maximum, scaled: the log-sum-exp, one number a row. And the output goes out exactly as our seventh chapter said a product must: from the registers into shared memory, over the bytes that held the queries; a barrier; back into registers in the order global memory wants; and then to global memory, sixteen bytes to a thread, eight threads side by side along a row. That is coalescing, arranged on the way out; and it is the last write.

One more thing corrects our seventh chapter. I said there that a kernel loads a fragment and never asks which element is where. That is true of the interface I taught you. This kernel goes beneath it, and it asks: which lane holds which row is worked out in the kernel, from the lane's number where the mask is applied, and again where the log-sum-exp is written; and the softmax could not be written otherwise.

## Part Three -- Backward

The step backwards is not one kernel. It is three launches, on one stream, and so in order.

The first computes, for each row, a single number: the dot product of the row of the output with the row of the gradient that came from above. Our eighth chapter said it could be had before the tiles are ever visited. It is had by a kernel of its own, launched first. And mark what it reads: the output. That is the third correction. In our eighth chapter my bill of what the forward pass keeps for the backward was one number a row. The inputs I said were still there; the output I did not count. It keeps that number, and its inputs, and the output.

The second is the main kernel, and its grid is turned round: one thread block to each tile of the keys, visiting every tile of the queries. It has eight warps; and, where the device allows a thread block so much, three times the shared memory. Two thirds of the increase is one thing, and it puts a rider on a sentence of our eighth chapter. I said there that the square matrix of weights is computed, every element, and has never existed. That stands: it never exists whole. But in this kernel, on my reading of its traits, the warps divide the keys as well as the queries, so one warp needs what another computed; and a tile of the weights, and a tile of the scores' gradient, are set down in shared memory and read back. The paper's sentence, that there is no need for communication between warps, was true of the forward pass alone.

Its order, for one tile of queries, is our ninth chapter performed. The scores are computed again: a multiplication. The weights are had by one exponential a score, with the saved log-sum-exp standing where the forward pass had its running maximum: no maximum sought, nothing rescaled, no sum taken. *Keep what is small and dear. Compute again what is large and cheap.* Then four more multiplications: one for the gradient of the weights, and one each for the gradients of the values, the queries and the keys; five in all, as our eighth chapter counted. And three barriers a tile. One of them has its reason written beside it in a comment; and a fourth, after the loop, has the race it prevents spelled out.

And the queries' gradient. Every thread block, each with its own tile of keys, has something to add to every query's gradient. So each adds by the atomic addition of our sixth chapter, into a scratch array in global memory, in single precision, twice the size of the queries. Every addition happens. Their order is not fixed; and a sum in floating point minds its order. So that gradient may differ in its last bits from one run to the next, as our eighth chapter had it from a later paper. The third kernel then converts the scratch array to half precision and writes it out.

There is a mode that forbids the difference, and the code is plainer than the later paper I quoted you. No lock. For a launch such as ours the grid is cut down, so that few thread blocks share a head, and each walks several tiles of keys in turn; those that do share a head are each given a scratch array of their own; and the third kernel adds the arrays in a fixed order. No two thread blocks ever add to the same number. That reading is mine.

## Part Four -- What You Could Not Read

Now the other half of the answer.

At every move, you knew your chapter. But a move is a few lines, and between the moves there are hundreds; and by a rough count of mine more than a third of the lines of both functions are of two kinds that this course named and did not teach.

The first kind is **partitioning**. Before a byte moves, the forward function spends some hundred lines saying, for each thread, which elements of which array are its own: in the notation of CuTe, which our twelfth chapter described as keeping the thread and taking away its arithmetic. I taught you that a layout is a shape and a stride. I did not teach you the dozen calls that cut a layout among threads; and for most of them I have read no page that defines them.

The second kind is the template. Inside the kernel no choice is made when it runs: the data type, the head dimension, whether there is a mask, are each fixed when it is compiled. So the package compiles a kernel for every combination it keeps, and the host picks among them at the call. Our twelfth chapter quoted the later authors on hundreds of kernels precompiled. This is where they are.

And then particular things. The asynchronous copy, with its groups and its waits. The instruction that loads the tensor cores from shared memory. A pattern of threads for the loads, which the author chose, his comment says, because of bank conflicts: our fifth chapter taught you the fault, and I never taught you a remedy. A rearrangement of shared memory that the source calls a swizzle, of which I have read no account, and so give you only the name. The leave a kernel must ask before it may have so much shared memory. I name them so that you know their size. They are perhaps a chapter's worth; they are not a course's.

And three chapters are not in the file in that way at all. Our first is the whole of it: a kernel, launched from a host. Our thirteenth has no part: the kernel is one device's, and nothing crosses a wire. Our fourteenth touches it only at the package's edge, where its requirements name another maker's toolkit, which I did not read.

## The Bill

What does the kernel cost, in bytes moved and operations done? The sums are mine, from the source's own sizes; nothing here was measured.

Forward, one thread block reads its tile of queries once and all eight tiles of keys and of values, and writes its tile of the output: some two hundred and ninety-five thousand bytes. It does nearly thirty-four million operations: seventeen million multiplications, near enough, each with its addition. That is an operational intensity of about a hundred and fourteen operations per byte; in our eighth chapter, by my own count, I said a hundred or so. Set that under the roof of our second chapter. By my count of requests it is still short of the ridge, as I said in our eighth; what the caches make of eight thread blocks asking for the same keys is not in the source. The library called twice did the same arithmetic at about thirty. The same multiplications, for nearly four times fewer bytes: and not one of the multiplications was changed.

Backward, a head costs two and a half times its forward pass in arithmetic: five multiplications to two. And what is kept between them, in place of the weights, is one number a row: five hundred and twelve times fewer bytes.

The chief points, for the last time.

A launch chooses its kernel. Without dropout the host decides at the call which kernel will run, and a launch too small to fill the device reaches a different one.

Forward: a tile of queries held in shared memory, the keys and values brought past it a tile at a time, asked for early and waited for late; the scores, the weights and the output never leaving the registers until the epilogue; two barriers a tile.

Backward: three kernels; the scores computed again, and the weights had from them by one saved number a row; a tile of the weights set down in shared memory because here the warps must share; the queries' gradient added atomically by every thread block.

And the thesis of this course is in the file, literally. On a graphics processor, the multiplication is the solved part. Performance is decided by where the bytes are when the arithmetic wants them, and by everything that is not multiplication. Of the forward function's two hundred and ninety-four lines of code, ten are the multiplications: four calls, for the loop is written twice. The multiplication is one call. Everything else is where the bytes are, and what is not multiplication; and it is there that every comment of the author's on speed that I read is found.

And the debt. I asked whether you could read a production kernel whole. At every move, yes, and you could name the chapter; at every line, no, and you now know which lines. Paid. I issue no other.

At the desk you will find the kernel itself: about a thousand lines of its source, the path the forward pass runs nearly whole and the backward abridged, with the chapter of this course beside each part, the list of what no chapter taught, and the list of what the source corrects in what I told you. At the bench there is the kernel's bill worked with a pencil, with the host's choice of kernel worked beside it; and, for a machine with a device, the package itself, instrumented.

The reading is short. The source: the package that carries the kernel's name, in the repository of its author, Tri Dao, at the tag the desk names. His paper on this second version, whose title runs "Faster Attention with Better Parallelism and Work Partitioning". And the tutorial that comes with CuTe, for the partitioning I did not teach.

There is no question for next time, sir. There is only the one this course has asked of every kernel it met, and you may now ask it of any you meet: where are the bytes, when the arithmetic wants them?

Mind where the bytes are, sir.

*-- End of Chapter Fifteen.*
