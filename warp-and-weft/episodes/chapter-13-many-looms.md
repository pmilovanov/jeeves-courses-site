# Chapter Thirteen -- Many Looms

*Warp and Weft -- An Audio Course in GPU Programming*

## Eight Copies, One Answer

Good day, sir.

I left you with a question. A model is being trained on eight devices at once, a copy of the model on each, and each has computed gradients from its own share of the batch. Before any optimizer may take its step, every device must hold the same thing. What must travel, between whom, and how many times?

I said *the same sum*, and I should be exact. PyTorch's own account is that what each device ends by holding is the average of the eight sets of gradients. A sum and an average differ by a division; where the division is done, no page I have read says. The question stands; but hold on to the word average, for that is what is written into each copy.

Now see why the question is a new kind of question. In twelve chapters nearly every byte we counted moved inside one device, or between it and its own host. The thesis has been that performance is decided by where the bytes are. Today there are many looms, sir, and some of the bytes are on another device altogether; and the road between two devices is narrower than the road inside one.

So the order of the day is this. First the roads: what joins one device to another, and how wide each is by its maker's own figure. Then the operation that answers our question, which has a name, and the library that performs it. Then that operation walked, move by move, and its bill. Then its home, which is training. And then inference, where two other ways of sharing a model among devices put quite different things on the wire.

## Part One -- The Links

Begin with a road you know. In our fifth chapter the host's memory and the device were joined by a bus, P C I Express, and for the H one hundred NVIDIA's preliminary figure was sixty-four gigabytes a second in each direction. We set that beside the three point three five terabytes a second between the device's memory and its own arithmetic, and the ratio was some fifty to one.

Two cards in one server can speak to each other across that bus. But NVIDIA makes a second road for the purpose, directly from card to card, and it is called **NVLink**. An H one hundred, in the form that is built into servers, has eighteen of these links. NVIDIA's own article on the card gives the figure for all eighteen together: nine hundred gigabytes a second, which it calls the "total bandwidth". And it gives the figure for one: a link delivers what it calls an effective twenty-five gigabytes a second, in the article's words "in each direction". The article is of two thousand and twenty-two and calls its figures preliminary. The nine hundred stands on NVIDIA's page for the card today; the twenty-five I have found nowhere else.

Be careful with that nine hundred, for NVIDIA prints it on several pages, and only one of them says total. It is a total, for one card's eighteen links, counting both directions. Eighteen links at twenty-five each way is, by my multiplication, four hundred and fifty out and four hundred and fifty in. And what no page I have read says is how one card's eighteen links are shared among its neighbours. In NVIDIA's server of eight such cards, the D G X H one hundred, the links pass through switches. So the rate between one pair of cards is printed nowhere, and I shall not give you one.

What I can give you is the comparison, by my division. Nine hundred is seven times the bus's total of a hundred and twenty-eight, and NVIDIA says seven itself. And the device's own memory bandwidth is more than seven times my four hundred and fifty: another seven, mark, and against a product of mine that no page prints, so do not take it for a limit. NVLink is the widest road out of a device, and it is still several times narrower than the road inside.

And between one server and the next, which the trade calls nodes, there is a third road: a network. The network NVIDIA fits by default in that server is called **InfiniBand**. The server's manual lists eight network cards, each of up to four hundred gigabits a second. Gigabits, mark, not gigabytes. By my division one such card is fifty gigabytes a second: narrower again.

So there are three widths. Inside a device, terabytes a second. Out of a device to the others in its server, some hundreds of gigabytes in all. Between servers, some tens to each network card. Every form of parallelism we meet today is a decision about which bytes to put on which of those roads.

## Part Two -- The Collective

Now the operation. Eight devices each hold an array of the same length. When it is over, each must hold one array, the same on all eight, and each element of it is the sum of the eight elements that stood in that place.

That has a name. It is an **all-reduce**. You know half of the word already. In our sixth chapter a reduction took many numbers and an associative operation and left one result, and the threads of a thread block did it as a tree. An all-reduce is a reduction done across devices, with its result handed back to all of them. The library I am coming to defines it in a sentence: each rank, it says, "will provide an array" of so many values "and receive identical results".

