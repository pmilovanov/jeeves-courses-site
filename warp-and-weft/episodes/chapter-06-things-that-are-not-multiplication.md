# Chapter Six -- Things That Are Not Multiplication

*Warp and Weft -- An Audio Course in GPU Programming*

## Thirty-Two Thousand Numbers

Good day, sir.

I left you with a question. Thirty-two thousand threads have each one number, and the sum of all of them is wanted. No two threads may safely write to the same place at once. How do they add?

Let me begin with the answer that everybody gives first. It is wrong, and the manner of its being wrong is the foundation of the chapter.

Make one place in memory for the total. Let every thread add its own number to it. That is all.

But consider what *add its number to it* consists of. A thread reads the total. It adds. It writes the result back. Three acts. And between one thread's reading and its writing, another thread may read; and it reads the old total, the one that does not yet include the first thread's number. Both add. Both write. The second write lands on top of the first, and one of the two additions has vanished. This is a **data race**, and NVIDIA's guide does not soften what it thinks of one: "Any data-race is undefined behavior, and has no defined semantics." Of the particular case in which the threads of a warp all write to one place in the same instruction, it says that "which thread performs the final write is undefined". So the obvious answer does not give a total that is a little out. It gives a number of which nothing can be said.

There is a right way to add. There is a second right way, for the cases in which the first will not serve. And the two of them, with what is built on them, are today's subject: the operations that are not multiplication. A sum. A write to a place worked out on the spot. A running total. The softmax, where two authors at NVIDIA, in a paper of nine pages, found a pass over memory that every major framework of the day was making and none of them needed. And last, the few largest of many. These operations have one thing in common. Until now, every thread has minded its own element. In every one of these, the threads must cooperate on a result.

## Part One -- The Tree

To boil many values down to one, by an operation that combines two at a time, is called a **reduction**. A sum is a reduction. So is a maximum, and a minimum.

How do you add without any two threads writing to the same place? In pairs.

Let me walk it on eight numbers. Three, one, seven, zero, four, one, six, three.

The first step. Pair them off: three with one, seven with zero, four with one, six with three. Four additions, all at the same moment, and each pair's sum goes to a place of its own. Four, seven, five, nine.

The second step. Pair those: four with seven, five with nine. Eleven, fourteen.

The third step. Eleven and fourteen. Twenty-five.

Three steps for eight numbers, because each step halves what is left. Thirty-two numbers take five steps. Thirty-two thousand take fifteen. A queue, in which each thread waited its turn at the total, would take thirty-two thousand turns.

And notice what the tree did not cost. Eight numbers took seven additions: four, then two, then one. A plain loop takes seven as well. The tree does no more arithmetic than the loop; the word for a parallel method of which that is true is **work-efficient**. It does the same additions in a different order, arranged so that half of those remaining can always be done at once.

*In a different order.* There is the whole condition. A loop adds the first number to the second, then the third to that, then the fourth. A tree adds the first to the second and, separately, the third to the fourth, and then those two sums together. For the answer to be the same, the operation must not care how its operands are grouped. The word for that is **associative**. And since in practice the pairs will also be taken in whatever order is convenient, it should not care which operand comes first either: it should be **commutative**. Addition is both. Maximum is both. Minimum is both.

So here is the rule of this chapter, sir. *Find the associative operation, and the tree does the rest.*

On the device the tree is built at three scales, and you already own the furniture for all three.

The smallest is the warp. Thirty-two threads, each with its number in a register. Here no memory is needed at all, because there is an instruction for the purpose, the **warp shuffle**. The guide says that the shuffles "exchange a variable between threads within a warp", and that they do it "without use of shared memory". Each lane, in one instruction, receives a copy of what another lane holds in a register.

The cast: one warp, thirty-two lanes, each holding one number.

In the first step, every lane takes the number held by the lane sixteen places from it, and adds it to its own. Every lane now holds the sum of a pair.

In the second step, every lane takes what is held by the lane eight places away, which is another pair's sum. Every lane now holds the sum of four.

