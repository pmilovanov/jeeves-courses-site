# Chapter One -- Two Kinds of Machine

*Warp and Weft -- An Audio Course in GPU Programming*

## The First Parallel Thread Technology

Good day, sir.

There is a sentence in NVIDIA's programming guide that has no business being in a programming guide. It comes in the middle of a dry passage about how the processor groups its threads. The threads, the guide explains, are created, managed, scheduled and executed in groups of thirty-two, and a group is called a **warp**. And then, with no warning whatever, the engineers permit themselves one line of history. "The term warp originates from weaving, the first parallel thread technology."

It is quite true, sir, and it is the best joke in the manual. On a loom, the warp is the set of threads stretched lengthwise, side by side, held under tension. They do not move one at a time. The loom lifts a whole rank of them in a single motion, and across the opening so made the shuttle carries one more thread, the weft, from one side to the other. Many threads, one motion, and something passed across. The men who designed the processor looked at what they had built -- ranks of threads all obeying one instruction at the same moment -- and they recognised the loom. Their own name for the arrangement is single-instruction, multiple-thread. The line stood in the two papers of two thousand and eight in which they described the machine, and it stands in the guide to this day.

This course takes its name from that sentence, and its subject from the two halves of the image. The warp is the threads: how a graphics processor runs many thousands of them, and what it costs to make them march together. The weft is what passes between them and through them: the bytes. And I shall put the course's whole argument before you now, sir, in the plainest form I can, because everything after is evidence for it.

*On a graphics processor, the multiplication is the solved part. Performance is decided by where the bytes are when the arithmetic wants them, and by everything that is not multiplication.*

You know these machines by reputation as multipliers of matrices, and so they are. But the multiplying is the part that has been done for you, and done superbly. What makes one program ten times faster than another, on the same card, doing the same arithmetic, is almost never the arithmetic. It is the traffic.

To see why that should be, we must begin with the machine itself, and with the fact that there are two kinds.

## Part One -- A Machine for Latency, a Machine for Throughput

Consider first the processor you already know, sir: the central processing unit, the CPU. For this course I shall call it, with its memory, the **host**, and the graphics processing unit, the GPU, with its own separate memory, the **device**. Those are the field's words, and they will serve us throughout: the host is where your program lives, and the device is where it sends the heavy work.

The host's processor was built to answer one question well. Given one sequence of instructions, one thread, how soon can it be finished? That is a question about **latency**: the time from asking to answering, for one piece of work. And nearly everything expensive inside such a processor is there to shorten it.

Let me remind you what that machinery is, briefly, for you have met it. Memory is slow, far slower than arithmetic, so the processor keeps large caches, copies of recently used bytes close at hand, in the hope that the next byte wanted is already there. Branches are disruptive, so it guesses which way each will go, which is branch prediction, and runs ahead on the guess, which is speculative execution. Instructions arrive in one order but may be performed in another, whichever is ready first: that is out-of-order execution. All of this is elaborate, all of it costs transistors, and all of it serves one thread. NVIDIA's guide puts the design aim in a phrase: the central processor is built to run a thread "as fast as possible", and it can run "a few tens" of them at once.

Now the other bargain. Suppose you did not care how long any one thread took. Suppose you had not one piece of work but a million pieces, all alike, and cared only how many were finished each second. That is a question about **throughput**: work completed in a given time, never mind whose. And for throughput the elaborate machinery is a poor use of silicon. Better to spend the transistors on arithmetic itself, many plain arithmetic units side by side, and run thousands of threads across them. The guide again, on the graphics processor: it is designed for "thousands of them in parallel", accepting slower single threads to achieve greater throughput, and so "more transistors are devoted to data processing rather than data caching and flow control."

That sentence is the two machines in miniature, sir. One spends its transistors on caches and on control, so that a single thread need never wait. The other spends them on arithmetic, and lets threads wait.

And here is the subtle part. What does a throughput machine do about slow memory, having declined to build great caches? It does something a latency machine cannot afford. When one thread must wait for its bytes, the machine simply runs another thread, and then another, and comes back when the bytes have arrived. It hides the wait behind other work. That only succeeds if there is always other work, which is to say, if there are thousands of threads. A throughput machine with one thread to run is a slow machine, and nothing more.

So two consequences follow, and I should like you to keep both.

The first: for a small job, the host wins. Hand the device a few dozen numbers to add and it will lose to the host every time, because starting work on the device has a fixed cost, and any single thread on the device is slower than a thread on the host. A machine built for throughput is not a faster machine. It is a different one.

