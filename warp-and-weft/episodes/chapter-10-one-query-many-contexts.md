# Chapter Ten -- One Query, Many Contexts

*Warp and Weft -- An Audio Course in GPU Programming*

## Sixty-Four Lengths

Good day, sir.

I left you with a question. Sixty-four requests are being decoded together. Each brings one new token. Each has a context of its own length, kept in pages that may lie anywhere. One kernel must serve them all. What is that kernel handed, so that nobody's context need be padded to the longest?

It is a short chapter, because the answer is short. But five debts fall due in it, from five earlier chapters, and I shall name each as it is paid. And since the last chapter belonged to training, this one belongs to inference; training will come in as the contrast, for the two workloads answer this question differently, and the difference is instructive.

## Part One -- One Query

Begin with the shape of the work, which our eighth chapter gave in a sentence and left for now.

In decoding, each request has exactly one new token at each step. That token is one query. It must be scored against every key the request has stored, the scores passed through a softmax, and the stored values averaged by the result. One row of the square of our eighth chapter, where prefill and training computed the whole square. The documentation of vLLM's own kernel puts it plainly: "Since this kernel is a single query attention kernel, each sequence only has one query token."

Now bill it, as this course bills everything. One query: for each head, a row of numbers. A context of some length. For every token of that context, the kernel reads a key and a value. Each number of the key is multiplied and added once, for the score. Each number of the value is multiplied and added once, for the output. Two operations on a number; and in half precision a number is two bytes. So, by my count, about one operation for every byte. And notice what that figure does not depend on. Not on the length of the context: twice the context is twice the bytes and twice the operations. Not on the size of a head. And not on the batch.

That last is the point. In our second chapter a batch lifted the linear layers up the slope of the roof, because sixty-four requests share one reading of the weights. Attention has no weights to share. Every request reads its own stored context, and nobody else's. The makers of FlashInfer, the attention library that several engines now use, say it in a clause: "the operational intensity of attention kernels is irrelevant to batch size". And the reason is given by the authors of the engine called Orca. Their paper proposed scheduling requests a step at a time, so that a request may join or leave between any two tokens; **iteration-level scheduling** is their name for it, and others say **continuous batching**. Their sentence: "Since the Attention operation is not associated with any model parameters, applying batching to Attention has no benefit of reducing the amount of GPU memory reads by reusing the loaded parameters across multiple requests."

So, to set it under the roof: one operation per byte. And mark that this is not the *one* of our second chapter. That was the linear layer's: one token through the weights, which sixty-four requests make sixty. Attention's one is counted otherwise, and sixty-four requests leave it at one.

Against which ridge point? Not the tensor cores'. A single query is a vector, not a matrix, and FlashInfer's paper says that for a query of one it uses the ordinary arithmetic units, the tensor cores, it says, wanting sixteen rows at the least. The ordinary units' ridge point on the H one hundred is twenty, as our seventh chapter found. One against twenty. Decode attention, in this plain case, is memory bound, twenty times over, and no batch will lift it.

One qualification, and a name you will meet. Most models now let several query heads share one head of keys and values: **grouped-query attention**. By the same count a group of eight stands at about eight, still short of twenty; yet the FlashInfer authors found the ordinary units too slow for that case, and send it to the tensor cores. My figure is the roofline for the plain case. It is not a measurement.

There is the second chapter's debt, and I can now pay it in a figure. I said there that the stored context is traffic which a batch does not share, so that a batched decode step stands further to the left than I had drawn it. Take the model the vLLM authors describe: twenty-six gigabytes of weights, on a card with room for about twelve gigabytes of keys and values. A batch of sixty-four, counting the weights alone, stands by the plain rule at sixty-four operations per byte; I said about sixty. With the cache full and read at every step it stands, by my count, at about forty-three. A third further left. That is the whole step's figure, and the step is mostly linear layers, the tensor cores' work: set it against their three hundred, not against twenty. The context adds bytes in proportion to its length, and almost no arithmetic.

And it is the ninth chapter's debt too. Inference keeps nothing for a backward pass. What it keeps, the K V cache, it holds not through one step but across all of them; it grows by a token at every step; and all of it is moved at every token.

