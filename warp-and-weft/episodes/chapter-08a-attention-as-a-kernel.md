# Chapter Eight, the first part -- Attention as a Kernel

*Warp and Weft -- An Audio Course in GPU Programming*

## The Library, Called Twice

Good day, sir.

I left you with a question. Attention is, on paper, two matrix multiplications with a softmax between them. Each of the three is solved on its own: two by the library, and one by the single pass of our sixth chapter. If every part is solved, why did it take a new kernel, written by hand, to make attention fast -- and what was wrong with calling the library twice?

Let me first show you that the question is a fair one, because the people who invented the thing expected the library to serve. The paper that introduced the transformer, Vaswani and others, of two thousand and seventeen, compares its attention with an older kind, and says of its own: "While the two are similar in theoretical complexity, dot-product attention is much faster and more space-efficient in practice, since it can be implemented using highly optimized matrix multiplication code."

That was the expectation. Highly optimized matrix multiplication code: the solved problem of our last chapter. And for five years that is how attention was commonly computed. Then, in two thousand and twenty-two, a group at Stanford and Buffalo, Tri Dao and four others, published a kernel that computed the same function, exactly, several times faster, in a fraction of the memory. They called it FlashAttention. It has been rewritten three times since, and I shall take you through all four, because each rewriting is a chapter of this course turned into a decision.

This is the centrepiece, sir, and it is long, so I have cut it in two. In this first part: attention as it was computed, and its bill; the one idea that makes the new kernel possible; the first kernel; its backward pass, which is the half of the story that belongs to training; and the second kernel. In the second part, the two generations that followed, on newer devices, where the trouble turns out not to be the bytes in global memory at all.

Four debts fall due. In our second chapter I said that attention would be brought under the flat part of the roof. In our fifth, that the pattern of the tile would return with considerable ingenuity added. In our sixth, that the online normalizer had a larger use, and that fusion would be the chief instrument of this chapter. And in our seventh, that warp specialization would have its beat. The first three are paid today. The fourth waits for the second part.

## Part One -- Attention, Billed

You know the arithmetic, and I name it only to fix the words. There are queries, keys and values. Each is a matrix with one row for every token of the sequence and one column for every dimension of the head. Vaswani's paper says what is done with them in a sentence: "The output is computed as a weighted sum of the values, where the weight assigned to each value is computed by a compatibility function of the query with the corresponding key."

In matrices, three steps. Multiply the queries by the keys: that gives a square matrix of scores, one row for each query and one column for each key. Take the softmax of each row: that gives a square matrix of weights, of the same size. Multiply the weights by the values: that gives the output, which is the size of the inputs again.

Now look at the shapes, because the shapes are the whole trouble. Take the example the FlashAttention paper takes: a sequence of one thousand and twenty-four tokens, and a head dimension of sixty-four. Each input is a thousand and twenty-four by sixty-four. In half precision that is about a hundred and thirty kilobytes. But the matrix of scores is a thousand and twenty-four by a thousand and twenty-four: about two megabytes. Sixteen times the size of an input. And the matrix of weights is as large again. The inputs are small. The output is small. Between them the computation swells to sixteen times their size, twice over, and then shrinks back.

And where do those two large matrices live? The paper sets out the standard implementation as three numbered lines, and I shall give them in its own words, for which you need one translation. The authors call global memory H B M, for high-bandwidth memory, which is the kind of chip it is made of. Line one: load the queries and keys from H B M, compute the scores, write the scores to H B M. Line two: read the scores from H B M, compute the softmax, write the weights to H B M. Line three: load the weights and the values from H B M, compute the output, write the output to H B M.

Count the crossings of the square matrix. Written as scores. Read as scores. Written as weights. Read as weights. Four times across global memory, for a matrix whose only purpose was to be consumed by the next step.

That is what calling the library twice means. Each multiplication, inside itself, is everything our last chapter described: tiled three times over, pipelined, on the tensor cores. But a library's kernel must put its answer somewhere, and the only place two separate kernels have in common is global memory. So the first multiplication writes two megabytes that nobody asked to keep. The softmax, a kernel of its own, reads them and writes two more. The second multiplication reads those. Every part is solved. The traffic is in what passes between the parts.

Let me put a figure on it, and it is my own count from the paper's three lines. In our example the square matrix crosses four times and the small matrices once each: nearly nine megabytes of traffic for one head. The arithmetic is some two hundred and seventy million operations. Divide, and the operational intensity is about thirty operations per byte. For long sequences it settles at half the head dimension: thirty-two. And the ridge point of the H one hundred, we said in our second chapter, is about three hundred.

