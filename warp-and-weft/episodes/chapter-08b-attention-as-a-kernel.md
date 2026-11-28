# Chapter Eight, the second part -- Attention as a Kernel

*Warp and Weft -- An Audio Course in GPU Programming*

## What Is Left to Be Slow

Good day, sir.

We stopped in two thousand and twenty-three, with a question. The square matrix of attention no longer travels to global memory: the first kernel saw to that. Nothing passes between warps through shared memory that need not: the second kernel saw to that. The multiplications are on the tensor cores. By its author's measure the second kernel reached some seven tenths of the peak of an A one hundred. And then that same kernel was run, unchanged, on the next generation of device, the H one hundred, and by the reckoning of the paper that followed it used about a third of what the device could do.

If the bytes are where they should be, and the multiplications are on the tensor cores, what is left to be slow?

Let me set the kernel before you again, since everything today is done to it. Each query carries three things from tile to tile: a maximum, a sum, and a partial output. A tile of keys and values arrives, and there are four moves. The scores: the queries multiplied by the keys. The maximum, which may rise. The rescaling: if it rose, what is carried is scaled down. And the tile's contribution: an exponential for each score, added to the sum, and, times the values, to the partial output. Two multiplications, with a softmax between them, a tile at a time.

Two things are left to be slow, and they are the subject of this second part. The first is waiting: on a device whose arithmetic has grown faster, the time a kernel spends doing one thing while another thing could have been under way is no longer small. The second is everything that is not multiplication. You have heard me say that since our first chapter. By the end of today you will have heard the authors of these kernels say it, in a paper of two thousand and twenty-six, in words very near my own.

Two papers, then. FlashAttention Three, by Shah and five others, of two thousand and twenty-four, written for Hopper, which is the H one hundred's generation. And FlashAttention Four, by Zadouri and five others, of March two thousand and twenty-six, written for Blackwell, the generation after. And one debt, left over from our seventh chapter: warp specialization, which I named there and promised to walk.

## Part Six -- A Device with Specialists

Begin with what Hopper has that the A one hundred had not, as the third paper describes it. I take the description from the paper; where it gives figures for the hardware they are its authors' figures and not the maker's, and I shall say so each time.

The device has two specialists. One you know: the tensor cores, which do matrix multiplication and nothing else. The other is new to us. It is called the **Tensor Memory Accelerator**, T M A for short, and it is a unit whose whole business is copying tiles between global memory and shared memory. A thread asks it for a copy, and the unit does the copying. The thread does not.

And both specialists, on this generation, are **asynchronous**. The word is the centre of the paper, so let me fix it. A synchronous operation is one you wait for: the thread issues it and stands still until it is done. An asynchronous operation is one you start. The thread issues it and goes on to something else; later, when it needs the result, it asks whether the result is ready, and waits only if it is not. Until Hopper, the paper says, a multiplication on the tensor cores was of the first kind. On Hopper it is of the second, and so is a copy by the T M A.

One more piece of furniture. On Hopper the tensor cores are driven not by one warp, as in our last chapter, but by four warps together, a hundred and twenty-eight threads. The paper calls that a **warpgroup**, and you will need the word.

Now see what the second kernel was doing on such a device. As the third paper tells it, it was written for a machine on which every thread took its turn at everything: load a tile, wait at the barrier, multiply, do the softmax, load the next. On a device with specialists that can be started and left, a kernel so written leaves the specialists idle for much of the time. The paper's diagnosis is that the second kernel keeps to a simplified, synchronous model, and makes no use of asynchrony in its design. Its figure for the result: thirty-five parts in a hundred of what the H one hundred's tensor cores could do, where an optimized multiplication, it says, reaches eighty or ninety.

So the third kernel changes no byte's journey and saves no operation. What it changes is *when* things happen. That is a new kind of improvement for us, and it needs a new arrangement of the block.

## Part Seven -- Warp Specialization

In every kernel of this course so far, all the threads of a block have run the same program. In the tiled multiplication each thread loaded, waited, multiplied, waited. That is the natural way to write a kernel, and on Hopper it is the wrong way, because a thread that is loading cannot be multiplying.

The remedy is a division of labour. Divide the warps of a block into two kinds. Some warps only ever fetch. The others only ever compute. The fetchers are called **producers** and the computers **consumers**, and the arrangement is **warp specialization**. The paper's sentence, in which C T A, for cooperative thread array, is another name for a thread block: "Hardware support for asynchrony allows for warp-specialized kernels, where the warps of a CTA are divided into producer or consumer roles that only ever issue either data movement or computation."