A **rank**, in that sentence, is one participant: for us, one device with the process that drives it. They are numbered from zero.

An operation of this kind, in which a group of ranks all take part in one exchange, is called a **collective operation**, a collective for short. There are five that matter, and two of their names will sound familiar and mean something new, so let me set them out slowly.

A reduce: every rank gives an array, and one rank, which is called the **root**, ends with the sum. A **broadcast**: the root has an array, and every rank ends with a copy. The all-reduce: every rank gives, and every rank receives the sum.

Then the two with familiar names. In our fifth and sixth chapters a gather was a read at an address fetched from memory, and a scatter a write to an address that was computed. Here the words mean other things.

A **reduce-scatter**. Take four ranks, each with an array cut in four parts. The arrays are summed, part by part. Then the sum is scattered: rank zero ends with the first part of the sum and nothing else, rank one with the second part, and so on. Every rank gave a whole array, and each got back a quarter of the answer.

An **all-gather**. Four ranks each hold one part. When it is over, every rank holds all four parts, set end to end. Nothing is added; the parts are only collected.

The names are the trade's, from an older standard for parallel programs, the Message Passing Interface, M P I for short; and they are not our kernels' gather and scatter.

Two facts about these five, both stated by the library's own documentation, and we shall need both. A reduce followed by a broadcast is equivalent to an all-reduce: gather the sum at the root, then give everyone a copy. And a reduce-scatter followed by an all-gather is equivalent to an all-reduce. See why. After the reduce-scatter the whole sum exists, a part of it on each rank; and an all-gather is exactly what hands every rank all the parts. There are two ways to build the thing, then, out of its parts.

The library is NVIDIA's, and it is called N C C L; the letters stand for NVIDIA Collective Communications Library, and its makers say them as the word *nickel*. Three things about it.

First, what a collective is, on a device. It is not a copy done by the host. N C C L's documentation says it "implements each collective in a single kernel handling both communication and computation operations". A kernel, sir, launched on a stream, like any kernel of our fourth chapter; and the call that launches it returns, the documentation says, when the operation has been "enqueued to the given stream". Everything our fourth chapter said of asynchronous work holds of a collective.

Second, a difference. This kernel cannot run alone. In the documentation's words it "will wait (and potentially block the CUDA device) until all ranks in the communicator launch their NCCL kernel", the communicator being the group of ranks. That is to say: one device that is late holds up all eight. And all eight must ask for the same thing; the documentation warns that ranks which disagree about the count or the type risk a hang or corrupted data.

Third, what it is for. NVIDIA says it in one sentence: "the AllReduce collective is heavily used for neural network training". That is the home use, and we shall come to it. First, how is an all-reduce actually done?

## Part Three -- The Ring, Walked

Take the plain way first: a reduce, then a broadcast, with one device as the root. Seven devices each send their whole array to the root. The root adds seven times. Then the root sends the finished array to each of the seven. Fourteen transfers of a whole array, and every one of them passes through the root. NVIDIA's own note says where a root hurts, and says it of a broadcast: all the data has to get out of the root, "hence the bottleneck is on the root rank". Our plain way is worse than the note's case, for this root sends the whole array seven times over. The gloss is mine: eight devices have eight roads out, and the plain way goes at the pace of one.

The better way uses the second recipe: a reduce-scatter, then an all-gather. I shall walk it for four devices, because the paper that proves it best possible walks four. The paper is by Patarasuk and Yuan, and they credit the parts of the method to others before them.

The cast. Four devices, numbered zero to three, standing in a ring, and each sends only to the next: zero to one; one to two; two to three; and three back round to zero. Each device holds an array, and each array is cut into four pieces, also numbered zero to three. The paper calls them segments and N C C L calls them chunks; both words are spoken for in this course, so I shall say pieces, and they are not the allocator's. Sixteen pieces in all. When we finish, every device must hold four finished pieces, each the sum of four.