Then the lane four away: the sum of eight. Then two away: the sum of sixteen. Then the lane next door: the sum of all thirty-two.

Five steps. The guide calls the pattern a butterfly, and its own example of exactly this ends by printing the total from every one of the thirty-two lanes; for since every lane did the adding at every step, every lane holds it. Nothing was read from memory and nothing written. The whole reduction happened on the nearest shelf.

The middle scale is the block. A block of a thousand and twenty-four threads is thirty-two warps, and when each warp has its total, there are thirty-two totals to combine. That is the pattern of our last chapter: each warp sets its total down in shared memory; the barrier; and then one warp picks up the thirty-two totals and reduces them as before.

The largest scale is the whole launch, and here something is missing. There is no barrier that spans blocks. Mark Harris of NVIDIA, in a set of slides on this very problem, puts it flatly: "CUDA has no global synchronization." His reasons are that it would be expensive to build, and that a kernel whose blocks all waited for one another could deadlock when not all of them fit on the device at once. So a block cannot wait for the other blocks. The usual remedy is this. Each block writes its total into global memory, into a place of its own, and the kernel ends. And then the host launches again: a second kernel, to reduce the totals of the first. A million numbers become a thousand block totals, and a thousand totals are one block's work.

Now, those slides of Harris's deserve a few minutes, because they are this course so far in a single table.

He takes four million integers and sums them on an early card, which he calls the G eighty, seven times over. The same sum each time. Seven ways of writing the kernel. The first way delivered two point zero eight gigabytes a second. The seventh delivered sixty-two point six seven. Thirty times, by his own figure; on a card whose memory, by his arithmetic, could supply eighty-six point four.

What were the steps? You could very nearly write them yourself.

The first kernel decided which threads should add, at each level of the tree, by a test on the thread I D; and at each level fewer threads passed it, scattered among the rest. Every warp held some threads that were adding and some that were not. His note on that slide: "highly divergent warps are very inefficient"; and he adds that the operator he had used for the test is very slow besides. The divergence is our third chapter. Removing the two faults together was worth two and a third times.

The second kernel kept its partial sums in shared memory at addresses that doubled their spacing at every level. His note: "Shared Memory Bank Conflicts". That is our fifth chapter. Removing them was worth twice again.

In the third, half the threads did nothing at all in the first step. So he had every thread add two numbers on its way in. And at the end he went further, and had each thread add up a great many numbers by itself, in a plain loop, before the tree began: fewer threads, each busier, and fewer launches at the top of the tree, where, his slide observes, the cost of a launch begins to show. That is our fourth chapter.

And the yardstick by which he judges all seven is the one from our second. A reduction, he writes, has "very low arithmetic intensity", one operation for each number loaded; so it is memory bound, and the figure to chase is the memory's bandwidth. Sixty-two of eighty-six: by my division, a little under three quarters of the roof.

One caution, since those slides are old. His last three kernels rely on the threads of a warp keeping in step without being told to; the guide's word for such code is warp-synchronous. Since Volta, and the independent thread scheduling of our third chapter, that may not be assumed; the guide says that such code "should be revisited". The shuffle, which keeps a warp in step explicitly, is the present way to the same end.

One seldom need write a reduction by hand; NVIDIA's own library, which is called CUB, will do it. But the library must still be told the operation, and it will ask of it what the tree asks.

## Part Two -- The Order of the Sum

There is a consequence of the tree that surprises nearly everybody who comes to the device from the host, and it is better met here than in a debugger.

The tree does not add in the same order as the loop. For integers that is of no account. But the numbers in a model are floating point, and floating-point addition is *not* associative. Every addition is rounded to fit; and rounding the sum of the first two before adding the third is not the same as rounding the sum of the last two before adding the first.

NVIDIA has a white paper on floating point, by Whitehead and Fit-Florea, with an example small enough to hold in the head. Two vectors of four numbers each, and their dot product, computed three ways: by a loop; by a loop using an instruction that multiplies and adds in one rounding; and by a tree, which they call the parallel method. Three ways, every one obeying the standard for floating-point arithmetic to the letter. And three answers, all of which have parted company by the seventh significant figure. In their words, "each algorithm yields a different result, and they are all slightly different from the correct mathematical dot product."