Let me walk it, for one block of the forward pass.

The cast. One block, which owns one tile of queries and will compute one tile of the output. Its warps, in two parties: the producers and the consumers. And between the two parties, in shared memory, a ring of buffers. Each buffer holds one tile of keys and one tile of values. The paper calls each buffer a **stage**. Say there are two. With each stage goes a signal, by which one party tells the other that the stage is full, or that it is free.

The producers move first. They ask the T M A for the tile of queries. Then they ask it for the first tile of keys and values, into the first stage. Then, without waiting for either to arrive, they ask for the second tile, into the second stage. Two stages, both now being filled. For the third tile there is no free stage, and here, for the first time, the producers wait: for the consumers to say that a stage is free.

The consumers, meanwhile. They begin by setting up what each query carries: the maximum, the sum, the partial output, all in registers. They wait for the queries to arrive, and for the first tile of keys.

Then the four moves of the first part, but attend to where each operand comes from. The first multiplication, queries against keys: both operands are read straight out of shared memory by the tensor cores. The softmax moves, in the registers of the consumers: the maximum, the rescaling, the exponentials, the sum. Then the second multiplication, weights against values: the weights from registers, the values from shared memory. And then the consumers say: this stage is free.

At which the producers, who have been waiting for exactly that, ask the T M A for the next tile into the stage just freed. And the consumers turn to the second stage, which has been full for some time.

So the ring turns. The producers are always some tiles ahead, held back only by the number of stages. The consumers never issue a load and so never wait behind one. When the last tile has passed, the consumers divide each partial output by its sum and write the output and the log-sum-exp, the one number a row that is kept for the step backwards, to global memory, once.

Compare the software pipelining of our last chapter, and you will see that this is the same idea given a division of labour. There, every thread fetched for the next round before computing this round, and kept everything twice. Here the fetching has been handed to warps that do nothing else. And one consequence is worth a sentence, because registers were our last chapter's scarcity. A producer needs almost none. Hopper lets a kernel move registers from one warpgroup to another while it runs; and so, by the paper's account, the producers give up some of theirs at the start, and the consumers, who must hold the accumulators, take them.

The idea is older than Hopper; the paper credits it to work of two thousand and eleven, which I have not read. What Hopper added was hardware that makes it pay.

## Part Eight -- The Exponential

Warp specialization hides the fetching under the arithmetic. But the arithmetic itself has two parts of very different speed, and the third paper's second idea is to hide the slow part of the arithmetic under the fast.

Here is the paper's sum, and every figure in it is the authors' own. For the H one hundred they take nine hundred and eighty-nine teraflops of half-precision multiplication on the tensor cores. That is not a figure NVIDIA prints; it is the authors', at a stated clock speed; though it is, as it happens, almost exactly the half that this course has taken of NVIDIA's printed figure since its second chapter. And for the exponential? The exponential is done by neither the tensor cores nor the ordinary arithmetic units. It has a unit of its own in each multiprocessor, which the paper calls the multi-function unit and which I shall call the exponential unit. From a figure they attribute to NVIDIA's programming guide, the authors reckon its rate over the whole device at three point nine teraflops. That is about two hundred and fifty times slower.

Now count the work. With a head dimension of a hundred and twenty-eight, the forward pass does five hundred and twelve operations of multiplication for every exponential. So there are five hundred times as many multiplications; but the unit that does the exponentials is two hundred and fifty times slower. Divide the one by the other. The exponentials take half as long as all the multiplications together.

Stop on that, sir, because it is our sixth chapter's claim with a number attached. The softmax is one exponential for each element of the square matrix. Counted as operations it is one part in five hundred of the kernel. Counted as time, on this device and by that sum, it is one part in three. And every time the tensor cores get faster and the exponential unit does not, the fraction grows.

What is to be done? The exponential is performed by one unit and the multiplication by another, and the two units can work at once. The paper: "Since the exponential is performed by a separate hardware unit (the multi-function unit), ideally we'd want the exponential calculation to be scheduled when the Tensor Cores are performing the matmul." But in the kernel as I walked it they do not work at once. The consumers multiply, then do the softmax, then multiply. While they do the softmax the tensor cores stand idle; while the tensor cores work, the exponential unit does.

So give the block two warpgroups of consumers, each with a tile of queries of its own, and set them out of step. While the first warpgroup is multiplying, the second is doing its softmax. Then they change places: the second multiplies, the first does its softmax. The tensor cores are now never left waiting for a softmax; the exponential unit, which on this card needs only half the time, has room to spare. The paper calls this **ping-pong scheduling**, and it is arranged with barriers: the multiplications of the one warpgroup are made to go before those of the other, and the rest follows.