## Part Two -- The Obvious Way

Now the difficulty in the question. The contexts are of sixty-four different lengths, and an array on this machine is a rectangle.

The obvious remedy is **padding**. Find the longest. Make every other as long, by filling its tail with tokens that mean nothing. Now there is a rectangle, and with it goes a second array, the **attention mask**, of ones and zeros, to say which positions are real.

Two things can be padded so, and they are billed differently. Pad the stored context, and the padding is memory *held*: our fifth chapter counted that. Pad the tokens passing through the layers, and the padding is *computed on*. Training pads the second kind, and training is where the cost is plainest.

Look at how PyTorch's documentation writes attention out. Every score of the rectangle is computed, real or padding. Then, where the mask forbids, an infinitely negative number is added, so that the softmax gives that position nothing. In the form the documentation writes out, the mask does not shorten the work. It cancels work already done. And the linear layers before and after know nothing of masks at all: every padded token goes through every multiplication.

So in training the padding is computed on, and the remedy there is to have less of it. The Hugging Face library has a setting that groups examples of nearly the same length into the same batch, and its documentation says what for: "to minimize padding and be more efficient". The reasoning, in my words: group by length, and the longest of each batch is close to the rest. In training that pays. Hold on to that, for I shall claim presently that at decode it does not.

Now serving. The vLLM authors state the case against padding in one sentence: "A straightforward batching technique would pad the inputs and outputs of the requests to equalize their lengths, wasting GPU computation and memory." And NVIDIA, of its own engine for language models, TensorRT-LLM, which offers both a padded mode and what it calls a packed one: "As the packed mode is always more memory-efficient and faster than the padded mode, support for padded mode may be removed in the future."

How much is wasted? Take our sixty-four lengths, and suppose them spread in even steps from very short up to the longest. Then by my count the real tokens fill a shade over half the rectangle. A kernel that read its padding would ask memory for nearly twice the bytes it needed; and this is a kernel that does nothing but wait for bytes.

And there is a worse case, which NVIDIA's page gives in a footnote. The modern engines put requests that are decoding in the same step as requests whose prompts are still being read. A decoding request brings one token. A prompt may bring two thousand. NVIDIA: "Padding sequences in the generation phase, that contain a single token, to the length of the maximum input sequence is inefficient use of resources." By my count, sixty-three single tokens and one prompt of two thousand are two thousand and sixty-three tokens of real work. As a rectangle they are a hundred and twenty-eight thousand. Sixty-two times.

I must not overstate it. It is said that nobody pads, and that is not so. Hugging Face's own routine for generation pads a batch of prompts, on the left, and for a reason of correctness: a language model, its documentation says, "is not trained to continue generation from padding tokens". NVIDIA's padded mode was still there in the release I read. What is true is narrower. The serving engines I have read do not pad the *data*: neither the tokens passing through the layers, nor the stored context. How they avoid it is two arrangements, one for each.

## Part Three -- The Batch Laid Flat

The first is for what passes through.

The authors of Orca noticed that almost nothing in a transformer cares which request a token belongs to. A linear layer multiplies each token by the weights. A normalization treats each token alone. Only attention needs to know whose token is whose. So for everything else, drop the rectangle. Lay every token of every request end to end, in one array as long as the sum of the lengths, which their paper describes as being "without an explicit batch dimension". Their name for the arrangement is **selective batching**: batch token by token wherever the operation allows, and let attention alone know of requests. Our sixty-three single tokens and one prompt become one array of two thousand and sixty-three rows, and every row is real work.

FlashInfer's name for an array so arranged, which it takes from an older library, is a **ragged tensor**; PyTorch says jagged, and NVIDIA says packed. And attention, which does need to know where each request begins, is handed one small array more: the **offsets**. Take three requests. The first brings two tokens, the second one, the third four. The offsets are zero, two, three and seven. Request by request, where it starts; and at the end, the total. You have met that array, sir. It is the exclusive scan of the lengths, from our sixth chapter, with the sum appended. The observation is mine; the libraries call it offsets, or cumulative lengths, or an index pointer, and none that I read calls it a scan.