The first half, the reduce-scatter. It takes three moves, and I shall follow one piece through all three before I show you the rest. The piece is piece three.

Move one. Device zero sends its piece three to device one. Device one adds what arrives into its own piece three: a sum of two.

Move two. Device one sends that piece three on to device two, which adds it into its own: a sum of three.

Move three. Device two sends it on to device three, which adds it into its own: a sum of four. Piece three is finished, and it has finished at device three.

Now the rest. No device was idle while I told you that. At every move all four were sending at once, each a different piece, and each piece made the same journey, begun one place further round. That is the paper's rule, in my words: a piece sets out from the device just after the one whose number it bears, and goes round until it comes home. Piece zero sets out from device one and finishes at device zero. Piece one sets out from device two. Piece two sets out from device three.

Where are we? Each device holds exactly one finished piece, the one that bears its own number. That is a reduce-scatter: the sum, scattered, one piece to a rank.

The second half, the all-gather. Nothing more is added; the finished pieces are only copied round. The paper says only that this half too takes three moves on a ring; the order I give you is mine, and the plainest. Move one: every device sends its finished piece to its neighbour, who writes it down. Move two: every device sends on the piece it has just received. Move three: the same again. And every device holds all four finished pieces.

Count what crosses the wire, and how many times. Each device sent six pieces, three in each half, and each piece was a quarter of the array. Six quarters: one and a half arrays sent by each device, and as much received. With eight devices it is fourteen pieces of an eighth: one and three quarters. The rule is one fewer than the number of devices, doubled, and then divided by the number of devices: a figure that creeps up toward two and never reaches it.

That count is the paper's own for the ring: a piece from every device at every move, in each half. And NVIDIA's note agrees with it. For every element, it says, an all-reduce needs one fewer than the number of devices, doubled, of what it calls "data transfers"; the best time is the size of the array over the bandwidth, times the figure I have just given you, which creeps toward two; and this holds, in its words, "independent of the algorithm used (ring, tree, or other) as long as they use point-to-point operations". And the paper proves that no method can do with less, so long as nothing is compressed and what is sent is whole numbers.

Three things to notice about the ring.

Every device's road carries the same load at every move, and there is no root. That is its whole virtue over the plain way: the same bytes cross, but all the roads are used at once.

Its price is the number of moves. Six for four devices, fourteen for eight, one after another. The paper says so itself: the number of rounds "is proportional to the number of processes". It names the usual alternative, which it calls butterfly-like, a name you met inside a warp in our sixth chapter: it finishes in the fewest rounds there can be, and its pattern, the authors say, can set messages contending for the same links.

And the third is our sixth chapter again. Piece three was added in the order of the devices: zero, one, two, three. Piece zero was not; its sum was begun at device one and finished at device zero. Floating-point addition is not associative; so the ring's answer need not be, bit for bit, the answer one device would have got by adding in order, and one piece's rounding may differ from the next piece's. The standard names floating-point addition as exactly this case. What the collective promises is not that the devices get the right answer. It is that they all get the same one: PyTorch's page says "bitwise identical in all processes".

One caution, and it is a firm one. I have walked a ring because a paper walks it and because N C C L names it. N C C L names six other methods beside, a tree among them, describes none of them, and says it chooses "based on the node topology and architecture". Two of the seven, by my reading, have the switch itself do some of the adding, which is not point to point at all. Which method it uses on a given server, no page I have read says.

## Part Four -- Gradients in Buckets

Now the home use. The arrangement has a name: **data parallelism**. The authors of PyTorch's module for it describe it as a technique that "replicates the model on every computational resource to generate gradients independently". A copy of the model on each device; a different share of the data to each; and the gradients brought into agreement before anyone steps.

Recall the step, from our ninth chapter. Run the model forward. Compute the loss and run it backward. Take the optimizer's step. Clear the gradients. And recall what the backward pass leaves behind: for every weight, one number, its gradient; an array exactly as large as the weights, in single precision, four bytes a number.

