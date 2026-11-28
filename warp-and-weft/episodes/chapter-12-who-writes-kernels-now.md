# Chapter Twelve -- Who Writes Kernels Now

*Warp and Weft -- An Audio Course in GPU Programming*

## The Kernel You Did Not Write

Good day, sir.

I left you with a question. A training step is slower than it should be, and it launches a great many kernels. Before you write or rewrite a single one, how do you find out which of them the time went to?

Before I answer it, two things I said in asking it want putting right. I said the step launches some thousands of kernels. I have read no count of them, and I should not have given one. The nearest figure I can offer is of another thing. One paper's table counts the framework's operations in the pieces into which its compiler cuts a model's forward pass, at inference: some hundreds of operations to a piece, and anything from one piece to a score of them to a model, on the averages of its three collections. That is a count of operations and not of launches, and of a forward pass alone. A training step adds a backward pass and an optimizer. Many, then; how many, nobody I have read says.

And I said that every kernel in this course so far was written by hand. By people, yes. But not always in the language of our own kernels, and not always by the people who use them. The fourth attention kernel of our eighth chapter is written in a language I promised to name today. And the attention library of our tenth chapter, FlashInfer, does not ship its kernels ready made: by its authors' account it compiles them from a template, when the work arrives, to suit the work.

Which brings me to the real subject. Look at the kernels a training step runs, or a decode step. The multiplications come from a library that the maker of the card wrote. Attention comes from a kernel that one small group of researchers wrote. And the long remainder, the elementwise arithmetic and the reductions, may have been written this morning, by a compiler, while you waited.

So there are two questions today, and they belong together. Who writes the kernels you run? And when a step is slow, how do you find the kernel that is to blame, among so many that are not yours? I shall take the writers first: the compiler that fuses, then two languages that are not the one we learned. Then the instrument.

## Part One -- The Compiler That Fuses

Go back to the fusion of our sixth chapter, and take the plainest case of it. An activation function is applied to a large array, and then a second one to the result. Written in the ordinary way, in PyTorch, that is two kernels. The first reads the array from memory, does a little arithmetic, and writes an array back. The second reads what the first wrote, does a little arithmetic, and writes again. Our sixth chapter named the remedy: fusion. Put both in one kernel, so that the value in the middle never leaves a register. There, and in the attention kernels after it, people did the fusing by hand.

Why does the framework not do it for you? Because of how it runs your program. It takes your lines one at a time and launches a kernel for each as it reaches it; PyTorch calls that eager mode. The paper I shall come to puts the trouble in a sentence. "The framework only has visibility of a single operator at a time, and thus cannot automatically perform optimizations, like fusion or scheduling, that cross operator boundaries."

An **operator**, there, is one of the framework's own operations: an addition, a multiplication of matrices, a softmax. One line of your program, more or less. To fuse two operators, something must see both before either is launched.

That something is a compiler. PyTorch has one, and one asks for it by a function called torch compile. You hand it your model, and it hands you back something that behaves as your model does. What happens in between has two halves, and the documentation names them: TorchDynamo and TorchInductor. I shall say Dynamo and Inductor.

Dynamo watches your program run and writes down the operators it would have launched, as a graph, without launching them. Not the CUDA graph of our fourth chapter, which is of launches; this one is of operators, drawn before any kernel exists. That is the hard half, and it is not ours. Inductor is the half that concerns us. It takes the graph of operators and writes kernels for it.

Here is Inductor's procedure, one move at a time. First it breaks the large operators into small ones. The paper's own example is a logarithm to the base two, which becomes a natural logarithm and a multiplication by a constant. The paper's word is **decomposition**. Second, it looks at every pair of small operators in which one reads what the other wrote, and asks whether the two may be fused into one kernel. Third, it scores the pairs that may. The paper lists what the score counts, and the second item on its list will sound familiar: "estimated bytes of memory traffic saved by the fusion". Fourth, it fuses the best pair, and begins again, until no pair is left that may be fused.