Is it as tidy as that in practice? The authors say not, and give the gain all the same: in one arrangement, from five hundred and seventy teraflops to between six hundred and twenty and six hundred and forty.

There is a second overlap, inside a single warpgroup, and I give it briefly because of how it ends. Within one warpgroup's loop, the softmax of a tile must wait for the first multiplication of that tile, and the second multiplication must wait for the softmax. But nothing prevents the first multiplication of the *next* tile from being started early, to run during this tile's softmax. The price is an extra tile of scores, held in registers, and the paper names the price as our last chapter would: register pressure, and a contest with the wish for larger tiles. The authors then tried carrying the idea one stage further. It ran slower. The compiled code showed that the compiler had declined to interleave the instructions as they intended, and the paper reports the failure in a sentence I commend to anyone who writes these things: "It's not clear why the compiler chooses to reorder instructions in this way."

The results, with their arrangements. On an H one hundred, with the clock held at a stated speed, one arrangement of sequence and heads, and not the arrangement of a moment ago, though the first figure happens to be the same. With the pipeline inside a warpgroup, but without warp specialization: five hundred and seventy teraflops. With warp specialization, but without that pipeline: five hundred and eighty-two. With both: six hundred and sixty-one. At best, in the forward pass: seven hundred and forty, which is seventy-five parts in a hundred of the authors' own peak. Between one and a half and twice the speed of the second kernel on the same card.

Three things besides, each in a sentence. The backward pass gets a third kind of warp. You will recall that many blocks must add atomically into the gradient of the queries; on Hopper one warp of each block is given that task and nothing else, so that waiting for a turn at an address does not hold up the multiplications. Next, the tensor cores of Hopper will also multiply in an eight-bit floating format, at twice the rate again, the paper says; the paper uses it for the forward pass only, and gives two techniques for keeping the error down, which belong to a later chapter on the formats. And last: the vendor had not been idle. NVIDIA's own library of network kernels, which is called cuDNN, had by then an attention kernel for Hopper, closed to inspection and by the paper's account itself an implementation of the second FlashAttention, which by the paper's charts was already faster than the second FlashAttention on that card; the third paper claims to pass it only for sequences of a thousand tokens and more.

## Part Nine -- Asymmetric Scaling

The fourth paper is of March two thousand and twenty-six, and is written for Blackwell, the generation that followed Hopper. Its title names the idea: algorithm and kernel pipelining co-design for **asymmetric hardware scaling**. I shall read you what its authors mean by that, in their own sentences, because they are sentences I could have wished to write.

"However, this evolution is asymmetric: while matrix multiplication units scale aggressively, other functional units such as memory bandwidth and specialized compute units scale more slowly, creating increasingly unbalanced hardware pipelines that demand careful algorithmic co-design."

And: "This imbalance shifts the performance bottleneck away from matrix multiplication toward shared memory traffic and non-matmul operations like softmax."

There, in their words, is the thesis of this course. In mine: on a GPU the multiplication is the solved part; performance is decided by where the bytes are, and by everything that is not multiplication. They say it of one generation and of a trend. I have been saying it of the machine.

Their figures for it, which again are the authors', drawn from documents of NVIDIA's that I have not read and from other people's measurements. From Hopper to Blackwell the rate of the tensor cores doubled. The rate of the unit that does exponentials did not change. And the rate at which shared memory can be read did not change.

Then they do something you will recognise. They draw a roofline. But it is not the roof of our second chapter, with global memory along the slope. It is a roof of the units inside one multiprocessor: for one tile of the work, how many clock cycles does each unit need? Take a tile of a hundred and twenty-eight queries against a hundred and twenty-eight keys, at a head dimension of a hundred and twenty-eight. By their formulas, which the bench has reproduced: the tensor cores need a thousand and twenty-four cycles. Shared memory, to deliver the operands, seven hundred and sixty-eight. And the exponential unit: a thousand and twenty-four.

On Hopper the exponentials took half as long as the multiplications. On Blackwell, by the authors' own analysis, which they call a simplified one, they take *as long*. The tensor cores doubled, and the softmax, which nobody would have called the expensive part, drew level with both multiplications together.

What does the fourth kernel do about it? Four things in the forward pass, and I shall give each its reason.

