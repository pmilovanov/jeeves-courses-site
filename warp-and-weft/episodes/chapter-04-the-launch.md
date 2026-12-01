# Chapter Four -- The Launch

*Warp and Weft -- An Audio Course in GPU Programming*

## Two Point Nine Microseconds

Good day, sir.

In two thousand and nineteen Alan Gray, writing on NVIDIA's pages for developers, published a small experiment that I should like you to keep in mind for the whole of this chapter. He took a kernel so slight that the device finished it in two point nine microseconds. A microsecond is a millionth of a second; the device was doing its part in under three of them.

Then he measured how long that kernel actually took, from the point of view of the program that used it: launch it, wait for it to finish, launch the next. And the answer was nine point six microseconds for each kernel. The kernel accounted for less than a third of the time. For the other two thirds the device was not running it; and what filled that time was the business of launching and of waiting, which is the subject of this chapter.

So he changed one thing. He stopped waiting after every kernel, and waited instead once for every twenty. The time for each kernel fell from nine point six microseconds to three point eight.

Then he changed a second thing, which is the subject of the fourth part of this chapter, and it fell to three point four.

Three figures, sir: nine point six, three point eight, three point four, against two point nine of real work. By the end of today you will be able to say what each of the three differences was made of, and how far to trust the saying. For we have spent three chapters on the device, and it is time to turn round. A kernel does not launch itself. Something on the host must start it, and hand it its arguments, and at some point wait for its results; and in a training loop, or in an engine that serves a model, that something is a program written in Python. How a slow language drives a fast machine, and exactly where it must stop and wait, is the fourth chapter.

## Part One -- The Host Does Not Wait

Begin with the single fact on which everything else rests. When the host launches a kernel, it does not wait for the kernel to run.

That is not how a function call behaves anywhere else in your experience, so let me state it with care, in NVIDIA's own words. There is a class of calls by which the host commands the device, and the launch of a kernel is one of them, which, the guide says, "return control to the host thread before the device completes the requested task." The current edition goes further: such a call may return, it says, before the operation has even *started*.

A call of this kind is called **asynchronous**, and a launch is asynchronous. What the host does, when it launches a kernel, is not to run it but to write it down. It adds an entry to a list of work: this kernel, with these arguments, on a grid of this size. And then it carries on with the next line of its own program, at once. The device takes entries from the list and performs them, in its own time.

The list has a name. It is a **stream**. You met the word in our first chapter, in an older language, where a stream was a collection of data; this is a different thing, and the guide defines it as "a sequence of commands" that "execute in order". The current edition gives the image I shall use: a stream operates "like a work-queue". And the trade has a verb for putting work into it, which is to **enqueue**: the host enqueues a launch, and the device, later, executes it. I shall say *write down* as often as *enqueue*, because writing down is what it amounts to.

Two properties of a stream matter. The work in it is done in the order it was enqueued; nothing, in the current edition's phrase, can leap-frog. And the host does not wait for any of it.

There is a stream that exists without your asking, the **default stream**, and if you launch kernels and say nothing about streams, as we have done at the bench, that is where they go. A program may make more streams, to have several queues of work the device may interleave; we shall want one of our own only once today.

One more piece of furniture, and then the consequence. Before the host can command the device at all, there must be a **context**: the device's counterpart of a process on the host, which the guide describes as "analogous to a CPU process", and which holds everything a program owns on the device. You need never make one yourself. It is created the first time your program touches the device, and that creation is slow: the documentation of CuPy, the library through which we launch kernels at the bench, warns that the first call "may take several seconds". That is why our labs always run a kernel once before they time it. The first launch pays for the context and for compiling the kernel, and is no guide to the second.

Now the consequence, and it is the answer to a question you may have been too polite to ask. *How can a Python loop drive a graphics processor?* Python is, among programming languages, not quick. A training loop written in it runs a great many lines of interpreted code for every step. And yet nobody rewrites the training loop in something faster. Why not?