Mark two things about that procedure. It is greedy: it takes the best fusion it can see, and nothing says the result is the best possible. And it fuses only where it is sure of being right. The paper gives a case: if one kernel writes an array forwards and its reader reads it backwards, those two cannot be fused. An operator the compiler does not know at all is simply left as it was, to run as PyTorch would have run it.

And how much does the fusing matter? PyTorch's documentation says it plainly. "The single most important optimization that inductor performs is fusion." It gives the reason too, and it is the thesis of this course in another man's words: fusion is crucial, it says, "especially for newer GPUs where the bottleneck is memory bandwidth". There is a second compiler of this kind, called X L A, behind the framework TensorFlow. Its own page calls fusion its "single most important optimization". Two makers, the same sentence.

There are two directions in which to fuse, and PyTorch's documents have names for them. To fuse operators that follow one another, so that the value between them is never written, is **vertical fusion**. That is our sixth chapter's fusion. The other is **horizontal fusion**: to gather work that lies side by side, not end to end, into one launch. The compiler's page gives as its example a group of multiplications scheduled together. And you have met the word: the foreach form of our ninth chapter's optimizer, doing each operation across every array of weights at once, was in its own page's image fusing horizontally. The first kind saves bytes. The second, as I read it, chiefly saves launches.

Now the figures, and they need their arrangement more than most. The paper is by Ansel and forty-eight others, from two thousand and twenty-four. It measured rather more than a hundred and eighty models, on one card, an A one hundred, with the compiler as it stood in the summer of two thousand and twenty-three, set to its most thorough mode, max autotune by name, and with the CUDA graph on. Averaged over all of them, it reports two point two seven times the speed at inference, and one point four one times at training. For the transformers alone the gain is on the whole smaller: about one and a half times at inference in single precision and about two in half; about one and a quarter and one and a half at training. The authors add that later versions do better.

Three things about those figures. The time to compile is left out; they are of a model already compiled. Max autotune is not the mode you get by default. And *training*, there, means one forward and one backward pass, and the authors say in terms, "excluding the optimizer". So the long tail of small kernels in our ninth chapter's optimizer is not in the measurement at all.

Why is training the smaller gain? The paper says only that training "is a much harder compiler problem than inference". The backward pass has to be worked out ahead of time before there is anything to compile.

The paper also took the compiler's improvements away, one at a time, on its transformers, in half precision. The compiler fuses in two places: once early, where it copies a small operator into whatever reads it, which the paper calls inlining; and once in the procedure I have just walked. Take away both, and the compiled model is slower than if you had never compiled it: about four fifths of the uncompiled speed at inference, about three fifths at training. Why? Because the decomposition is still done. The compiler has broken large operators into small ones, and now nothing puts them together again. The paper says so itself: "we rely on fusions to recombine them".

What does the compiler not write? The multiplication. In its default mode the multiplications of matrices still go to the library of our seventh chapter. Only under max autotune does the compiler try kernels of its own against the library's, and it times them to choose. The solved problem stays solved by the people who solved it.

And two costs. The first calls are slow, because the compiling happens then. I have one tutorial's figures for a toy and no machine to go with them, so I give no number: many times the cost of an ordinary call, to be earned back only over many calls. That is **just-in-time compilation**: the kernel is written and compiled when it is first wanted, not before. And the compiler makes assumptions about what it is handed, the shapes of its inputs among them, and checks them at every call. Break one, and it compiles again: recompilation, the documentation calls it. A batch that was sixty-four and arrives as sixty-three may be enough. By default it will do that eight times for one piece of your program, and then give up and run that piece in the ordinary way. A serving engine in the middle of its work does not care to be surprised so, and the documentation has a mode in which nothing new is compiled at all.