First, the accumulators leave the registers. Blackwell has a new memory on the chip, beside shared memory, which the paper calls **tensor memory**: the tensor cores write their results into it directly, and no thread's registers are spent on holding them. You will remember the chain of our last chapter, which began with registers full of accumulators. The paper says of tensor memory: "This alleviates the extreme register pressure that plagued Hopper kernels and enables larger tile sizes."

Second, more specialists. Where the third kernel had producers and consumers, the fourth has four warpgroups. One drives the tensor cores and the loads. Two do the softmax, with a thread to each row, out of step with one another as before. And one, which the paper calls the correction warpgroup, does nothing but the rescaling of the partial output, so that the rescaling is out of everybody else's way.

Third, and this is the one I like best: the exponential itself. If the unit that does exponentials is the narrow place, do some of the exponentials somewhere else. The authors compute a share of them, between a tenth and a quarter, not on the exponential unit at all but in software, on the ordinary multiply-and-add units, by a polynomial; while the exponential unit does the rest. Why not all of them? Because the polynomial has a price, which the paper states: more registers, and a longer wait for each answer; do them all so and the registers overflow. So two units now share the work that one did. And the error of the polynomial? Larger than the hardware's, they report; but smaller than the rounding of the format the result is about to be stored in, and so invisible.

Fourth, the rescaling, done less often. Recall the third move of the four: when the maximum rises, multiply the partial output by a factor. The fourth kernel rescales only when the maximum has risen by more than a set amount, and otherwise goes on measuring against the old maximum; the division at the end puts everything right. And there is a sentence in that passage which our third chapter might have written: "In practice, to avoid warp divergence, we rescale when any of the threads in the warp needs rescaling."

And the backward pass? There the authors' roof has a different shape, and it is the plainest statement of the whole matter. For the backward pass, by their table, the tensor cores need two thousand five hundred and sixty cycles to a tile. Shared memory needs three thousand three hundred and twenty-eight. The narrowest place in the backward pass of attention, on this device, is not arithmetic and not global memory. It is the traffic through shared memory: the very memory we brought in, three chapters ago, as the fast one.

Their remedy uses a mode of Blackwell in which two blocks act as one larger tile, each holding half of an operand, so that less passes through shared memory. I name it and no more. It has a second benefit that they are careful to name. The atomic additions into the queries' gradient are halved. "Atomic updates introduce nondeterminism and are expensive as they occur in every iteration of the inner loop." For those who need the same bits twice there is a deterministic mode, which takes the additions in a fixed order under a lock; at best, the authors report, it reaches three quarters of the speed of the ordinary backward pass with one block to a tile.

The result, as the paper states it: on a Blackwell card, up to one thousand six hundred and thirteen teraflops, which is about seventy-one parts in a hundred of the peak the authors take for it; and up to one point three times the speed of cuDNN, in the version they first compared with.

Mark that last clause, because the caption of the paper's own figure finishes the story. Since the first release of their kernel, the authors write, newer versions of cuDNN have incorporated many of the paper's techniques, and now perform about as well. And the appendix says how: the authors worked with the vendor's team to put them there.

One last thing about the fourth kernel, in a sentence, for it is a later chapter's subject. It is not written in the language of our kernels at all. The first paper had listed, among its limitations, that every new kind of attention needed a new kernel written by hand in a low-level language. The fourth is written in a language of NVIDIA's embedded in Python, which I shall name when we come to who writes kernels now, and by the authors' table a kernel that took the best part of a minute to compile now takes a few seconds.

## Part Ten -- Four Generations, One Lesson

Set the four side by side, as four changes to one bill.

The kernel of two thousand and twenty-two changed the bytes: the square matrix stopped travelling to global memory. That is our second chapter and our fifth.

The kernel of two thousand and twenty-three left those bytes alone. It removed traffic through shared memory between warps, it filled the idle multiprocessors, and it took one operation a tile out of the part that is not multiplication. That is our third chapter and our seventh.

The kernel of two thousand and twenty-four moved nothing fewer times and computed nothing less. It changed when: loads under arithmetic, the exponentials of one warpgroup under the multiplications of another. That is our fourth chapter's lesson, that waiting is the cost, carried inside a block.

And the kernel of two thousand and twenty-six found that on a device whose tensor cores had doubled again, the bill was led by shared memory and by the exponential; and it reduced those. That is our sixth chapter.

Now the figures by which each paper judged itself. Seven tenths of the peak, on an A one hundred. Three quarters, on an H one hundred. Seven tenths, on a Blackwell card. Each is its authors' best case against a peak of their own stating, and they are not to be compared too closely. But look at the pattern and not the decimals. The fraction did not rise. Twice the tensor cores were made faster, and twice the kernel had to be rebuilt merely to stay where it was. That, I think, is the true meaning of the word I used in our last chapter. A problem on this machine is not solved once. It is solved again for each device, by attending each time to whatever the faster arithmetic has left behind.