Which was nearest? The loop with the single rounding; and after it the tree, well ahead of the plain loop. Of those last two the paper says: "parallel tree reductions for summation are usually much more accurate than serial summation."

So the first lesson is one of manners. When the device's sum differs from the host's in the last places, that is not a fault in the device; and if either is to be preferred, it is usually the tree's. The paper again: "Differences are not automatically evidence that the result computed by the GPU is wrong".

The second lesson is less comfortable. The grouping of a tree depends on how the work was cut up. Change the number of threads in a block and, the paper says, you rearrange the parentheses "in the long string of additions". CUB promises the same sum from one run to the next on the same device, and by default does not promise it between devices of different compute capability, because it cuts the work differently on each. The same model, the same input, two different cards: the last bits of a sum may differ. In training, that is one reason two runs on different hardware do not match bit for bit. In inference, it follows that where two logits are very nearly tied, the last bits can decide which token is chosen.

## Part Three -- Many Hands, One Address

The tree is the answer when you know beforehand that everything is going to one place. There is another case, and it is at least as common.

Suppose each thread works out for itself *where* its contribution belongs. A write to an address that was computed is called a **scatter**; it is the mirror of last chapter's gather. And when the addresses are computed from the data, collisions fall wherever the data sends them.

Training has the standard example. A model begins by looking up each token of the batch in an embedding table, a row for each token. When the gradients come back, each token's gradient must be added to that token's row. And if the same token occurs twice in the batch, as common tokens do, two threads are adding to the same row at the same moment.

That is the data race of our opening, arising of itself. A tree cannot help, because nobody knows in advance who will collide with whom. What is needed is an addition that cannot be interrupted. It exists, and its name is an **atomic** operation. The guide describes the atomic add: it "reads a word at some address", "adds a number to it, and writes the result back to the same address", and, of the reading, the adding and the writing, "These three operations are performed in one atomic transaction." No other thread can come between them. Every addition happens. None is lost.

Three things should be known about atomics, and the first is the one that catches people.

Atomic does not mean ordered. When the threads of a warp all make an atomic update to one place, the guide says, every one of them occurs, "and they are all serialized, but the order in which they occur is undefined." Now put that beside Part Two. If the numbers are floating point, the order of the additions decides the rounding. So the same kernel, on the same card, with the same data, may give sums that differ from one run to the next. The current guide says it in terms: "The ordering of arithmetic atomic operations depends on hardware scheduling which can vary between runs."

*Atomic does not mean deterministic.* And that, I believe, explains a thing that puzzles everybody who trains models. PyTorch's documentation says of its scatter-add that it "may behave nondeterministically when given tensors on a CUDA device". Among the operations that its switch for deterministic algorithms must alter, it lists the gradient of an embedding. And it gives the price of throwing that switch: "Deterministic operations are often slower than nondeterministic operations". PyTorch does not say why; the guide's sentence about the order of atomic additions supplies a reason. So a training run with an embedding table, repeated with every seed the same, need not repeat exactly; and now you know a line to suspect.

The second thing is the cost. Updates to one place are serialized: they take turns. I looked for a figure from the makers for what an atomic costs beside a plain write, and found none; the current guide says only that atomics on shared memory "are faster than" those on global memory. That is hint enough for a design. Let each thread, and each block, accumulate its contributions privately, in registers and in shared memory; and let it go to global memory atomically as seldom as it can. And it is why the atomic add is no answer to this chapter's opening question, though it would give the right sum. Thirty-two thousand threads at one address is thirty-two thousand turns. The tree is fifteen steps.

The third thing is that atomics are offered for a short list of operations and of types. There is an atomic maximum for integers, and none for floating point. For everything else there is one primitive from which, the guide says, "any atomic operation can be implemented", and it is called **compare and swap**; on the page, atomic C A S. A thread reads the old value, works out the new one, and asks the memory to store it *only if the old value is still there*.