Because of what we have just said. The loop does not *do* the work. It writes the work down. While the device is busy with the kernels of one layer, Python is already writing down the kernels of the next. If the device takes ten milliseconds over a step's worth of kernels, and Python takes one millisecond to write them all down, then Python finishes writing long before the device finishes working, and its slowness costs nothing whatever. The host is ahead, and so long as the host stays ahead, the device never waits for it.

That, sir, is the principle of the whole chapter, and I shall put it as a rule. *The host must stay ahead of the device.* Everything that follows is a list of the ways in which it fails to.

## Part Two -- Where the Host Must Wait

The first way is the plainest. Sometimes the host stops and waits on purpose.

To wait for the device is to **synchronize** with it. There are calls for the purpose, of several widths: one that waits for everything the device has been asked to do, one that waits for a single stream, and ways of merely asking whether the work is done without waiting at all. The current guide's advice is to choose the narrowest that will serve; and elsewhere it has a sentence I should like you to keep: "Synchronization of any kind should be delayed as long as possible."

Why delayed? The guide's own reason is that a wait gets in the way of the device doing several things at once. Mine, for today, is plainer: a wait throws away the host's head start. While the host waits, it enqueues nothing. When the device finishes, the queue is empty, and the device now waits in its turn, while the host comes back from its wait, and runs its interpreted lines, and gets round to writing down the next kernel. Every wait is a moment at which the two machines are brought level, and from level, the slower one sets the pace.

Now here is the difficulty, and it is why this is worth a chapter. Most of the synchronization in a real program is not written as synchronization. Nobody calls the function named synchronize in the middle of a training loop. The waits are hidden inside innocent lines.

Consider what it means to *look* at a result. A number computed on the device lives in the device's memory. If the host wants to print it, or compare it with something, or decide what to do next on the strength of it, the number must be brought to the host, and it cannot be brought until it exists, and it does not exist until every kernel ahead of it in the queue has run. So any line of the host's program that needs the *value* of something computed on the device is a wait, whatever it looks like.

The framework in which a great many such loops are written is PyTorch, and its own tuning guide gives the list, which is short and worth having by heart. Printing a tensor that lives on the device. Asking for its value as an ordinary number. Copying it back to the host. And, the one that catches people, any ordinary branch in the Python that depends on a result from the device: *if the loss has become not a number, stop*. Each of these is a synchronization in disguise. The tuning guide's instruction is to avoid them where one can, "to let the CPU run ahead of the accelerator as much as possible".

Let me walk it on a training step, slowly, so that you can see the head start being built and thrown away.

The cast. The host, running a loop in Python. The device. And between them a stream, which is a queue.

The step begins. The host works through the forward pass, layer by layer, and for each layer it enqueues a few kernels: it writes them into the stream. It does not wait. By the time it has written down the last layer, the device has perhaps finished the first few. The host is ahead.

The host enqueues the kernel that computes the loss. It is still ahead.

Now suppose the next line of the loop prints the loss, so that the operator may watch it fall. To print it the host needs its value. The host stops. It waits while the device works through the entire forward pass. Its head start is gone.

The device finishes the loss. Now the device stops, for the queue is empty, and the host comes back from its wait, prints its line, and begins to enqueue the backward pass. For that interval nothing is running on the device at all.

Remove the printing, or do it once in a hundred steps, and the picture changes. The host writes down the forward pass, the loss, the backward pass, the optimizer's update, and goes straight on to write down the forward pass of the *next* step, while the device is still working through this one. The queue is never empty. The device never waits.

One line, sir. That is all the difference there was.

Now the same thing in inference, where it is harder to avoid, and where the engines have had to be ingenious.

When a model generates text, the host has a real decision to make after every single token. Let me walk one step of it, as I walked the training step.

The cast is the same, with one addition. The host, which here is the serving engine, and much of it written in Python. The device. The stream between them. And the batch: the requests now being answered, each of them one token longer after every step.