One mode more, for it is our fourth chapter over again. The compiler can capture the kernels it has written as a CUDA graph and replay them. The documentation calls the mode reduce overhead, and says when it is worth having: it is "useful for small batches". You recall why. A small batch is where the host cannot enqueue as fast as the device can run. A decode step for a few requests is exactly that; so, we said then, is training spread thin across many devices. The documentation adds two cautions: the mode holds more memory, and it does not always apply. And the paper's table keeps the two savings in proportion, on its transformers: taking away the fusion cost more than taking away the CUDA graph, at inference and at training alike.

One thing remains to be said of this compiler. When it has decided what to fuse, in what language does it write the kernel?

## Part Two -- A Language Without Threads

It writes in a language called Triton. PyTorch's documentation says so: Inductor "specifically works by generating Triton kernels". And the paper says why Triton was chosen: for its "proven ability to generate kernels faster than handwritten libraries", and from simple code at that; the kernels are the faster, mark, not the generating. And so that the code the compiler writes should be code a user can read.

Triton began as a paper of two thousand and nineteen, by Tillet, Kung and Cox, at Harvard. The language of that paper looked like C. Today's is written inside Python. What the two share is the idea, and the idea is a change in who decides what.

Recall what a kernel is, from our first chapter: a function written for one thread and executed by many. The thread asks which element is mine, computes its own index, checks that the index lies inside the array -- the trade calls that check a guard -- and does one element's work. The launch says how many threads to a thread block and how many thread blocks. The language we have written that in is CUDA C plus plus.

In Triton the function is not written for a thread. It is written for what the language calls a **program**, and a program is given a whole stretch of the array at once: one thousand and twenty-four elements, say. Triton's documentation calls that stretch a block. Be careful with the word. Triton's block is a block of data. It is not our thread block, which is a unit of execution. Triton's unit of execution is the program.

So walk the plainest kernel there is, the addition of two arrays into a third, as Triton's own first tutorial writes it. The program asks: which program am I? From that it computes not one index but all one thousand and twenty-four of its indices together. It makes a **mask**: for each index, does it lie inside the array? It loads its stretch of the first array and its stretch of the second, under the mask. It adds them, one thousand and twenty-four additions in one line. It stores the result, under the mask. And that is the whole kernel.

And the launch? It gives a grid, as ours did: so many programs, the length of the array over the size of a block, rounded up. It does not say how many threads.

What is missing, then? The thread. Nowhere does the kernel say how many threads there are, nor which thread takes which element. The compiler decides. The guard has not gone, though. It has become the mask: a load that would fall outside the array is masked off, which is our third chapter's predication, written by you once for the whole stretch.

And what does the compiler decide, having taken the thread from you? The paper of two thousand and nineteen lists it, in the words of our own chapters. It orders the threads so that their accesses are coalesced, where that can be done. It decides which values to keep in shared memory. And where threads read what other threads have written there, it inserts the barriers, by an analysis that looks for exactly the two hazards of our seventh chapter. The coalescing of our fifth chapter and the barriers of our seventh, that paper hands to a compiler.

Triton's documentation puts the two models side by side in two phrases. The model we learned, it calls a scalar program on blocked threads: blocked meaning gathered into blocks, not kept waiting. Its own, a blocked program on scalar threads.

Now I can pay a debt to our third chapter. I told you there that NVIDIA's guide describes a second way of writing kernels, which it calls the tile programming model, and that we should take it up today. A **tile kernel**, in the guide's account, is the same change. "In a tile kernel, the programmer thinks at the level of an entire block: loading a tile of many elements, performing an operation on the whole tile, and storing the result." NVIDIA's block, there, is our thread block. And: "The compiler takes responsibility for mapping tile operations to the hardware threads of each block".

Walk the same addition as a tile kernel. The thread block asks its block index. It loads a tile of the first array and a tile of the second: eight elements, say, for a tile's size must be a power of two, fixed when the kernel is compiled. It adds the tiles. It stores the result. No thread index anywhere. It is a tile much like our seventh chapter's, with this difference: there you laid it out thread by thread, and here the compiler does. By my reading, NVIDIA's tile is what Triton calls a block: a unit of data. And in the C plus plus form of the launch, where our kernels gave the number of threads to a thread block, the guide says one writes the number one. How many threads there really are, the compiler decides.