Take that missing maximum. A place in memory holds five, and a thread wants it to be at least seven. The thread reads: five. It works out the new value: seven. It asks: store seven, if you still hold five. But in the meantime another thread has stored nine. The memory holds nine and not five; the store is refused; and the thread is told what is there. So it goes round again: nine is already at least seven, and there is nothing to do. No update was lost, and none was made on a stale reading.

## Part Four -- The Running Total

The next operation looks like a small variation on the sum, and is the key to a surprising number of doors.

Take a row of numbers, and for each position write down the sum of everything before it. Three, one, seven, zero becomes zero, three, four, eleven. This is the **prefix sum**, and the general operation, for any associative way of combining, is a **scan**. The kind I have just done, in which a position's own number is left out, is the **exclusive scan**; let each position include its own number and it is the **inclusive scan**.

Why should anyone want it? Because *the sum of everything before me*, when the things being summed are ones and zeros, is *how many came before me*; and that is an address.

Here is the standard use. A million elements; some pass a test and some do not; and the survivors are to be packed together, side by side, with no gaps. This is **stream compaction**. Each survivor needs to know where to go; and where it goes is the number of survivors before it. Mark every element with a one if it survives and a zero if not; scan the marks; and every survivor has its address. Then they all write at once, each to its own place. A scatter, with no collisions, and therefore no atomics, and therefore the same result every time. The authors of the standard account, Harris, Sengupta and Owens, put it in a line: "Stream compaction requires two steps, a scan and a scatter."

So a scan is how a crowd of threads agrees, beforehand, who is to write where. Whenever things of unequal size are to be packed end to end, sequences of different lengths into one buffer, the place where each begins is a scan of the lengths.

Now, on the host a prefix sum is a loop that carries a running total, and it looks hopelessly sequential: each answer needs the one before. The method by which a tree can do it is credited to Blelloch, in nineteen ninety, and it takes the tree twice. Let me walk it on our four numbers.

The cast. Four numbers: three, one, seven, zero. And a tree over them: a left pair, a right pair, and a root.

The first sweep goes up, and it is simply the reduction, except that every partial sum is kept. The left pair sums to four. The right pair sums to seven. The root is eleven.

The second sweep comes down, and here is the idea. Every node is going to be *told* something: the sum of everything that lies before it. The root is told zero, for nothing lies before the whole. And each node passes the news on by one rule. To its left child it says what it was told itself. To its right child it says what it was told, plus the left child's sum.

So. The root was told zero. It tells the left pair zero. It tells the right pair zero plus four, which is four.

The left pair was told zero. It tells its left number zero, and its right number zero plus three: three.

The right pair was told four. It tells its left number four, and its right number four plus seven: eleven.

Zero, three, four, eleven.

Two sweeps of the tree, then, and about two additions for every element where the plain sum needed one. That is still work-efficient: no more than a constant multiple of the loop's work. And what it requires of the operation is one thing less than a reduction did: it must be associative, but it need not be commutative, since in a running total the order is the point.

Here too CUB has a routine, which works by a different method from the one I have walked, in a single pass; and its documentation makes a claim worth remembering for its form: that the scan reads every input once and writes every output once, and typically runs at the speed of a plain copy of memory. Memory bound, in other words, and, on its makers' claim, at the roof.

## Part Five -- Softmax in One Pass

Now the operation you know best of all of these.

The softmax turns a row of logits into probabilities. Each probability is e to the power of its logit, divided by the sum of e to the power of every logit. That sum is the normalizer, and it is a reduction. In training it stands at the end of every forward pass, where the loss is computed over the whole vocabulary. In inference it is done at every step of decoding.

As written, it does not survive contact with a machine. E to the power of a large logit overflows the range of numbers the machine can hold. So the major frameworks, by the authors' list of two thousand and eighteen, all computed what is called the **safe form**: find the largest logit, and subtract it from all of them before raising e to anything. The largest term is then e to the power zero, which is one, and nothing can overflow.