So what travels? The gradients. Not the weights: PyTorch's documentation says, "Parameters are never broadcast between processes." The weights were broadcast once, before the first step, so that all eight copies began identical. If every device then applies the same averaged gradient with the same optimizer, they stay identical, and nobody need send them again. After the all-reduce each device takes its own optimizer's step, and the documentation has a nice phrase for it: "From the optimizer's perspective, it is optimizing a local model."

How many times? Here is the detail that matters. Not in one piece. The gradients are not sent as one array, nor one layer at a time. PyTorch sorts them into **buckets**: groups of neighbouring layers' gradients, each bucket about twenty-five mebibytes by default, a mebibyte being a little more than a megabyte. Why buckets? PyTorch's authors say they had observed that collectives are more efficient on large arrays. It is our fifth chapter's rule, one large transfer beats many small ones; and, by my gloss, each small all-reduce would pay for a launch and for eight devices keeping time.

And when? This is the cleverest part, and it is why the buckets are not larger still. The backward pass computes gradients from the last layer toward the first. PyTorch does not wait for it to finish. In its documentation's words: "When gradients in one bucket are all ready, the Reducer kicks off an asynchronous allreduce on that bucket", the Reducer being the part of the module that does this. The last layers' gradients are already crossing the wire while the first layers' are still being computed. Only at the end does the backward pass stop and wait for the outstanding all-reduces.

So walk a step on one of the eight devices. The forward pass, as on one device. The backward pass begins. The bucket that holds the last layers' gradients fills first, and its all-reduce is enqueued; the device carries on computing. Another bucket fills and follows, always in the same order on every device, for all the ranks must ask for the same thing. The backward pass ends, and the device waits for the outstanding buckets to come home. Then every gradient on it is an average of eight, and it steps.

There is the answer to the question I left you with. What travels: the gradients, and not the weights. Between whom: among all eight devices. How many times: one all-reduce to a bucket; and within each, by NVIDIA's count, fourteen transfers of every element among the eight.

PyTorch says what that overlapping is worth: the module's "performance advantage comes from overlapping allreduce collectives with computations during backwards". Its authors measured it on thirty-two devices in four servers: for two networks, steps faster by thirty-eight and by thirty-five parts in a hundred. And here our last chapter returns. A compiler that takes the whole backward pass and compiles it as one piece leaves, by the same documentation, no moment in the middle at which a bucket's all-reduce can be launched: they are all launched when it has finished. So PyTorch has a special arrangement that breaks the graph of operators at the buckets' boundaries, to get the overlap back. Two kinds of saving, pulling against each other.

Now the bill, and I mark what is mine. A model of a billion weights has four gigabytes of gradients on each device. Among eight devices, if the all-reduce is done as the ring does it, each device sends one and three quarters times that, seven gigabytes, and receives as much, on every step. And those seven gigabytes cross the narrow road.

Count what crosses the wire, and how many times; for that bill does not depend on the batch. The gradients are as large as the model, whether they came from sixty-five thousand tokens or from a thousand.

So consider two ways of using eight devices. In the first you keep each device's batch as it was, and do eight times the work a step. The multiplications on each device take as long as before, and the all-reduce is added beside them. In the second you keep the whole batch as it was, and deal it out, an eighth to each. Now each device's multiplications take an eighth of the time, and the all-reduce is exactly as large as before. Set beside the multiplications, it is by my count eight times what it was.

Those two ways have names. To grow the work with the devices is **weak scaling**. To hold the work and deal it among more devices is **strong scaling**. And I owe you that second word from our fourth chapter. I said there that training spread thin across many devices becomes bound by the host. The article I took it from said strong-scaled, and the word did not reach you. It is in strong scaling that each device's kernels shrink until the host cannot keep up; and it is in strong scaling that the all-reduce comes to dominate.

One measurement, with its arrangement, and it is old. The authors of PyTorch's own paper on the module, in two thousand and twenty, trained a vision network, ResNet fifty, on up to two hundred and fifty-six devices in a shared cluster whose hardware, they say, varied from job to job. They report that it led to what they call a hundred per cent "slow down in each iteration compared to local training". Each step took twice as long as on one device; so, by their own sum, two hundred and fifty-six devices did the work of a hundred and twenty-eight. I take that for the first kind, each device keeping its own batch, though the passage I read does not say so in terms; and the authors themselves suspect slow links among the last hundred and twenty-eight.