The second: for a large job the device wins, but only so long as the bytes can be brought to the arithmetic as fast as the arithmetic can consume them. All those arithmetic units are worth nothing while they wait. The device was designed on the assumption that the wait could be hidden, and when it cannot be hidden, the device idles. A latency machine waits on memory for nanoseconds and has caches to prevent it. A throughput machine that outruns its memory has nothing to fall back on.

That, sir, is the argument of the course again, now with its reason. The machine was built so that multiplication would be plentiful. It follows that multiplication is rarely what you run short of.

## Part Two -- Triangles, a Brook, and a Kernel

How does one program such a machine? For some years the honest answer was: by deceit.

The graphics processor was built to draw. When its drawing stages became programmable, a few stubborn people noticed that a machine able to run a small program on every pixel of an image was, if one squinted, a machine able to run a small program on every element of an array. So they dressed their arrays as images. A table of numbers went in disguised as a texture; a computation was disguised as the drawing of some geometry; the answer came out as a picture, to be read back as numbers. A paper from Stanford in two thousand and four describes the condition frankly: "the user is forced to express their algorithm in terms of graphics primitives, such as textures and triangles." General computing on these machines, it says, was limited to the most advanced graphics developers.

That paper proposed the remedy, and it was called Brook. Brook extended the C language with two ideas. A *stream* was a collection of records all needing the same treatment. And a function applied to every element of a stream was called -- the word was borrowed from the older literature on stream processors -- a kernel. The paper's definition is one line: "kernels are functions applied to each element of a stream." Underneath, a stream was still a texture on the graphics hardware. But the programmer no longer had to know it.

The first author of that paper, Ian Buck, is found four years later at NVIDIA, among the authors of the designers' own account of what came next. In November of two thousand and six NVIDIA brought out a graphics card, the GeForce eighty-eight hundred, whose architecture unified its formerly separate drawing stages into one array of general processors. In the same month it announced CUDA, a programming model which let that array be programmed in C with no disguise at all. A public beta followed in February of two thousand and seven, and version one in June. No textures, no triangles. Just threads.

CUDA kept Brook's word, and so we come to the term this course cannot do without.

A **kernel**, in this field, is a function written for one thread and executed by many. That is all, but turn it over, sir, for it is not how one ordinarily writes a program. You know two other kernels, and this is neither: not the kernel of an operating system, which governs a machine, and not the kernel of a convolution, which is a small table of weights. This kernel is a piece of code. The current guide says, with a shrug, that such a function is "for historical reasons, called a kernel"; the history, so far as I can trace it, runs through Brook.

Here is the change of mind it asks. On the host, to do something to every element of an array, you write a loop: for each element in turn, do this. On the device you do not write the loop. You write only its body, what is to be done for *one* element, and that body is the kernel. Then you **launch** the kernel -- that is the field's verb for starting it -- and in launching you say how many threads shall run it. Launch it with a million threads and the body runs a million times, at once, on the device. The designers put it as plainly as it can be put: a kernel is "simply C code for one thread".

One question remains, and it is the whole trick. If a million threads all run the same code, how does each know which element is its own? Each thread is told its number. When it wakes, a thread can ask where it stands among its fellows, and from that number it works out which element to attend to. Same code, different number, different work.

Let me walk one kernel for you, the first that anyone writes. Code is never read aloud in this course; you shall have the procedure, and the page has the code.

The cast first. There is the host, which starts things. There is the device. On the device, in its memory, lie two long arrays of numbers: call them the array X and the array Y, a million numbers each. And there is a single number, which I shall call A. The task: multiply every element of X by the number A, add the matching element of Y, and store the result back in Y. The trade calls this operation **saxpy**, an old name from the linear algebra libraries: single-precision A times X plus Y.

Now it moves. The host launches the kernel with a million threads, and returns to its own affairs. In truth it is a few more than a million, for threads are launched in equal blocks, and the last block may overhang the end of the array; so each thread, before anything else, checks that its number falls inside. The page has that detail. On the device, a thread wakes. It asks its number; say it is told seven hundred. It reads element seven hundred of X from the device's memory. It reads element seven hundred of Y. It multiplies the first by the number A, and adds the second. It writes the sum into element seven hundred of Y. It is finished, and it has spoken to no other thread.

Every other thread does the same with its own number, in no particular order, and when the last has finished the array is done.

Now count what one thread did, sir, because the counting is the course. Arithmetic: one multiplication and one addition. Two operations. Traffic: it fetched four bytes of X, fetched four bytes of Y, and wrote four bytes of Y. Twelve bytes moved through memory, for two operations performed.