But see what the safe form costs. One pass over the logits to find the maximum, which is a reduction. A second pass to form the sum, which is another. A third to write the probabilities. Milakov and Gimelshein, the authors I promised you, count it as four accesses to memory for every element: three reads and a write. And softmax, in their words, "has a very low flops per byte ratio". It is memory bound. The passes over memory *are* the bill.

Their observation was that the two reductions can be one. As you go along the logits, carry two things: the largest seen so far, and the sum so far, measured against *that* largest. When a new logit arrives there are two cases. If it does not beat the maximum, add its term to the sum: e to the power of the logit less the maximum. If it does beat the maximum, then everything summed so far was measured against the wrong maximum; so rescale the running sum, by one multiplication, to the new one; and then the newcomer, being the maximum, contributes exactly one.

Three logits will show it. Two, five, four.

The first logit is two. The maximum is two. The sum has a single term: e to the power zero, which is one.

The second logit is five. It beats the maximum. Rescale the sum: what we hold, times e to the power of two minus five, which is e to the minus three. Then add one for the newcomer. The sum is now e to the minus three, plus one; and the maximum is five.

The third logit is four. It does not beat five. Add its term: e to the power of four minus five, which is e to the minus one.

So we hold a maximum of five; and a sum of e to the minus three, plus one, plus e to the minus one. And those are exactly the three terms of the safe form: each logit with five taken from it, and e raised to that. One pass. The paper proves, by induction, that it is always so. The authors call the method the **online normalizer**.

For our purposes that is only half the matter, since a pass along a row is a loop, and we want a tree. And here is their second observation. Treat the pair, a maximum and a sum, as a single value. Define what it is to combine two such pairs: take the larger maximum; rescale each sum to it; add. That operation, they state, is associative, and it is commutative. They leave out the proofs; the desk supplies them.

And so, sir: *find the associative operation, and the tree does the rest.* Only see what kind of finding this was. The operation is not addition and it is not maximum. It is an operation on pairs, invented for the purpose, so that two reductions which each needed the whole row could travel together through one tree. That is the craft of this chapter, at its best.

What was it worth? Four accesses became three: by the count, one and a third times. On a V one hundred, for long rows in large batches, where their profiler showed the kernels to be limited by the memory's bandwidth, they measured about one point three. It is our second chapter working exactly as it ought. A memory-bound kernel was speeded up by the ratio of the bytes it no longer moved.

I issue a debt on this, payable in our eighth chapter, where we shall find the attention kernels leaning on exactly this property: a normalizer that can be brought up to date a piece at a time.

## Part Six -- The Few Largest

One operation remains, and it belongs to inference above all. At each step of decoding an engine seldom wants the whole distribution. It wants the few most probable tokens, the K largest values out of a vocabulary of tens of thousands. This is **top K**; the literature on doing it on a device calls the problem K selection.

The obvious method is to sort and take the head of the list, and it is a waste, since a sort orders everything and all but K of it is to be thrown away. Johnson, Douze and Jegou, who wrote the best account of selection on a device that I have read, measured sorting each row in full at more than ten times slower than the selection methods they compared.

They also state the floor, and in terms you will recognise: selection "cannot run faster than the time required to scan the input once at peak memory bandwidth." Scan, there, in the plain sense of reading through. So the aim is plain. One pass over the input; and everything else kept on the nearest shelf.

Their method, which they call WarpSelect, does just that, and you can now follow every part of it.

The cast. One warp, given one row to search. In each lane, a very small sorted list of that lane's own best values, held in registers. And for the warp as a whole, a larger sorted list, also in registers, spread across the lanes.

The warp reads thirty-two neighbouring values of the row, one to a lane; and neighbouring reads coalesce.

Each lane looks at its new value beside the worst in its own small list. If the newcomer is worse still, it is dropped, and that is the fate of nearly every value. If not, it is put in its place in the lane's list, and the lane's worst falls off the end.

Then the warp takes a vote: has any lane's list come to hold something better than the worst in the warp's large list? If none has, the warp reads the next thirty-two. If one has, the warp merges all its lists together, by shuffles, and sorts them out again.