Two makers, then, one of them the maker of the device, and the same division of labour: you say what happens to a stretch of data, and a compiler says which thread does it. I have read nothing that connects the two, and I claim no descent of one from the other.

Does it follow that in Triton one need not know the machine? It does not, and Triton's own tutorials show it. Its tutorial on softmax works out the occupancy for itself, from the registers and the shared memory the kernel uses, and chooses how many warps to give a row. Its tutorial on matrix multiplication chooses by hand the order in which the programs take their blocks, for the sake of the L two cache; and it lists sixteen settings, of warps and of stages, to be tried in turn and the fastest kept. To try settings and keep the fastest is called **autotuning**. The body of the kernel has no thread in it. The work of making it fast still has.

And how fast is it? The paper of two thousand and nineteen found its multiplication generally level with the library's, the library still ahead on some small shapes. But that was one consumer card of its day, and the paper lists support for tensor cores among the work still to be done. Nearer our own time, the authors of the fourth attention kernel measured their kernel against an attention kernel written in Triton, on a present card, and report theirs faster by more than twice. Those are two different kernels, mark, and not one kernel in two languages. I take from it only this: a kernel is not the fastest to be had merely by being in Triton.

There is another language, and it goes the other way.

## Part Three -- A Language That Keeps Them

Our seventh chapter met CUTLASS: NVIDIA's library, published in source, of the parts from which a fast multiplication is built. Inside it is a smaller library called CuTe, which I shall say as the word *cute*. It is the piece that matters today.

What made the kernels of our seventh and eighth chapters hard to write? Not the arithmetic. The bookkeeping: which thread of which warp holds which element of which tile, in global memory, in shared memory, in a register. Every line of such a kernel is index arithmetic, and every mistake in it is a wrong answer or a slow one.

CuTe's answer is one idea. It describes the arrangement of data and the arrangement of threads by the same kind of object, which it calls a **layout**. The documentation defines it shortly: a layout is a shape and a stride, and it maps a coordinate to an index.

Take NVIDIA's own example. One hundred and twenty-eight threads, arranged as four rows of thirty-two. The shape is four by thirty-two. The strides are thirty-two and one: a step down a row is worth thirty-two, a step along it is worth one. So the thread at row two, place five, is thread two times thirty-two plus five: sixty-nine. That is all a layout is: a shape, a stride, and the sum that turns a coordinate into an index. An array of data has one in just the same way.

And layouts can be combined. Partition the layout of the data over the layout of the threads, and the library works out which element belongs to which thread. In the documentation's words, it "does the mechanical bookkeeping".

See the difference from Triton. Triton takes the thread away. CuTe keeps the thread, and takes away its arithmetic. You still say that there are four rows of thirty-two threads, which are four warps, and that each thread takes four neighbouring elements at a load. You no longer write the sums that find them.

CuTe is written in C plus plus, in its templates, a template being code that the compiler must expand afresh for every kind and size of thing it is used on. That has a cost, which the authors of the attention kernels state. A kernel built from deep templates takes a long time to compile. Their third kernel took the best part of a minute. And every variety of attention wants a kernel of its own, so that, in their words, the earlier kernels "require precompiling hundreds of kernels".

So NVIDIA has put the same ideas in Python, and here I pay the debt of our eighth chapter. The language the fourth attention kernel is written in is called the CuTe D S L. The three letters stand for **domain-specific language**: a language made for one kind of work. Its makers describe it as "a low-level programming model that is fully consistent with CuTe C plus plus abstractions", and they list what it exposes: layouts, and "full control over the hardware thread and data hierarchy".

Low-level, mark. This is not a language that hides the machine. A kernel in it still asks for its thread's index. What has changed is that the kernel is compiled when it is wanted, in a few seconds, and that the machinery around it is ordinary Python. By the authors' own table the fourth attention kernel compiles in two and a half seconds where the third took fifty-five.