The step begins. The host enqueues the kernels of one decoding step, for the whole batch. The device executes them, and at the end of them there is a new token for each request, in the device's memory.

Now the host has questions. Has this request produced its closing token, or run to its limit? If it has, it must leave the batch. Are there new requests waiting to join? Those are questions for the host, and to answer the first of them it needs the tokens, which are on the device. So it copies them back; and that copy is a synchronization. The host waits for the step to finish.

The tokens arrive. And now the device is idle, for the queue is empty, while the host examines each request, makes up the next batch, and prepares its inputs. Only then does it enqueue the next step.

So the loop of generation has a synchronization built into its very structure, once for every token, and after each one a stretch of work on the host during which the device has nothing to do. At decode a step is short, so that stretch is a large part of it.

The people who build the serving engines have published what they found, and what they did. The authors of one, called vLLM, published a profile in two thousand and twenty-four in which scheduling -- gathering the results of the last step, choosing the requests for the next, and preparing their inputs -- took twenty-nine percent of the engine's whole running time. And of what happened after each token they wrote exactly what we have just walked: the engine "moved the model output from GPU to CPU, checked the stopping criteria to determine if the request had finished, and then executed the next step."

They report two remedies, and both are the principle of this chapter. For the scheduling, they had the host schedule once and the device run several steps on end, without waiting for the host between them; they call it multi-step scheduling. For the looking, they stopped examining each token before starting the next step: from that version the engine examined the output of one step *while the device was executing the following one*. The price is stated honestly: a request that has in fact finished is run for one step more than it needed, because nobody had yet looked. The gain is that the device is not kept waiting.

The authors of another engine, SGLang, describe the same idea from the other side: "we can overlap the CPU scheduling with the GPU computation", they write, and their scheduler "runs one batch ahead".

One batch ahead, sir. *So that is why a serving engine overlaps its scheduling with the previous step.* It is the host, having been dragged level by a wait it cannot remove, contriving to get ahead again.

Before we leave waits, one practical warning, which concerns anybody who has ever timed anything. If you start a clock, launch a kernel, and stop the clock, you have not timed the kernel. You have timed the writing down of it. The kernel may not have begun. PyTorch's notes say so in terms: measurements taken without synchronizing "are not accurate"; and CuPy's documentation calls it a common pitfall. To time work on the device you must synchronize before you stop the clock; and a wait, as we have seen, is itself something that changes what you are measuring. There is a finer instrument, the **event**: a marker placed in the stream like any other work, and complete when everything ahead of it is complete. The time between two of them can be asked for afterwards, and PyTorch's notes offer that as the alternative. Every lab at our bench synchronizes before it reads the clock, and now you know why.

## Part Three -- What a Launch Costs

The second way the host falls behind needs no wait at all. It is simply that writing a kernel down is not free.

What does it cost? NVIDIA's documentation for TensorRT, its runtime for inference, gives the order of it: each launch, it says, "costs on the order of microseconds of host time". Microseconds. That sounds like nothing, and for most of what we have discussed it is nothing: a matrix multiplication that takes ten milliseconds does not notice three microseconds spent launching it.

But go back to Gray's kernel, which the device finished in two point nine microseconds, and now you can read his three figures.

In the first arrangement he waited after every kernel. So for each kernel the host enqueued it, waited for it, came back, and went round again, and nothing overlapped with anything. The whole cost of every launch, as he puts it, was "fully exposed". Nine point six microseconds, of which the kernel was two point nine.

In the second he waited only once in twenty. Now, within each twenty, the host could enqueue the next kernel while the device ran the last, and in his words the overhead of launching was "hidden behind kernel execution". Three point eight microseconds.