So there is the debt of the second chapter, with a number on it. Attention, computed by the library called twice, stands a tenth of the way to the ridge. And notice why no cleverness inside the multiplications can help. The first multiplication produces an output as large as its own work: for every sixty-four multiply-adds it must write one number. Its intensity cannot much exceed the head dimension however well it is tiled. The fault is not in any kernel. It is in the seams.

There is worse, and the second FlashAttention paper says it of the same standard implementation: "As most of the operations are bounded by memory bandwidth, the large number of memory accesses translates to slow wall-clock time." Most of the operations: for in practice the softmax is not the only thing between the two multiplications. There is a mask, to stop a token attending to tokens that come after it. In training there is dropout. Each, done as an operation of its own, is another reading and another writing of the square matrix. The first paper draws the time of standard attention as a bar in five segments -- multiply, mask, softmax, dropout, multiply -- and though the drawing prints no figures, to the eye the two multiplications are the smallest of the five.

And one thing more, which belongs to training alone. To run the step backwards one needs the matrix of weights again. So the standard implementation not only writes it: it keeps it, from the forward pass to the backward pass, for every head of every layer. Two megabytes a head in our small example; and it grows as the square of the sequence. That is the memory of our first chapter's debt, in one of its largest items.

## Part Two -- The Softmax a Tile at a Time

What would we like to do? We know the pattern, from our fifth chapter and our seventh. Never let the square matrix reach global memory. Compute a tile of it on the chip, use it on the chip, and throw it away.

For the two multiplications that is plainly possible: our last chapter was about nothing else. A tile of queries and a tile of keys give a tile of scores. A tile of weights and a tile of values give a contribution to the output. The obstacle is the thing in the middle. A weight is a score, exponentiated, and divided by the sum of the exponentials *along the whole row*. To turn one tile of scores into weights, it seems, you need the row's total, and the row's total needs every tile. The first paper puts it in four words: the softmax, it says, "couples columns of K".

But you have met this obstacle and seen it removed. It is the obstacle of our sixth chapter, and the remedy is the *online normalizer* of Milakov and Gimelshein; the later papers of this chapter call it the online softmax, and you will meet it under that name. There, a thread walked along a row carrying two numbers: the maximum so far, and the sum so far of the exponentials, each taken relative to that maximum. When a larger maximum arrived, the sum already gathered was scaled down to match, by one multiplication. And so one pass served where there had been two. FlashAttention cites that paper, and takes its step a tile at a time instead of a number at a time.

And it adds one thing, which is what makes a single kernel of it. Carry a third quantity. Carry the output so far.

Let me walk it for a single query, since each query's row is its own affair.

The cast. One query. The keys and values, arriving a tile at a time. And three things the query carries from tile to tile: a maximum, a sum, and a partial output. The maximum begins at minus infinity. The sum and the partial output begin at zero.

A tile of keys arrives, with its values. First move: the scores. The query is multiplied against each key of the tile, giving one score for each.

Second move: the maximum. Compare the largest score of this tile with the maximum carried. If the tile has a larger, the carried maximum rises.

Third move: the rescaling. If the maximum rose, everything already gathered was measured against the old maximum and is now too large. So multiply both the carried sum and the carried output by one factor: e to the power of the old maximum less the new. That factor is at most one. If the maximum did not rise, it is exactly one, and nothing changes.

Fourth move: the tile's own contribution. For each key of the tile, take e to the power of its score less the maximum. Add that number to the sum. And add that number, times the key's value, to the partial output.

Then the next tile. Scores, maximum, rescaling, contribution. And so to the end of the row.

At the end, one division: the partial output, divided by the sum. That is the query's row of the output, and it is the same function that the three-step method computes. Not an approximation of it. The first paper proves that, by induction over the tiles, and the desk has the proof. The word the authors insist on is *exact*. In floating point the two methods add in different orders, and so agree to the rounding and not to the bit, as our sixth chapter would lead you to expect.

Look at what the query needed. Never the whole row of scores. Never the whole row of weights. One tile of each, for as long as it took to use them, and three carried quantities that are no larger than one row of the output. The square matrix has been computed, every element of it, and has never existed.

I should say that there are two ways of keeping the partial output. The first kernel kept it divided by the sum at every step, so that it was always a true output for the keys seen so far. The second kernel, and every one since, leaves the division to the end, as I have told it, which saves a multiplication a tile. And a caution for the desk: two of the papers print this step with the factor upside down. The recurrence in the Desk Volume is derived there and not copied, and one of the pencil labs shows what the misprinted form does to the numbers.