Is it as fast as the C plus plus? Here I must be exact, because the maker is not. NVIDIA says, in one place, "without any performance compromises". In another, that its kernels "aim to match", and that "some performance gaps may exist". I have found no figure from NVIDIA either way. And it says of the whole thing that it "is not a replacement" for the library in C plus plus. The one measured gain is in the time to compile, and the measurement is the attention kernel's authors', not NVIDIA's.

And why did those authors move? They give their reasons. The time to compile. That nothing was lost: they call the new language isomorphic to the old, the same structure in other clothes. And who can now contribute; that one is worth having in their words. The approach "enables researchers and engineers with just a few months of GPU programming experience to contribute meaningful extensions without requiring deep expertise in C plus plus template metaprogramming".

So there are three ways of writing a kernel now, and they do not lie in a row from low to high. CUDA C plus plus makes you write everything: the thread, its index, the guard, the launch. Triton and the tile kernel take the thread from you and give it to a compiler. The CuTe D S L leaves you the thread and takes the arithmetic. The desk volume has one small kernel written out in each, the addition of two arrays.

## Part Four -- Who Wrote Which

Let me now go through a step and say who wrote each kernel in it; and let me say first that the list is mine, assembled from what each maker says of its own work. No one has printed it.

The multiplications. In our seventh chapter they came from the library of the card's maker, and what is inside that library its documentation does not say. They come from there still, unless you ask the compiler's most thorough mode to try its own.

Attention. Four kernels in our eighth chapter, from a changing group round one author. The first, by their own account, was "a new CUDA kernel", written by hand, and they listed that among its limitations: every new kind of attention needed another. The second and third were built from the parts of CUTLASS. The fourth is in the CuTe D S L. The framework's own attention can call the second of those kernels, which was taken in; it has two other forms beside.

The elementwise remainder. If you have not compiled your model, these are the framework's own kernels, one to an operator. If you have, they are kernels in Triton that did not exist yesterday, written by Inductor for your model and no other. In training there is the gradient scaler of our eleventh chapter beside them: a kernel of the framework's own, in the language of ours.

And at inference, the engines. Here is the fact I find most telling. The paged kernel of our tenth chapter, which one engine's authors wrote for themselves, is gone from that engine's source. In its place the engine chooses from a list. Two entries are other people's: the attention kernels I have just listed, and FlashInfer, the library made for serving. The third is a kernel in Triton, which by its place in the source is the engine's own. Those authors had fused by hand, too. Their paper fuses the operations that reshape a new token's keys and values and write them into the cache, and says why: "To minimize kernel launch overheads". Launches, mark, and not bytes.

So this is the pattern, and I give it as my reading. Few of the kernels in a step are written by whoever wrote the step. The multiplication is the vendor's. Attention is a specialist's. The rest is the framework's, or, if you ask for it, a compiler's.

And that changes the question we began with. If you wrote every kernel, a slow step is a question about your own code. When you wrote none of them, you cannot even name the kernels you are running. You need an instrument that names them for you.

## Part Five -- Where the Time Went

The instrument is called a **profiler**. PyTorch has one. It is not the profiler of our seventh chapter, mark: CUTLASS has a tool of that name, which tests its multiplications. This one watches a step and tells you where its time went.

Recall the difficulty, from our fourth chapter. A launch is asynchronous. The host writes the kernel down and carries on. So a clock on the host, started before a line and stopped after it, times the writing down and not the kernel. Our fourth chapter gave two remedies: wait before you stop the clock, or set markers in the stream. Neither tells you which of a great many kernels took the time. The profiler's remedy is a third.

It asks the device. The card's maker provides an interface that reports, afterwards, each kernel the device ran, with its timing; PyTorch's profiler draws on it. By my reading, then, the device's times in what follows are the kernels' own. So the profiler notes two kinds of thing, and you must keep them apart in your head. On the host: the operators, when each was entered and left. On the device: the kernels, when each ran. The documentation calls each thing it notes an event; it is not the marker of our fourth chapter.