So the tokens that pass through are laid flat, and an array of offsets is handed over. *Do not make the data fit the kernel. Tell the kernel the shape of the data.*

But the stored context is not laid flat, and the reason is in how it changes. A flat array of every request's keys, end to end, would have to be moved along every time a request in the middle grew by a token; and every request grows by a token at every step. FlashInfer's documentation gives the reason in a clause: packing is not efficient there, because the length of each request changes over time. What changes at every step wants a different arrangement. You know it already.

## Part Four -- The Table Handed Over

It is the block table of our fifth chapter. The stored context is kept a fixed number of tokens at a time, wherever there is room, and a table says which are whose. Our fifth chapter called those portions blocks, as vLLM does. FlashInfer calls them pages; and since this chapter is about to fill with thread blocks, I shall say *pages*, and mean the same thing. The table keeps its name.

Our fifth chapter left the kernel that reads through that table for later. Here it is: vLLM's own kernel, first published in two thousand and twenty-three, read in its source as it stood at a later release. I shall say what it is handed, and then walk it.

Of what it is handed, four things matter. The queries: one for each request and head. The cache: every page of keys and of values that this layer has. The block table: one row for each request, and in that row the numbers of its pages, in order. A small rectangle, I own, as wide as the longest request's count of pages; but a rectangle of page numbers, not of keys. And the lengths: one number for each request. The size of a page it is not handed at all: that is fixed when the kernel is compiled.

That is the answer to the question I left you with. The contexts are never copied, never moved, never made equal. The kernel is given a table and a list of lengths, and finds its own way.

Now the walk. The cast: one thread block, a hundred and twenty-eight threads in four warps. It serves one head of one request; the grid has a block for every head of every request. The row of the table that belongs to its request. And a strip of shared memory with room for one number for each token of the context.

First, each warp takes a page. The first warp the first page, the second the second, and so round again. To take a page, the warp reads one number from the table, the page's number, and from it works out where the page lies. That is the gather: one look at the table for each page.

Second, the warp's threads spread along the page, side by side, each group of threads taking one token's key. Each computes that token's score against the query and writes it to the strip.

Third, when every score is in the strip, the block finds the largest, by a reduction. Then every thread goes back along the strip and replaces each score by e to the power of that score less the maximum; and the block sums them, and divides.

Fourth, the warps go through the pages a second time, by the table again, and this time read the values, weight them, and add.

Fifth, the partial sums are reduced across the block, and one warp writes the output.

Four things to notice.

The threads of a warp run *along* a page, and never one thread to a page. That is the fifth chapter's rule, kept; the paper says that it assigns a warp to read each block, their block being our page, to ensure coalesced access.

The softmax is the *safe form* of our sixth chapter, in two passes over a strip: the maximum first, then the exponentials. It is not the online normalizer of our sixth chapter, which our eighth set to work. This kernel was adapted, its source says, from an NVIDIA kernel, and it inherits that kernel's limit: shared memory in proportion to the context.

The end of the last page, which is not yet filled, is dealt with inside the kernel, by the length. A token beyond the length is kept out of the maximum by a selection, not a branch, and left out of the sum.

And the third chapter's debt. I worried there about a batch of unequal sequences with one thread to a sequence: thirty-one short ones waiting for one long one. No kernel I have read does that. A request is given a thread *block*, not a thread. Every thread of every warp is at work on the same request, so no warp is at odds with itself. What unequal lengths produce instead is blocks that finish at different times. The Orca authors say so of their own kernel: its thread blocks have "different characteristics and lifetimes (which is often discouraged by CUDA programming practice)"; and they add that they found it worth doing all the same, for the launches it saved. We shall come to what it costs.

Now the gather's price, which our fifth chapter said would be paid here at every token. First a correction of my own. I said there that the scattered step came once in thirteen megabytes. Thirteen megabytes is a page across all forty layers of that model. A kernel serves one layer, and a thread block one head. At sixteen tokens to a page and a head of a hundred and twenty-eight numbers, what a warp runs along between two looks at the table is, by my count, about four thousand bytes. The conclusion stands, for four thousand bytes is still a great deal beside thirty-two. But the figure was the wrong one.