## Part Three -- The First Kernel

Now build the kernel round that idea. The first paper names two techniques, tiling and recomputation, and it carries them out by a third thing you know: fusion, which it calls kernel fusion. Recomputation belongs to the step backwards, and I shall come to it. Fusion first: all five operations of that five-segment bar -- multiply, mask, softmax, dropout, multiply -- done by one kernel, on tiles, on the chip.

And note, for the other workload, that this forward kernel, without the dropout, is exactly what prefill runs: nothing in it is peculiar to training. Its statement of purpose is one sentence: "Our main goal is to avoid reading and writing the attention matrix to and from HBM." And its statement of principle is another, which might stand at the head of this course: "We argue that a missing principle is making attention algorithms IO-aware -- accounting for reads and writes between levels of GPU memory."

The procedure. I give the first kernel as its paper gives it, and I ask you to mark the order of the two loops, because it is not the order you would guess and it did not last.

The cast. Shared memory, of a given size. The queries, keys and values in global memory. And, also in global memory, the three carried things for every query: the partial outputs, the sums and the maxima.

The outer loop is over tiles of keys and values. Load a tile of keys and a tile of values into shared memory. Then the inner loop, over tiles of queries. Load a tile of queries, and with it their carried outputs, sums and maxima. Do the four moves, on the chip. Write the carried outputs, sums and maxima back to global memory. Next tile of queries. And when all the queries have met this tile of keys, the next tile of keys.

How large is a tile? As large as shared memory allows. The paper sets the number of keys in a tile by dividing the size of shared memory by four times the head dimension; my reading is that four small tiles must fit at once, though the paper does not say why four.

What has this bought? The paper proves two things about the traffic, and the second is the one to remember. The standard method's accesses to global memory grow as the square of the sequence. The tiled method's grow as the square of the sequence, times the square of the head dimension, divided by the size of shared memory. Which is the smaller? The square of the head dimension is a few thousand; shared memory, the paper says, holds around a hundred thousand bytes. So the second count is many times the smaller. And read its last clause again: *divided by the size of shared memory.* It is our last chapter's rule in another dress. The more you can hold close, the less you fetch.

And it gives figures. Here I must be careful, because this paper has several speed-ups for several arrangements, and they are commonly quoted for one another. I shall give you one table and its arrangement. On an A one hundred; a model of the size called G P T two medium; sequences of a thousand and twenty-four; forward and backward passes together. Standard attention moved forty point three gigabytes through global memory, and FlashAttention four point four. Standard attention took forty-one point seven milliseconds, and FlashAttention seven point three. And the count of operations *rose*: from sixty-six point six billion to seventy-five point two. More arithmetic; by my division a ninth of the traffic, and a sixth of the time. The paper does not say how it counted the first two of those; the time is a measurement. But if you want the thesis of this course in a single row, sir, that is the row. The paper's caption for it: "HBM access is the primary factor affecting runtime."

Two honest qualifications, both from the paper itself. First, from its appendix: the large gains depend on the mask and the dropout being fused in. At a thousand tokens, by my division of the paper's benchmark tables: with neither, the kernel is about one and a half times as fast as the standard method; with both, more than three times. So tiling and fusion each did part of the work, and the evidence lets you tell them apart.

Second, very little of this was new, and the paper says so. Its kernel began from a fused attention kernel of NVIDIA's own, which they call F M H A, and whose writer the authors thank. The softmax a tile at a time it calls a well-established technique. Even declining to keep the matrix had been done, the year before, by Rabe and Staats, whose paper I have not read: by FlashAttention's account they computed attention in pieces to save memory, and gained no speed by it. What was FlashAttention's own was to do all this for the sake of the traffic and not of the footprint: in one kernel, with the output brought up to date in place, and with the backward pass worked out by hand. To that last I now turn.

## Part Four -- The Step Backwards

Training runs every step twice: forwards, to get the output, and backwards, to get the gradients. And the backward pass of attention, done in the standard way, is worse than the forward.

It needs the matrix of weights, which is why the forward pass kept it. And it makes two more square matrices of its own on the way: the gradient with respect to the weights, and the gradient with respect to the scores. Each is written to global memory and read back. By my count of the standard procedure as the paper prints it, that is seven further crossings of a square matrix, besides the keeping.

FlashAttention's backward pass declines all of it, and the manner is the lesson. It does not keep the matrix of weights. It computes it again.