And it ties the two together. The documentation's word is a **flow**: a line from the host's event that launched a kernel to the kernel it launched. It says why the line is wanted: "with a few exceptions, accelerator kernels are launched asynchronously", accelerator being its word for the device. As we know, the kernel may run well after the operator that launched it has returned.

The profiler gives its findings in two forms. One is a **timeline**, which the documentation calls a trace: the host's events drawn along one line and the device's along another, against the clock. The other is a table, one row to a name, with the times added up. Let me read you a table, and read it to a conclusion. It is one the documentation itself prints, of a small network for images, run forward once. It names no card, and it is old; take it for the form of the thing and not as a measurement.

The table has ten rows and, for the device, two columns of time: one called total and one called self. I shall read the totals first. One row is a label, six are operators, three are kernels.

The label is one the programmer put round the whole call. Its total on the device is eleven point seven milliseconds. That is all the device's time.

The six operators nest: a convolution, which calls a convolution of another name, which calls another, six deep. Each of the six shows the same total: ten and a half milliseconds. What does that tell you? Not that six operators took ten and a half each. One stretch of the device's time is being shown from six depths of the same call.

So ten and a half of eleven point seven went to convolution: nine parts in ten. That is the first conclusion, and it is the one the instrument is for. Whatever else this network does, on the device it barely matters.

Now the three kernels. Their names are not operators' names. One, by its name, rearranges the image into a matrix. The other two, by their names, are multiplications of matrices from the library. So the convolution was done by turning it into our solved problem. And look at the split, which I read from the names alone, mark. The two multiplications took six point three milliseconds between them. The rearranging, the part that is not multiplication, took three point eight: more than either multiplication alone, and nearly four parts in ten of the convolution. A cold call of an old network proves nothing; but it is the shape this course has been describing.

That is the answer to the question I left you with: a profile, read to a conclusion. Find the kernel before you fix it. Had you set out to speed this network by rewriting its activations, you would have been improving, at the very most, a tenth of the device's time.

Now what the table will not bear, for it is easy to ask too much of it. Four things.

First. Each row has two times, and I have read you only one. The other the table calls **self time**. The documentation defines it for the host's columns: a row's total, less the time spent in whatever that row called. Now read it on the device. Five of the six operators show a self time of nothing; they launched nothing themselves. The sixth shows the whole ten and a half as its own. And beneath it the three kernels show their own times, which come to ten point one. The same ten milliseconds, seen twice. Add up the column of self times, by my count, and you get twenty point six, where the foot of the table says eleven point seven. So in a table like this one, check the column against the foot before you add it. No page I have read explains this, and a newer version may print differently; I found it with a pencil, and so can you.

Second: the device's total is not the time of the step. The same table gives the host's total as twenty-three milliseconds. Neither figure is how long the call took by the clock. The host and the device work at the same time, and their times overlap.

Third: this call was made once, cold. Nothing had been run beforehand. The documentation says elsewhere that a first use carries extra cost; and its example for compiled code runs the step once before it measures. A table from a cold call tells you about the cold call.

And fourth: the table cannot show you our fourth chapter's disease, the step that is bound by the host. That is on the timeline. The documentation says what to look for: "large gaps between kernels on the GPU". Such gaps, it says, are often the host's doing: the host spending longer between launches than the device spends on the kernels. Where that is so, the device is waiting to be told what to do, and no kernel in the step is to blame. Rewrite any of them and nothing improves. Find the kernel before you fix it; and first make sure it is a kernel you are looking for.

And for training? The same instrument. By its documentation it notes the operators of the backward pass too, when your step calls for one. And for a long run it has a schedule: skip so many steps, throw away a warm-up, keep a few, and stop. That is how one profiles a training loop: three steps in the middle, not the first and not all.