And notice who solves it. The first kernel began from one of NVIDIA's. The third had NVIDIA's closed kernel to beat. Some of the fourth's techniques went into NVIDIA's library with its authors' help. In PyTorch you need not choose among them: one function computes attention, and its documentation lists the second FlashAttention as one of the implementations it will select for you. So attention, too, has become a thing you call. It took four papers.

Where do the two workloads stand in all this? Training has been in every part of it: the backward pass is half of each paper, and it is the half with the memory in it and the half with the atomics. For inference, prefill is the forward kernel exactly as I have walked it: many queries, a square of scores. Decoding is another shape. One new token is one query: a single row of that square, against all the keys the request has gathered. The package's own record of changes has an entry for exactly that case, and another for keys and values kept in pages, as our fifth chapter described them. And the third paper lists, among the things it had not done, optimizing for inference. That shape, and what a kernel must be handed to serve it, is our tenth chapter.

## The Bill

Attention, by the library called twice, writes a square matrix to global memory and reads it back, twice over: four crossings forward, more with a mask and dropout, and more again backward, where the matrix must also be kept. By my count its intensity is some thirty operations per byte, a tenth of the way to the ridge.

The tiled kernel never sets the matrix down. Each query carries a maximum, a sum and a partial output from tile to tile, and scales them down together when the maximum rises. That is the online normalizer with one thing added, and the result is exact. Backward, the kernel keeps one number a row and computes the weights again: five multiplications for four, and a thousand numbers kept for a million.

Then three rebuildings. Turn the loops round, so that what is carried stays in registers and one sequence fills the device; divide the queries among warps, so that nothing need be reduced through shared memory. Divide the warps themselves, into producers that only fetch and consumers that only compute, with a ring of buffers between; and set two parties of consumers out of step, so that one does its exponentials while the other multiplies. And when the tensor cores double again: move the accumulators out of the registers, do part of the exponentials on other units, rescale only when you must; and, backward, cut the traffic through shared memory, which by the authors' reckoning is by then the narrowest place, and halve the atomic additions.

The authors' own measures: seven tenths of the peak, three quarters, seven tenths. The fraction held, and holding it took a new kernel for each device. The faster the arithmetic, the more of the kernel is about everything else.

And the costs, which the papers state and which I have tried not to hide. Recomputing is more arithmetic. Against a kernel that keeps the matrix, the first FlashAttention was a little slower backwards. The queries' gradient is summed atomically, and is repeatable to the bit only at a price. The pipeline of three stages ran slower than that of two: it wanted more registers, and the compiler would not overlap what was meant to overlap, for reasons its authors could not give.

The reading. Dao, Fu, Ermon, Rudra and Re, "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", of two thousand and twenty-two: read the third section and the second appendix, which has the backward pass. Dao, "FlashAttention Two: Faster Attention with Better Parallelism and Work Partitioning": fourteen pages, and the clearest of the four. Shah and others, "FlashAttention Three: Fast and Accurate Attention with Asynchrony and Low-precision", for warp specialization and the two overlaps. Zadouri and others, "FlashAttention Four: Algorithm and Kernel Pipelining Co-Design for Asymmetric Hardware Scaling", for the roof drawn of units and not of memories. And two pages of Vaswani and others, "Attention Is All You Need", for the function itself.

At the desk you will find the bill of the standard method; the recurrence of the tiled softmax, proved exact, in the form each kernel uses, with the misprint in two of the papers pointed out; the backward pass derived, with the step that spares it a whole row of weights; the ring of buffers traced, and the two parties out of step drawn; and each generation's change set down as a change to the bill. At the bench there are three labs for the device and two for the pencil. One device lab computes attention both ways, the library called twice and a tiled kernel of our own, and weighs what each keeps. One runs the step backwards, recomputing, and counts how many different answers the atomic additions give. One times a production kernel through PyTorch. The pencil labs walk the recurrence on eight numbers, and reproduce the later papers' arithmetic from their own figures.

That is attention. Next time we stay with training, and widen the question that the backward pass raised. Attention declined to keep its largest intermediate, and computed it twice. But a training step keeps a great deal else from its forward pass to its backward. Here is the question to take away. What must the forward pass keep, what does the keeping cost, and when is it cheaper to compute a thing twice than to remember it?

Mind where the bytes are, sir.

*-- End of Chapter Eight, the second part.*