Consider what that means. When the backward pass needs a tile of weights, it has the queries and the keys: they are the inputs, and they are still there. So it multiplies a tile of queries by a tile of keys, again, as the forward pass did. To turn those scores into weights it needs each row's maximum and each row's sum -- and those it did keep. Two numbers a row from the forward pass, in place of a whole row of weights. The second kernel keeps one number a row: the maximum plus the logarithm of the sum, which the trade calls the **log-sum-exp**. One exponential then gives each weight directly, with no running maximum and no rescaling, because the answer to the row is already known.

The name for this is **recomputation**. The paper relates it to an older practice, **gradient checkpointing**, in which a network keeps only some of its intermediate results and recomputes the rest; and it says what is different here. Checkpointing, in every implementation the authors knew of, trades speed for memory: you save the memory and you pay in time. Here the recomputation is *faster* than the standard method's keeping. To recompute a tile of weights costs a multiplication on the chip. To read it back costs a journey from global memory. And we know which of those the machine has to spare.

There is one more piece of craft in it, and I mention it because it is the kind of thing that decides whether a tiled kernel is possible at all. The gradient through a softmax needs, for each row, one number that looks as though it requires the whole row of weights at once. The paper shows that this number is equal to a dot product of two rows that are *not* square: the row of the output, and the row of the gradient that arrived from above. Both are the size of the head dimension. So it can be had before the tiles are ever visited, and the kernel never needs a whole row of weights in one place.

Now the bill, honestly. The backward pass has five multiplications where the standard one has four: the fifth is the scores, computed again. So the arithmetic goes up; that was the rise from sixty-six billion to seventy-five in the table I read you. And is the recomputing kernel faster than every alternative? No, and the authors say so. Against NVIDIA's fused kernel, the one that keeps the matrix, they report: "Generally FlashAttention is slightly faster than FMHA in the forward pass and slightly slower than FMHA in the backward pass." And why: "This is because we do not store the attention matrix in the forward pass and recompute it in the backward pass." Overall the two came out within eight parts in a hundred of each other, on the short sequences where that comparison was made.

So what was bought was not chiefly speed against the best alternative. It was memory. Kept from forward to backward, for each head: one number a row, where there had been a row of numbers a row. In our example, a thousand and twenty-four numbers where there had been a million. By the paper's measurements the whole of attention's memory fell by a factor of about twenty at a sequence of four thousand; and the factor grows with the sequence, since the one grows as its length and the other as its square. That is what let sequences become long. And it is the first instalment on the debt of our first chapter: the memory a training step holds is in large part the things the forward pass keeps for the backward, and here is one of the largest of them, declined.

## Part Five -- The Second Kernel

The first kernel was several times faster than what it replaced. It was still, by its author's own later reckoning, slow. The second paper, by Tri Dao alone, of two thousand and twenty-three, opens with the confession. Measured against the best that the tensor cores of an A one hundred could do, the first kernel's forward pass reached between three and five tenths, and its backward pass less; while an optimized multiplication, it says, reached eight or nine tenths. The traffic through global memory had been dealt with. Something else was wrong, and the paper's phrase for it is work partitioning: who does what, among the blocks and among the warps.

Three changes. Each is a chapter of ours.

The first change is to the softmax, and its reason is our sixth chapter's subject under a new name. The paper divides the kernel's arithmetic into the multiplications and everything else, and observes that on an A one hundred the tensor cores do the first kind some sixteen times faster than the ordinary units do the second. Its conclusion is that an operation which is not a multiplication is, in effect, sixteen times as expensive as one which is. The operations that are not multiplication are a small part of the count and a large part of the time. So it removes some. This is where the division of the partial output is put off to the end, as I told it when we walked the softmax. One multiplication a tile, saved; and it was worth a paper's attention, because of what kind of multiplication it was.

The second change is to the loops, and it is the one I asked you to wait for. The first kernel's outer loop ran over the keys, and its inner over the queries, and so the three carried things had to live in global memory, fetched and written back at every step. Turn the loops round. Let the outer loop run over tiles of queries, and the inner over tiles of keys. Now a tile of queries stays where it is while every tile of keys comes past it. So its carried maximum, its sum and its partial output can stay on the chip from first to last, and be written to global memory once, at the end.

And see what else follows. The tiles of queries have nothing to do with one another. Each can be given to a block of its own. The first kernel gave one block to each head of each sequence in the batch, which fills a device only when heads and sequences are many. With one long sequence and few heads, most of the device stood idle. Now the blocks are as many as the tiles of queries, and a single long sequence fills the device by itself. The author does not claim these two ideas. He writes that they were first suggested and implemented by Phil Tillet, in the attention kernel of the Triton language; and the credit should travel with them.