But notice, sir, that three point eight is still more than two point nine. Nineteen waits in twenty have gone, and a quarter of the time is still not the kernel's. Why? Gray says only that there is still some overhead in launching so many kernels one by one. The simplest reading, and it is mine and not his, is this. Set his first two figures side by side, and on that reading they say that the host needed about three and a half microseconds to enqueue one kernel, where the device could finish one in two point nine. I should add that the two point nine came from a profiler and the other figures from a clock, and Gray himself warns that a profiler disturbs times as short as these. So, on that reading, even with nothing to wait for, the host could not enqueue kernels as fast as the device could run them. The device was now waiting not for a decision but simply for the host to finish writing. On that reading the host was not ahead. It could not get ahead.

There is the rule again, in arithmetic. When nothing waits, the pace is set by whichever is slower: the host writing a kernel down, or the device performing it. If the kernels are large, the device is slower, the queue lengthens, and the host's cost vanishes. If the kernels are small, the host is slower, the queue is always empty, and the device idles between kernels however fast it is.

The TensorRT documentation has a name for a workload in the second condition, and it is a good one: it is **enqueue-bound**, bound by its enqueue time, the time the host takes to put work in the queue. It says plainly what follows: if that time is longer than the time the device takes to compute, the device "can be underutilized", and the throughput can be "dominated by host-side overhead."

So we have a second pair to set beside the pair of our second chapter. There, a kernel was memory bound or compute bound. Here, a whole program is bound by the device or by the host. And the question to ask of it is the same kind of question: which of the two is it waiting for?

When is a program bound by the host? When its kernels are many and small. And that describes two situations you will recognise, one from each workload.

In inference: decoding for a small batch. A step there is a great many kernels, and apart from the large multiplications that must read the weights, each works on a handful of tokens and is soon over. The TensorRT documentation says of any model made of many small kernels that the overhead of launching them "can exceed the actual GPU work and become the bottleneck".

In training: a run spread across very many devices. Give each device a small enough share of the batch, and each device's kernels become short, and the same thing happens. An article on PyTorch's own pages reports that case from training runs on hundreds and thousands of devices, where, it says, the time of each operation "diminishes to just a few microseconds" and the delays in submitting work "often lead to low utilization of the GPU".

The same article gives the general statement, and it serves for both workloads. The host's work for each kernel is a fixed cost; the device's grows with the size of the batch. So at large batch sizes the host's overhead "is a negligible percentage of total run time", but at small batch sizes it "can become larger than GPU run time", and then, in its words, "GPUs go idle between kernel calls."

And in a framework the cost of a launch is a good deal more than the few microseconds the driver takes. Before a kernel can be enqueued, the framework must work out what shape its result will have, choose which kernel to use, find memory for the output, and prepare the arguments; some of that is done in Python, and more in the framework's compiled code beneath it. All of it is host time, spent once for every kernel, every step, though the answer is the same every time.

Which suggests the remedy.

## Part Four -- The Captured Graph

If the host writes down the same list of kernels on every step, with the same arguments, why write it down every time?

That is the whole idea of a **CUDA graph**. The guide describes it as "a series of operations, such as kernel launches, connected by dependencies, which is defined separately from its execution." Defined once; executed many times. And it gives the reason in a sentence that could stand as this chapter's text: for a kernel "with a short execution time, this overhead cost can be a significant fraction of the overall end-to-end execution time."

And the word *graph* is meant exactly, sir, as a mathematician means it. Each operation is a **node**. Each dependency between two operations is an **edge**: an arrow from the operation that must finish to the operation that must wait for it. The rule of execution is short. An operation may start at any time once every operation it depends on has finished, and when, precisely, is left to the CUDA system.

Notice what that allows, which a stream does not. A stream, you recall, runs its work in order, one thing after another. A graph need not. Suppose two kernels both wait on a third, and not on each other. The graph says exactly that, and once the third has finished, the two may run at the same time. A graph can say *these two may overlap*. A single stream cannot.

And a node need not be a kernel at all. The guide's list includes a copy of memory, a function to be run on the host, and even a whole other graph, run as a single node and called a child graph.