Two operations for twelve bytes. On a machine with arithmetic to spare, which of those two do you suppose runs short?

## Part Three -- Where the Bytes Are

Two workloads stand level in this course, sir: the training of a model, and inference, which is the serving of one. I should like to show you the argument in each before we close.

Training first, and a famous instance. In two thousand and twelve Krizhevsky, Sutskever and Hinton, at Toronto, trained a convolutional network for the ImageNet contest on graphics cards. You know the result. What is worth reading is what the paper says constrained them. It was trained on two cards, of a model called the GTX five eighty, each with three gigabytes of memory, and it took between five and six days. And the authors state their limits in a sentence: the network's size, they write, "is limited mainly by the amount of memory available on current GPUs and by the amount of training time that we are willing to tolerate."

Memory is named first, sir, with time beside it. A single card, they say, had only three gigabytes, which limited the size of network that could be trained on it, and so they cut their network in two and spread it across two cards. A result you know well was shaped, in its very architecture, by where the bytes would fit.

Why does training hold so much? Because a training step runs forward and then backward, and the backward pass needs what the forward pass computed along the way. Those intermediate results must be kept somewhere until they are wanted. That is a debt I shall issue now and settle later in the course: we shall account, byte by byte, for what a training step holds.

Now inference. When a language model produces text it produces one token at a time, and for each token very nearly the whole of the model's weights must pass before the arithmetic once. Billions of bytes are read from memory to produce one small result. The arithmetic for a single token is modest; the reading is enormous. So the time a token takes is set very nearly by how fast the device can read its own memory, and hardly at all by how fast it can multiply. That is why, as the folklore has it, generation is bound by memory. Next time I shall turn that folklore into a bound you can compute on the back of an envelope.

Two workloads, two stories, one moral. In training, the first question was where the bytes could be kept. In inference, it is how fast they can be fetched. In neither did the answer begin with how fast the machine can multiply -- though in training, mark you, it does not end without it.

## The Bill

Let me present the account, sir, as I shall at the end of every chapter: what the chapter's mechanisms cost, in bytes moved and operations done.

There are two kinds of machine. The host's processor is built for latency: a few tens of threads, each as fast as possible, with its transistors spent on caches and on control so that no thread need wait. The device is built for throughput: thousands of threads, each individually slower, with its transistors spent on arithmetic, and with the wait for memory hidden behind other threads' work. Small jobs belong to the host. Large and uniform ones belong to the device, provided the bytes can keep pace.

The unit of work on the device is the kernel: a function written for one thread and executed by many, each thread told its own number, and from the number finding its own work. To start one is to launch it. The word came by way of Brook, at Stanford, in two thousand and four, which had it from the stream processors; the model that made it general is CUDA, announced with the GeForce eighty-eight hundred in November of two thousand and six.

The threads of a kernel do not run singly. They run in warps of thirty-two, a whole warp obeying one instruction at once, and the warp is named for the loom. How warps are formed, and what happens when the threads of one wish to do different things, is the business of the third chapter.

And the bill itself, for our one small kernel: two operations performed, twelve bytes moved. That ratio, operations to bytes, is the most useful single number one can know about a kernel, and it has a name, which you shall have next time.

So: on a graphics processor, the multiplication is the solved part. Performance is decided by where the bytes are when the arithmetic wants them, and by everything that is not multiplication.

The reading is short. NVIDIA's own programming guide, its opening pages, for the two machines in the maker's words. Nickolls, Buck, Garland and Skadron, "Scalable Parallel Programming with CUDA", from two thousand and eight: fourteen pages, and still the best short account of the model by the people who made it. Lindholm and his colleagues, of the same year, on the processor itself, where the remark about weaving sits beside a photograph of threads. Buck and his colleagues, "Brook for GPUs", from two thousand and four: the first four pages, for the state of things before. And Krizhevsky, Sutskever and Hinton, from two thousand and twelve, to be read this once not for the network but for the sentences about the cards.

At the desk you will find the kernel we walked, written out with the line that launches it, and at the bench a first launch of your own: the same kernel, on whatever card you have, against the host, at lengths from a handful of numbers to tens of millions. Somewhere between, the two machines change places.

Next time, the roof. Every machine has a limit set by its arithmetic and another set by its memory, and one small drawing shows which of the two a given kernel will strike. We shall draw it, and then we shall stand four pieces of work beneath it -- a matrix multiplication, a training step, and the two halves of serving a language model -- and see at a glance which of them are waiting for arithmetic, and which are waiting for bytes.

Mind where the bytes are, sir.

*-- End of Chapter One.*