And the price has been measured twice, with different answers.

The vLLM authors, against the kernel theirs was adapted from, found theirs slower by between twenty and twenty-six percent, by their own account. Their chart prints no figures; measured from its drawing, it shows more than that at the smaller of its two batches. And they list three causes together: reading the table, extra branches, and handling unequal lengths.

The FlashInfer authors, two years later, measured a newer kernel on an H one hundred, and took the hardest case: one token to a page. At decode they found a paged cache within a point or two in eighty-five of an unbroken one.

Different kernels and different years. What I conclude is modest: at decode, a careful kernel has made the table a small cost. At prefill, on the H one hundred, it is not small: about a tenth, by the authors' text, and most where the unbroken cache has help that the paged one cannot have. Our eighth chapter supplies the reason: the Tensor Memory Accelerator fetches a tile that lies in one piece, and as these kernels stand it does not follow a table.

## Part Five -- Unequal Lengths

Two things remain: why sorting the requests does not help, and what does.

Why not group the requests by length, as training does? Count the bytes of a step. The weights, once, however many requests share the step. And the stored contexts: the sum of all their lengths. That second term is a plain sum, with nothing in it that joins one request to another. Deal the same requests into steps any way you please, by length or as they came, and the sum is the same sum. Grouping saved bytes in training because there the padding was read. Here nothing is padded, so there is nothing for grouping to save. And if grouping means smaller batches of like lengths, it costs. By my count, on the model I spoke of: sixty-four requests that fill the cache between them move about thirty-nine gigabytes in one step. Sort them into two steps of thirty-two, and the two steps move sixty-five gigabytes, because the weights are read twice. The Orca authors add the cost in time: an engine that will only batch like with like must wait for like requests to arrive.

No maker's page among those I read says this in so many words. I give it as mine, resting on the two sentences I quoted in Part One.

But it needs a qualification, and an honest one. Unequal lengths do cost something: not bytes, but balance. One thread block to each head of a request means a block's work is as long as its request's context. The short ones finish; their multiprocessors stand idle; the long ones run on. The FlashInfer authors measured something of the kind, on an H one hundred, with sixteen requests, for plain multi-head attention, which is their strongest case. Their measure is the share of the card's bandwidth that a kernel achieves. The FlashAttention kernel of our eighth chapter reached seventy parts in a hundred with equal lengths, fifty-eight with lengths spread evenly, and fifty-three with a few long contexts among many short. A smaller share of the bandwidth achieved; and the authors put it down chiefly to work unevenly dealt.

The remedy they use is not to sort the requests. It is to deal the *work*; their paper calls it **load-balanced scheduling**, and credits the idea to an earlier scheme for matrix multiplication.

Walk it. Three requests, with contexts of ninety tokens, twenty and ten. Four thread blocks. A hundred and twenty tokens among four blocks: a fair share is thirty. So cut the ninety into three chunks of thirty. Now deal the chunks out, longest first, each to whichever block has the least so far. The three thirties go to three blocks. The twenty goes to the fourth. The ten goes to whichever has least, which is the fourth again. Thirty apiece.

And see what has changed. The blocks are no longer one to a request. Their number is fixed by the card, and each is handed a list of chunks.

The long request is now served by three blocks, each producing a partial result, and partial results can be joined. What each carries the paper calls an **attention state**: a partial output, and the log-sum-exp of our eighth chapter, which is our sixth chapter's pair, a maximum and a sum, folded into one number. The joining is associative and commutative, so the pieces may be joined in any grouping and in any order. Cutting a long context among several blocks is the split K of our seventh chapter, applied to attention. With it, their kernel held seventy-three, sixty-five and seventy-three, where the other fell to fifty-three.