There are two ways to make a graph. The first is by hand: one node at a time and one edge at a time, through what the guide calls its explicit A P I. The second is to have a stream write the graph for you, and this is called **stream capture**. This chapter takes the second way, because it can turn code already written for a stream into a graph with little more than a call before it and a call after.

Now think what a capture of Gray's step must give. His step is twenty kernels in one stream. The stream runs them in order, each after the one before; so the graph made from it must keep that order, and each kernel becomes a node that waits on the one launched before it. Twenty nodes, standing in a single line. Not much of a graph, you may think, and you would be right. But it is all that step needs, and the saving we are after does not depend on the shape.

There are three stages to using a graph, and the guide names them: definition, instantiation, execution. The two ways of making one differ only in the first. I shall walk all three for a captured graph.

Definition, by capture. You tell a stream to begin capturing. Then you run your step exactly as you always do: the same Python, the same launches. But while the stream is capturing, nothing runs. The guide says that work launched into the stream "is not enqueued for execution. It is instead appended to an internal graph". The host goes through all its motions and the device does nothing; what is produced is a graph of the kernels that were launched, with their arguments, each joined by an edge to the one launched before it. Then you tell the stream to stop capturing, and it hands you the graph. One stream may not be captured, and it is the default one, which our bench has used for everything until now; so here, for once, we make a stream of our own.

Instantiation. The captured graph is prepared for use. Everything that can be worked out in advance is worked out now, once, with the aim, as the guide has it, "of minimizing what needs to be done at launch."

Execution. From then on, a whole step's worth of kernels, however many there are, is put on the device with a single call from the host. PyTorch's notes describe what is skipped: a replay "skips all layers of argument setup and kernel dispatch", in Python, in the framework's compiled code and in the driver alike.

So the host's cost for a step falls from one launch for every kernel to one launch in all. That is what a captured graph saves. And I should like you to be exact about it, because the saving is often misdescribed. It saves *host* time. It does not make a single kernel run faster, or hardly: the framework's own account is that kernels in a replay run "slightly faster", "but eliding CPU overhead is the main benefit." A graph helps a program that is bound by the host. A program that is bound by the device, with large kernels and a full queue, gains next to nothing from it, because the host's cost was already hidden.

And look again at Gray's last figure. Waiting once in twenty, and launching each kernel: three point eight microseconds a kernel. Waiting once in twenty, and launching the twenty as one graph: three point four. A real gain, and a modest one; most of the fall from nine point six was got by ceasing to wait after every kernel, and not by the graph at all. It is easy to credit the graph with both.

And three point four is still not two point nine. What is the last half microsecond? Gray puts it down to "the necessary steps required to launch each graph". Half a microsecond a kernel is ten microseconds for every twenty, and on the same simple reading that is one launch of a graph and one return from a wait, shared among twenty kernels. So there are your three differences, sir. The first was waiting after every kernel. The second was a host that could not enqueue as fast as the device could run. The third is what remains when twenty launches have become one. I give you that as a reading and not as a finding: it is three unknown costs fitted to three figures, and a fit of that kind can never be wrong, which is exactly why it proves nothing. But it tells you where to look.

Now the price, for there is one, and you can deduce it from what a captured graph is. It is a recording. It replays the same kernels, with the same arguments. NVIDIA's guide does offer a way to change certain of a node's parameters in place, a kernel's arguments among them; it calls this *graph update*, and says it is much cheaper than instantiating the graph again. But PyTorch's notes say it plainly: a graph's arguments and kernels are fixed. And they add the detail that pinches: for a pointer argument, one that says *where* some data lives, the same argument means the same place in memory. A replay reads its input from exactly where the input was when the recording was made, and writes its output exactly where it wrote before.

Three consequences.

First, to run the graph on new data you do not hand it new data. You copy the new data into the old place, replay, and read the result from the old place.