One thing the instrument, used as we have used it, does not do. It says where the time went. It does not say why a kernel is slow: whether it waits for bytes or for arithmetic. For that the documentation chiefly sends you to another tool, of NVIDIA's, called Nsight Compute, which examines one kernel with the hardware's own counters. And that tool has a price that our fourth chapter would predict: by its maker's account, unless it is told otherwise, it runs the kernels one at a time, each waited for. A step examined that way is no longer the step. Use the first instrument to find the kernel; the second, on that kernel alone, to learn why.

And every profiler costs something. You have had the warning already, from our fourth chapter: a profiler disturbs times as short as a small kernel's. One serving engine's documentation says that those who merely use it "should never turn on profiling", for it "will significantly slow down the inference". Measure a few steps, not a day's work.

Last, the two halves of this chapter meet. Who wrote a kernel changes what the profiler can tell you about it. A kernel of the framework's own sits beneath a row with its operator's name on it. A kernel that the compiler wrote has fused several operators into one, so, as I read it, the operators' names are gone; the documentation says such a kernel appears under a name the compiler gave it, with "minimal information". The more of your step a compiler writes, the less the table reads like your program.

## The Bill

What does the day's matter cost, in bytes moved and operations done?

Take the fusion first, by PyTorch's own count. Two operators on one array, unfused, are two reads and two writes; fused, one read and one write. Half the traffic, for the same arithmetic. A compiler's fusion saves what our sixth chapter's saved, and its own score counts exactly that. Its price is paid elsewhere: the time of the first calls, and a compilation again whenever an assumption fails. The CUDA graph it can capture saves the host's time at each launch; it moves no fewer bytes, and it holds more. The other languages move no bytes of themselves; they change who decides where the bytes go, who works out the index, and how long the compiler takes. And the profiler costs time in the step it watches, and so must watch only a few.

The chief points, for the last time.

The framework launches a kernel for each operator, and can fuse nothing it has not seen whole. A compiler sees the whole graph of operators, breaks it into small ones, and fuses them greedily where fusing is certainly right. Its makers call fusion its most important work. By default it leaves the multiplication to the library.

That compiler writes its kernels in Triton, a language in which the kernel is written for a program holding a stretch of data, and the compiler decides the threads. NVIDIA's tile kernels divide the labour the same way. The CuTe D S L goes the other way: it keeps the thread and removes the index arithmetic and the long compile; the fourth attention kernel is written in it.

So few of the kernels in a step are yours: the vendor's, a specialist's, the framework's or a compiler's.

And therefore the profiler. It notes operators on the host and kernels on the device, and ties each kernel to the operator that launched it. Its table says which kernels the device's time went to. It does not give the step's time; in the documentation's own table its column does not add; and it does not say why. A host that cannot keep up shows as gaps on the timeline. Find the kernel before you fix it.

And the debts. The third chapter's, the tile programming model. The eighth's, the language of the fourth kernel. And the question I left you with. Paid.

At the desk you will find the addition of two arrays written out in each way, a kernel that the compiler wrote, and the table I read you. At the bench there are two labs for a pencil, one that reads that table and one that bills a fusion; and two for a device, one that profiles a step and one that does three kernels' work in one.

The reading. Ansel and others, "PyTorch Two", from two thousand and twenty-four: read the section on the compiler and the table of what each improvement is worth. Tillet, Kung and Cox, "Triton", from two thousand and nineteen: ten pages, and its fifth section is our fifth and seventh chapters handed to a compiler. Triton's own three tutorials, in order. NVIDIA's guide, on writing tile kernels. The CUTLASS documents on layouts. And PyTorch's recipe for its profiler, with a pencil.

And the question for next time. So far, every kernel has run on one device. Now a model is being trained on eight of them at once, a copy of the model on each, and each has computed gradients from its own share of the batch. Before any optimizer may take its step, every device must hold the same sum. What must travel, between whom, and how many times?

Mind where the bytes are, sir.

*-- End of Chapter Twelve.*