A figure for scaling that does not say which kind it is tells you nothing.

## Part Five -- Inference on Many Devices

At inference nobody computes a gradient. What, then, is there to send? It depends on how the model is shared among the devices, and there are three ways that matter.

The first sends nothing. Put a whole copy of the model on each device and give each its own requests. The engines call that data parallelism too, though it is not training's; vLLM's documentation says of an ordinary model that "each deployed server is fully independent". Of an ordinary model, mark: we shall meet the exception. It answers the question of more requests. It does not answer the question of a model too large for one device. The paper on tensor parallelism states that limit of data parallelism outright: "the model must fit entirely on one worker".

For that, the model itself must be cut. One way is to cut it between layers, the first layers on one device and the rest on the next, and pass the activations along; that is called pipeline parallelism, and I name it and leave it. The way that concerns us is **tensor parallelism**. TensorRT-LLM's documentation puts it shortly: "Each GPU holds a portion of the weights and processes the same input tokens". That is to say, every device takes part in every layer.

How is a layer cut? The fullest account I have read is in a paper called Megatron L M, which is a paper about training, which calls the idea model parallelism within a layer, and which credits earlier work for it. Attention is cut by heads: each device holds some of the heads, and the multiplications for a head are done on the device that holds it.

The feed-forward part of a layer is two multiplications with a nonlinearity between. The first matrix is cut by its columns, so that each device computes a share of the inner numbers, whole and finished, and applies the nonlinearity to its own share. The second is cut by its rows, so that each device multiplies its own share of the inner numbers by its own rows. What each device then holds is as wide as the layer's output, and is only its own part of a sum.

And then the parts must be put together. The paper's sentence: "The output of the second GEMM is then reduced across the GPUs". Reduced across the devices: that is an all-reduce. The true output is the sum of the eight partial ones; and every device needs the whole of it to begin the next layer.

How many times? By that paper's count, two all-reduces a layer on the way forward: one after attention, one after the feed-forward part. I must tell you whose count that is. It is a training paper's. No engine's page that I have read gives a count at inference; the vLLM authors' paper of two thousand and twenty-three says only that the devices "constantly synchronize intermediate results via an all-reduce operation", and that it uses N C C L to do it. So: two a layer, by a training paper, and I take it to hold at inference.

That paper measured what the all-reduces cost, and here is strong scaling measured: one model of one point two billion weights, one batch of eight samples, and more and more devices of the V one hundred generation, with the model cut among them. On two, four and eight devices the speed was one point six four, two point three four and two point nine eight times that of one. Eight devices, three times the speed. The authors' reason: "the per-GPU computation decreases and the memory bandwidth and communication overheads begin to dominate".

Now set that beside the gradients, for the contrast is the point. What crosses the wire here is a layer's output: so many numbers for every token in the step. It does not grow with the number of weights, as the gradients did. It grows with the model's width, with the tokens in the step, and with the depth. That reading is mine. And it means that at decode, with one new token to a request, tensor parallelism is a great many small all-reduces, each of which must find all the devices ready; and at prefill, far fewer for the tokens they carry, and larger. And the stored context is cut too: by the vLLM paper, each device keeps only the part of the K V cache that belongs to its own heads.

The third way is for a particular kind of model. In a **mixture of experts** the feed-forward part of a layer is not one network but many, called experts, and a small router sends each token to a few of them. The cut is natural: put whole experts on each device. That is **expert parallelism**.

What must travel? The tokens. A token arrives at a layer on one device; the router chooses its experts; some of them live on other devices. NVIDIA's paper on the matter names the two journeys. **Dispatch**: it "routes tokens from source GPUs to the GPUs hosting their assigned experts". And **combine**: it "aggregates the expert outputs back to the original token locations". Where a token has visited several experts, their outputs are added, each with the router's weight.