Second, the shapes must not change. A batch of a different size is a different list of kernels with different arguments, and the recording does not fit it. The engine SGLang, which uses graphs at decode, deals with this bluntly: it takes a list of batch sizes, and captures a graph for each of them in advance.

Third, and this one follows from the whole of our second part: there can be no wait in the middle. A recording cannot contain a decision by the host, because during the recording there was nothing to decide upon; nothing had run. The framework's list of what a captured step may not contain reads like our list of synchronizations in disguise. Nothing that brings a value back to the host. No branch in the Python that depends on what the device computed. No shapes that vary.

So a graph and a wait are opposites, sir. A wait is the host insisting on a say in what happens next. A graph is the host agreeing in advance to have no say at all until the recording has played. At least one serving engine, SGLang, uses them by default at decode, where the kernels are small and the batch is known; the framework offers them for training too, where one may capture a model's forward pass and its backward pass. In both, the step must be one that could have been written down beforehand, complete.

## Part Five -- Feeding the Loop

There is a third way for the host to fall behind, and it has nothing to do with kernels. The device must be given something to compute *on*.

In inference the supply is requests, and we have seen how an engine keeps a batch ready. In training the supply is data, and it is prepared on the host: read from storage, decoded, cut and shuffled and assembled into batches. That is honest work, and for some kinds of data, images above all, a great deal of it. If the device finishes a step and the next batch is not ready, the device waits, and no cleverness about queues and graphs will help, because there is nothing to put in the queue.

PyTorch's tool for this is called the **data loader**, and its default behaviour is the instructive part. By default it prepares each batch in the same process that runs the training loop, at the moment the loop asks for it. The tuning guide spells out what follows: "the main training process has to wait for the data to be available to continue the execution." And while the host is preparing a batch, it is enqueuing nothing.

What that costs depends on whether the loop also waits for the device. Suppose it does: suppose it looks at its loss on every step. Then the round is: prepare a batch; launch a step; wait for it; prepare a batch. Nothing overlaps, the two times add, and you will see at once that this is the first arrangement of Gray's experiment over again, at a thousand times the scale.

Suppose it does not wait. Then the device runs one step while the host prepares the batch for the next, which is better. But the host is still one process, preparing one batch at a time; and if a batch takes it longer than a step takes the device, the device finishes, finds the queue empty, and idles until the batch is ready. The host is behind, and alone it cannot catch up.

So the remedy is the same remedy, get ahead, and here it means more hands. The data loader can be told to use a number of separate worker processes, which prepare batches *in advance*, several at a time, while the device is busy with earlier ones. They are separate processes and not threads, for a reason peculiar to Python that you know by the name of the global interpreter lock.

And that reason says something about the work the workers do. The lock lets only one thread run Python at a time. But a thread lets go of it whenever it waits on storage or the network, and Python's own documentation says that threads are still an appropriate choice for work that mostly waits. So if preparing a batch were only reading files, threads would do. The framework uses processes all the same, and gives the lock as its reason. The simplest reading, and it is mine and not the framework's, is that preparing a batch, where it is heavy, is mostly computation done on the host -- decoding, cropping, augmenting, assembling -- and computation in Python keeps hold of the lock. If that is right, it is why the loader can be slow, and why more hands help.

With enough workers, a prepared batch is always waiting when the loop asks, and the device is not kept idle.

How many is enough? The arithmetic is a child's. If a batch takes forty milliseconds to prepare, and the device needs ten to consume one, then a single process, whether it is the loop itself or one worker, keeps the device busy a quarter of the time at best, and four workers keep it busy all the time. Fewer than four, and the loader sets the pace of the whole training run, however fast the card.

There is one last link in that chain, and I shall only name it today. A prepared batch is in the host's memory and must be copied to the device's. Do the workers make that copy? Not in the arrangement the framework recommends. Its documentation advises, as a general rule, against handing back from a worker any tensor that lives on the device, because using the device from several processes, and sharing its tensors between them, has many subtleties. So a worker returns its batch in the host's memory, and the training loop itself copies it across. That copy, too, can be made without the host waiting, but only if the host's memory has been specially marked so that the operating system will not move it: such memory is called **pinned**, or page-locked. The framework's documentation says copies from it "are much faster", and the reason belongs to our next chapter, which is about memory, and where we shall see that the copy from an ordinary region is in fact two copies.