And so to the end of the row, where one last merge leaves the K best in the warp's list. The authors' summary: the method "maintains state entirely in registers, requires only a single pass over data and avoids cross-warp synchronization." On the card they used, it ran at fifty-five percent of the roof for a K of a hundred, and at sixteen percent for a K of a thousand. The larger the K, the more there is to keep in order.

And now put the last two parts together, as Milakov and Gimelshein did. If only the K largest probabilities are wanted, there is no need to write the others out at all. One pass can carry the running maximum, the running sum, and the K best so far, all at once. To join two operations into one kernel in this way is called **fusion**.

Count the accesses to memory. The safe form made four for every element, and a separate selection must read every probability once more: five. The fused kernel reads each logit once, and that is all: one.

They measured it with K at five, on long rows in large batches, against the safe form followed by a separate selection, and the improvement approached the count's own ratio; of which, by their reckoning, two and a half times came from the fusion and twice from the online normalizer. It shrinks as K grows: one point four times, with K at thirty.

Hold on to that word, fusion. A byte that two kernels would each have fetched is fetched once. It is the chief instrument of our eighth chapter.

## The Bill

The account, sir.

Thirty-two thousand threads that all add to one place make a data race, of which nothing can be said. They add instead by a tree: in pairs, and pairs of pairs, fifteen steps deep, and with no more additions than a loop would make. Inside a warp the tree runs through the shuffle, in registers. Inside a block it runs through shared memory, with the barrier. Across blocks it runs through global memory and another launch, there being no barrier that spans a grid. And a reduction is memory bound: one operation for each element read, to be judged against the roof.

A tree adds in its own order, and floating-point addition minds the order. The device's sum and the host's differ in the last places; the tree's is usually the better; and the bits depend on how the work was divided.

When threads cannot know beforehand who will write where, they scatter, and they add atomically. Every atomic addition happens, and in no promised order; so atomic is not deterministic, and the gradient of an embedding table is the usual example. When threads *can* settle beforehand who writes where, they do it by a scan: two sweeps of the tree, twice the additions, and then a scatter in which nobody collides.

Softmax, in its safe form, was two reductions and a write: four accesses to memory for every element. With a maximum and a sum carried together as a pair, it is one reduction and a write: three. The K largest are found in one pass, with everything but the row itself kept in registers; and softmax fused with that selection is one access.

In bytes and operations, then, every item on today's bill is the same item. Not one of these operations is short of arithmetic. Each is bounded by the times it must pass over memory, and each improvement we met was a pass removed, or a step of the tree where a turn in a queue had been.

Find the associative operation, and the tree does the rest.

The reading. Mark Harris, "Optimizing Parallel Reduction in CUDA": slides, undated and old, and still the best hour to be spent on this subject, if the caution I gave is kept in mind. Whitehead and Fit-Florea, "Floating Point and IEEE seven five four Compliance for NVIDIA GPUs", for the order of a sum. Harris, Sengupta and Owens, "Parallel Prefix Sum, Scan, with CUDA", a chapter of the book called GPU Gems Three, for the scan and its uses. The programming guide, on the atomic functions and on the warp shuffle. Milakov and Gimelshein, "Online normalizer calculation for softmax", of two thousand and eighteen: nine pages, and every one of them earns its place. And Johnson, Douze and Jegou, "Billion-scale similarity search with GPUs", the part on selection.

At the desk you will find the tree drawn; a warp's shuffle traced step by step; the scan traced up and down on eight numbers; and the online normalizer proved equal to the safe form, with the proofs the paper left out. At the bench there are two labs for the device and one for the pencil. One device lab computes softmax three ways and times them. The other seeds a race on purpose, and catches it.

That is our account of what is not multiplication. Next time, multiplication itself. I have called it the solved problem for six chapters, and it is time to say how it was solved, and what precisely the solution consists of. Here is the question to take away. A matrix multiplication can be written in three lines, and those three lines will be correct. What is it that the rest of a vendor's library is doing?

Mind where the bytes are, sir.

*-- End of Chapter Six.*