How large is one token's journey? For one model NVIDIA gives it exactly: the data for one token is fourteen thousand three hundred and thirty-six bytes in B F sixteen, and half that in the eight-bit float. Which is simply the width of the model: some seven thousand numbers, two bytes each. And how many times? By my reading, once out and once back at every layer that has experts, for every expert a token visits; no page I read gives the count in so many words.

Now see why this fits none of the collectives we have met. In an all-reduce every device sends the same amount, and the pattern never changes. Here, in the paper's words, "Each GPU sends a unique subset of tokens to each destination", and the pattern changes "every forward pass", for the router decides it afresh. The paper draws the contrast itself: "Unlike AllReduce or AllGather where all participants exchange the same data volumes". The trade calls the pattern **all-to-all**. It can be forced into ordinary collectives, and vLLM's general-purpose setting does just that, with an all-gather and a reduce-scatter; NVIDIA's paper says only that a uniform collective cannot handle so irregular a pattern efficiently.

And there is the exception I promised. With experts shared out, the copies of a model are no longer independent: by vLLM's documentation, a copy with no requests of its own must still run an empty pass, because the others are waiting for it. The rank that waits, again.

That leaves a difficulty we have not met. If I do not know how much is coming, nor from whom, how do I receive it?

## Part Six -- The Write Nobody Receives

The answer the newest designs give is that the receiver does not receive at all. The sender writes straight into the receiver's memory.

The idea is older than these machines and comes from networking, where it is called **remote direct memory access**, R D M A for short. NVIDIA's manual defines it in a line: "Accessing memory in a remote side without involvement of the remote CPU". And of the write in particular: "RDMA write operations are performed with no notification to the remote host."

Set that beside an ordinary message. An ordinary message takes two: one side sends, the other receives, and the two calls must match; the manual says the receiver must already have set out a buffer for it. This kind takes one. The standard I mentioned, M P I, calls it **one-sided** communication, and says what makes it so: one process specifies everything, "both for the sending side and for the receiving side". And it gives the very reason we have just met: the receiving side may not even know who will write to it. N C C L has the same thing, by the same name: a rank may write into another's memory "without requiring the target rank to issue a matching operation".

It sounds as though the receiver need do nothing. It need do nothing at the time. It must have done a good deal beforehand, and that is the part worth learning. Five things; I have assembled them from the network's manual and from NVIDIA's paper, and the order is mine.

One. It must have registered the memory. **Registration** tells the network card where the memory is, and it pins it. The manual: "The registration process pins the memory pages". You know pinned memory from our fifth chapter: memory the operating system has promised not to move. A stranger is going to write there without asking; it had better still be there.

Two. It must have granted the right. Permissions are set when the memory is registered, and remote write is one of them.

Three. It must have told the writer where, and handed over a key. Every registered region has a remote key, the manual says, given to the other side's network adapter to allow it access. That is to say: the writer names an address in someone else's memory, and shows the key.

Four. A connection must have been set up between the two.

Five. The buffer must be ready, with room for every writer. In the design NVIDIA's paper describes, and credits to an earlier library called DeepEP, every pairing of an expert with a sending rank has a place of its own set aside in advance. The paper's reason is to avoid synchronization. Mine is plainer: no sender asks first, so two senders must never be given the same place.

And there are things the receiver does not get, and must arrange otherwise. The chief is notice. The write arrives unannounced. So how does the receiver know the tokens have come? By a second, smaller thing sent after the data, whose only meaning is: it is there now. N C C L calls it a **signal**, and promises that when the signal is seen, the data it speaks for has been delivered. The standard states the principle: an ordinary message does two things at once, moving the data and bringing the two sides into step, and the one-sided design, in its words, "separates these two functions". Our fourth chapter would have predicted it. The write is asynchronous work with nobody waiting for it; so the waiting must be asked for separately.

And order holds only within one connection. What one sender writes to one receiver arrives in the order it was written. Between one sender's writes and another's, nothing is promised.

What is the receiver spared? A copy, and its processor's attention. That is the whole purpose.