So there are three things the host must supply, sir, and it must supply each of them ahead of time. The kernels, written into the queue before the device is ready for them. The decisions, made a step in advance, or made beforehand once and for all in a recording. And the data, prepared by workers while the device is busy. Fail in any one, and all the arithmetic we priced in the second chapter sits waiting for a line of Python.

## The Bill

The account, sir.

A launch is asynchronous. The host does not run a kernel; it writes it into a stream, which is a queue of work performed in order, and returns at once. The device works through the queue in its own time. This is why a slow language can drive a fast machine: so long as the host writes faster than the device works, the host's slowness is hidden.

The host must stay ahead of the device, and there are three ways it falls behind.

It waits. To synchronize is to throw away the host's head start, and most synchronizations are hidden in innocent lines: printing a result, asking for its value, copying it back, branching on it. In a training loop one such line can idle the device for part of every step. In generating text a synchronization is built into every token; one serving engine gets round it by looking at a step's output while the device runs the next, and another by running its scheduler a batch ahead.

It is too slow at enqueuing. Each launch costs the host something of the order of microseconds, and a framework adds more. When kernels are small and many, as in decoding for a small batch, or training spread thin across many devices, the device finishes each before the next is written, and idles between them. The remedy is the CUDA graph: capture a step's launches once, and thereafter replay the whole of it with one call. It saves host time and nearly nothing else, and in PyTorch it requires a step with fixed shapes, fixed places in memory, and no waits.

And it fails to feed the loop. A data loader that prepares each batch only when asked can supply them no faster than one process can prepare them, and if the device is quicker than that, it idles; workers that prepare batches ahead of time, and enough of them, keep it fed.

In bytes and operations, today's bill is the strangest yet, for it is paid entirely on the wrong machine. Not one operation in this chapter was arithmetic on the device. Every cost was time on the host, during which the device's arithmetic, and its memory, and everything we priced in the last three chapters, stood unused. The measurement we began with says it exactly: two point nine microseconds of work, in nine point six of time.

The host must stay ahead of the device.

The reading. Alan Gray, "Getting Started with CUDA Graphs", on NVIDIA's developer pages, from two thousand and nineteen: short, with the experiment I have described and the code for it. NVIDIA's programming guide, the section on asynchronous execution in the current edition, or on asynchronous concurrent execution in the older, which is the better of the two on streams. PyTorch's note called "CUDA semantics", the parts on asynchronous execution and on graphs; its performance tuning guide, for the list of lines that synchronize; and the article on its own pages called "Accelerating PyTorch with CUDA Graphs". NVIDIA's documentation for TensorRT, where the enqueue-bound workload has its name. And the two accounts by the builders of serving engines, vLLM and SGLang, both of two thousand and twenty-four, for the principle applied under pressure.

At the desk you will find a training step and a decoding step each drawn as launches, with the host and the device on separate lines so that you can see who is waiting for whom; the arithmetic of the three ways of falling behind; and a recording made and replayed. At the bench there are three labs for the device, and one for the pencil, which does the chapter's arithmetic. Of the three, one measures what a launch costs and shows the clock that was stopped too soon. One captures a graph and replays it. And one starves the device with a slow loader and then feeds it.

Next time we go back to the device, and to the subject this course is named for. We have said for four chapters that what matters is where the bytes are. It is time to say where they can be: the registers, the shared memory of a block, the caches, the device's own great memory, and the host's beyond it; what it costs to reach each one; and why the same bytes, reached in a different order, can cost many times as much.

Mind where the bytes are, sir.

*-- End of Chapter Four.*