And where is this dealing done? On the host, once a step. And here our fourth chapter returns. A CUDA graph, you recall, wants the same launch every time: the same grid, the same pointers. But the lengths change at every step. So the lengths are not made arguments of the launch at all. The host works out the deal, which the library calls the *plan*, and writes it into a buffer whose address never changes. The kernel, launched with the same grid at every step, reads its orders from the buffer; the library calls that the *run*. One plan serves every layer of the step. The lengths are data. Tell the kernel the shape of the data: and tell it in memory, so that the launch need not change; so long, that is, as the number of requests is the same. For another number, another graph, as our fourth chapter found.

One last thing. Today vLLM's first choice of kernel on these cards is a build of the FlashAttention of our eighth chapter, and the call its ordinary path makes hands over both arrangements at once: the queries laid flat with their offsets, and the cache in pages with its table. To that call a decoding request is a stretch of queries one token long. A prompt is a longer stretch.

And a prompt may be too long for one step. Then it is cut, and fed a chunk at a step, in the same batch as the requests that are decoding. The name is **chunked prefill**. vLLM's documentation gives its purpose as balancing, in its words, "compute-bound (prefill) and memory-bound (decode) operations". To the kernel, as I understand it, a chunk is only a longer stretch of queries, attending to what the earlier chunks stored. One call, both phases, no data padded.

## The Bill

One query a request, against that request's whole stored context, at every token.

What it costs. About one operation per byte, by my count, whatever the length, the head or the batch; against the ordinary units' ridge point of twenty. Memory bound, in the plain case, and a batch does not lift it: attention has no weights to share. With the context counted, the whole of a batched decode step stands further left than our second chapter drew it: about forty-three where the plain rule gave sixty-four, on one model with its cache full, and that against the tensor cores' three hundred.

What the kernel is handed. For what passes through the layers: a ragged tensor, every token end to end, and an array of offsets. For what stays, the K V cache: pages, a block table, and the lengths. Nothing is copied to make a rectangle. Padding, where it is read, is paid for in every layer; a step of sixty-three decoding tokens and one prompt, padded, is paid for some sixty times over.

What the table costs. A look for each page, in each of two passes, and the threads of a warp running along the page. Measured, with the branches and the unequal lengths counted in, at a fifth to a quarter by its authors' own summary, and at more in their chart; and at next to nothing, at decode, in a later kernel.

What unequal lengths cost. No bytes. Balance: blocks that finish early and wait. In training, where the padding is computed on, grouping by length pays. At decode, where nothing is padded, it mends nothing, and costs a second reading of the weights. Dealing the work does mend it: long contexts cut into fair shares, dealt to the blocks, their attention states joined; planned on the host once a step, and handed over as data, so that the launch need not change.

And the debts. The second chapter's, the stored context put back into the step. The third's, unequal sequences: a block to a request, not a thread. The fifth's, the gather priced at every token. The eighth's, the shape of decode. The ninth's, what inference keeps. Paid.

The reading. Kwon and others, "Efficient Memory Management for Large Language Model Serving with PagedAttention": the sections on batching and on the kernel. vLLM's page on paged attention, which is marked as history and is a patient account of that kernel, step by step. The FlashInfer paper, of Ye and others: the scheduler, and the appendix on what the gather costs. The Orca paper, for the batch laid flat. And NVIDIA's page on attention in TensorRT-LLM, the part on padded and packed tensors.

At the desk you will find what four forms of the same batch hand a kernel, side by side; the paged kernel's arguments and its launch as its source prints them; the bill of a decode step; and the work dealt out, on paper. At the bench there are two labs for the device and two for the pencil. One runs a decode step padded with a mask, padded with lengths, and paged, and bills each by what it asks of memory. One deals the work of unequal contexts among the blocks and joins the pieces. The pencil labs do the sums, and deal the work by hand.

That is one query and many contexts. Do not make the data fit the kernel; tell the kernel the shape of the data. Next time we turn to the numbers themselves. A decode step waits for bytes, so the plainest way to hasten it is to make every number smaller: sixteen bits, eight, four. Here is the question to take away. A weight is stored in eight bits, in a format for which the engine has no kernel of its own. What happens then?

Mind where the bytes are, sir.

*-- End of Chapter Ten.*