Two more things, to keep the picture honest. The manual I have quoted is about a host's memory and a network. A network card that reads and writes a device's memory directly is a further thing, with a name of its own, GPUDirect R D M A. It asks more. Pinning, there, is done to the device's own memory, and by NVIDIA's driver, not by the operating system. And inside one server none of it is needed: by NVIDIA's paper, devices joined by NVLink can write into one another's memory with an ordinary store from inside the kernel; it is across servers that the write becomes a network's.

And where have I found the one-sided write at work at inference? In expert parallelism, by name: vLLM's documentation, in a preview of a version not yet released, lists a one-sided way of sending the tokens over NVLink beside a two-sided one. The same page says of one of its receive buffers that "senders write into it directly"; whether that is the same buffer, the part I read does not say. I looked for the one-sided write in another place, the moving of a K V cache from one server to another, and found no source that says it is done so.

## The Bill

What does the day's matter cost, in bytes moved and operations done?

An all-reduce among so many devices moves, for every element, one fewer than the number of devices, doubled, of transfers, by NVIDIA's count. Shared evenly, each device sends a little under twice the array and receives as much; and among them all there is one addition an element for each device but one. A ring spreads that over every road at once and pays in moves. Done by a root, the same bytes all pass one door.

In data-parallel training the array is the gradients: as large as the weights, four bytes a number, the whole of it once a step, a bucket at a time, launched while the backward pass still runs; and copied into the buckets and out again besides. It does not shrink with the batch. In tensor parallelism at inference the array is a layer's output: by a training paper's count twice a layer, growing with the width, the tokens and the depth, and not with the number of weights. In expert parallelism it is the tokens themselves, out and back, to wherever the router sends them. And a one-sided write costs the receiver nothing at the time, and pinned memory, a key and a ready place beforehand.

The chief points, for the last time.

The roads between devices are narrower than the road inside one: NVLink between cards, a network between servers, each by its maker's figure, and the nine hundred a total and not a pair's.

A collective is an exchange among all the ranks; in N C C L it is a kernel on a stream, which waits for every rank. An all-reduce gives every rank the same sum. A ring does it with no root: a reduce-scatter and then an all-gather. Every device gets the same answer, which need not be one device's answer.

Training sends gradients, in buckets, during the backward pass. Count what crosses the wire, and how many times: the gradients are as large as the model whatever the batch, so under strong scaling the all-reduce comes to fill the step.

Inference sends nothing between whole copies of an ordinary model; a layer's output under tensor parallelism; tokens under expert parallelism, by a pattern nobody knows beforehand, and so, in the newest designs, by a write that nobody receives.

And the debt. The question I left you with: gradients, among all the devices, one all-reduce to a bucket, and for every element one fewer than the number of devices, doubled. Paid; and with it a word I owed our fourth chapter.

At the desk you will find the roads side by side with their makers' figures, the ring drawn move by move for four devices, and the bill a step for each of the three forms of parallelism. At the bench there is the ring done with a pencil, and the bill of a step under each kind of scaling; and for two devices, a collective to be timed and a training step to be scaled.

The reading. NVIDIA's user guide for N C C L, on its collective operations: short, and exact. The note on performance that goes with N C C L's tests, for the count. Patarasuk and Yuan, "Bandwidth optimal all-reduce algorithms for clusters of workstations", for the ring and the proof. PyTorch's design note on distributed data parallel, with one caution: by its own statement it describes an old version; and beside it Li and others, "PyTorch Distributed", for the measurements. Shoeybi and others, "Megatron L M", its section on cutting a layer. NVIDIA's paper on expert parallelism in N C C L. The standard of the Message Passing Interface, on its collectives and on one-sided communication. And the first three chapters of NVIDIA's manual on R D M A, old as it is, for what a registration is.

And the question for next time. Nearly everything I have told you has borne one maker's names: the warp, the thread block, the tensor core, NVLink. Suppose that tomorrow the device is another maker's. Which of what you have learned goes with you, and which stays behind?

Mind where the bytes are, sir.

*-- End of Chapter Thirteen.*