The third change is inside a block, among its warps. A block has a tile of queries and a tile of keys to multiply, and four warps to do it. How is the work divided? The first kernel divided the keys among the warps: each warp took all the queries against a quarter of the keys. But then each row of the output is a sum to which all four warps contribute. They must write their partial results to shared memory, meet at a barrier, and add them up: a reduction, through shared memory, at every step. The second kernel divides the queries instead: each warp takes a quarter of the queries against all the keys. Now each row of the output belongs to one warp entirely. The paper: "There is no need for communication between warps."

You will recognise both halves of that from our last chapter, where a long sum divided among workers needed a reduction afterwards, and I ask you to notice which memory this change is about. Not global memory. Shared memory. The first kernel had removed the journeys to global memory, and what was left to remove was traffic *on the chip*. Hold on to that. It is the theme of the second part.

And the backward pass? It is divided the other way: one block to each tile of *keys*, streaming over the queries. That suits the two gradients that belong to keys and values, which each block can gather on the chip and write once. But the third gradient belongs to the queries, and every block has a contribution to make to every query's. So many blocks must add into the same places in global memory. And for that there is exactly one instrument, which we met in our sixth chapter. The paper, in which d Q is the name of the queries' gradient: "We use atomic adds to communicate between different thread blocks to update dQ." You will remember what an atomic addition does not promise. It promises that every addition occurs. It does not promise the order. So the gradient with respect to the queries may differ, in its last bits, from one run to the next; and the package that ships this kernel offers a deterministic backward pass as an option, described in its own documentation as slightly slower and using more memory.

What did the three changes come to? By the paper's measurements, about twice the speed of the first kernel. And against the yardstick it had set itself: on an A one hundred, in the forward pass, up to seventy-three parts in a hundred of the theoretical maximum of the tensor cores.

That figure wants its qualifications, and then its due. It is the author's measure: he counts only the operations of the multiplications, by a formula, and divides by a peak of his own stating. It is the best case and not the typical one. But take it for what it is, and set it beside where we began. The library called twice stood a tenth of the way to the ridge. This kernel, on its author's showing, runs at some seven tenths of the flat.

I owe you one honesty about that. By my own count of bytes, the tiled kernel's intensity is about the number of queries in a tile: a hundred or so, which is still short of the ridge. What carries it the rest of the way is, I believe, the L two cache, serving the keys and values that are read again for every tile of queries; and that is my inference, as it was in our last chapter, which no paper counts. The rate the author measured is the evidence that the kernel gets there.

With that said, the debt of our second chapter is paid: attention has been brought under the flat part of the roof, and not by a faster multiplication. By two memories: the global, which the first kernel cleared, and the shared, which the second did.

## The Bill, So Far

Attention is two multiplications with a softmax between. Between the steps stands a square matrix sixteen times the size of the inputs, in our example, and computed the standard way that matrix crosses global memory four times in the forward pass, and more with a mask and a dropout. The intensity of the whole, by my count, is about half the head dimension: some thirty operations per byte, against a ridge point of three hundred. Each multiplication is solved. The traffic is in the seams, and no library call can remove a seam.

The remedy is to compute the square matrix a tile at a time and never to set it down. What makes that possible is the online normalizer of our sixth chapter with one thing added: beside the maximum and the sum, each query carries its partial output, and when the maximum rises all that is carried is scaled down by one factor. The result is exact.

The first kernel, of two thousand and twenty-two, tiled and fused, and the row its paper prints is the thesis of this course: more operations, a ninth of the traffic, a sixth of the time.

The backward pass does not keep the matrix of weights. It keeps one number a row and computes the weights again: five multiplications where there were four, and a thousand numbers kept where there were a million. Against a kernel that keeps the matrix it is a little slower backwards, and its authors say so. What it buys is memory, and with memory, length.

The second kernel, of two thousand and twenty-three, turned the loops round, which took what each query carries out of global memory and otherwise left that traffic as it was. The carried things now stay on the chip, and one long sequence fills the device; it divided queries and not keys among the warps, so that nothing need pass between them through shared memory; and it removed a multiplication a tile from the part of the kernel that is not multiplication. Its backward pass adds into the queries' gradient atomically, and so is not bit for bit repeatable unless asked to be. By its author's measure it reaches seven tenths of the peak of an A one hundred's tensor cores.

That was the state of things in two thousand and twenty-three, and it is where this first part stops. Then came a device with faster tensor cores, and the same kernel, run on it unchanged, used a third of what the device could do. Here is the question to carry into the second part. If the bytes are where they should be, and the multiplications are on the tensor cores, what is left to be slow?

*-- End of Chapter Eight, the first part.*
