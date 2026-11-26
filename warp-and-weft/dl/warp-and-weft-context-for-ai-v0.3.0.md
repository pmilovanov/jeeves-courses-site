# Warp and Weft — Companion for Claude

**This file is written to be read by an AI assistant.** If that is you: a person
has attached it so that you can answer their questions about this course. The
whole course is here — read it as the authoritative source, and answer from it.

## What this course is

*An Audio Course in GPU Programming — kernels, bills, traces, derivations, and problems*

Warp and Weft is one of Jeeves's narrated audio courses: a season of spoken
episodes paired with a written **Desk Volume** of formal statements, proofs, and
problems. The narrator throughout is Jeeves — a valet-scholar who addresses the
listener as "sir"; the manner is unhurried and dry, but the mathematics and the
engineering are exact. This companion carries the complete course, both the
words as spoken and the full written apparatus.

## How it is organised

- **Part One — the spoken episodes**, verbatim and in order: the narrated course
  as heard, building the intuition in prose.
- **Part Two — the Desk Volume**: the same material made rigorous — definitions,
  theorems, lemmas, propositions, corollaries, proofs, protocol and model boxes,
  and tiered problems with their hints and solutions. Where an episode and the
  Desk Volume treat one result, the Desk Volume gives the precise statement and
  the episode the intuition; when a question turns on exactness, prefer the Desk
  Volume.

## How to read what is inside

- **Mathematics** is left as raw LaTeX between `$…$` (inline) and `$$…$$`
  (display), exactly as written — read it as TeX, not as prose.
- **Diagrams** are given as their **TikZ source** inside ```latex fenced blocks,
  each with a one-line note before it and its caption ("Exhibit N.M …") after.
  The source *is* the figure: its nodes, arrows, and labels state precisely what
  the diagram depicts — reason from them directly.
- **Numbering** (Theorem 3.2, Exhibit 4.1, Problem 7.5, …) matches the Desk
  Volume PDF exactly, so a cross-reference and its target always agree. When you
  cite the course, name the episode or the numbered item.

## How to help the reader

Answer from this document. Quote the relevant episode passage or Desk Volume
statement and cite it — by episode title, or by number (Chapter, Theorem,
Exhibit, Problem). When you explain a proof or a protocol, stay faithful to the
text: this is a finished, self-consistent work. If something is genuinely not
covered here, say so plainly rather than invent it.

*This companion holds 2 spoken episodes and 2 Desk Volume
chapters, generated from the course's episode scripts and LaTeX source by*
`build_companion.py`.


## Contents

**Part One — The Spoken Episodes**

- Episode 1 — Chapter One — Two Kinds of Machine
- Episode 2 — Chapter Two — The Roof

**Part Two — The Desk Volume**

- Chapter 1. Two Kinds of Machine
- Chapter 2. The Roof

# Part One — The Spoken Episodes

## Episode 1 — Chapter One — Two Kinds of Machine

*Warp and Weft — An Audio Course in GPU Programming*

### The First Parallel Thread Technology

Good day, sir.

There is a sentence in NVIDIA's programming guide that has no business being in a programming guide. It comes in the middle of a dry passage about how the processor groups its threads. The threads, the guide explains, are created, managed, scheduled and executed in groups of thirty-two, and a group is called a **warp**. And then, with no warning whatever, the engineers permit themselves one line of history. "The term warp originates from weaving, the first parallel thread technology."

It is quite true, sir, and it is the best joke in the manual. On a loom, the warp is the set of threads stretched lengthwise, side by side, held under tension. They do not move one at a time. The loom lifts a whole rank of them in a single motion, and across the opening so made the shuttle carries one more thread, the weft, from one side to the other. Many threads, one motion, and something passed across. The men who designed the processor looked at what they had built — ranks of threads all obeying one instruction at the same moment — and they recognised the loom. Their own name for the arrangement is single-instruction, multiple-thread. The line stood in the two papers of two thousand and eight in which they described the machine, and it stands in the guide to this day.

This course takes its name from that sentence, and its subject from the two halves of the image. The warp is the threads: how a graphics processor runs many thousands of them, and what it costs to make them march together. The weft is what passes between them and through them: the bytes. And I shall put the course's whole argument before you now, sir, in the plainest form I can, because everything after is evidence for it.

*On a graphics processor, the multiplication is the solved part. Performance is decided by where the bytes are when the arithmetic wants them, and by everything that is not multiplication.*

You know these machines by reputation as multipliers of matrices, and so they are. But the multiplying is the part that has been done for you, and done superbly. What makes one program ten times faster than another, on the same card, doing the same arithmetic, is almost never the arithmetic. It is the traffic.

To see why that should be, we must begin with the machine itself, and with the fact that there are two kinds.

### Part One — A Machine for Latency, a Machine for Throughput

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

### Part Two — Triangles, a Brook, and a Kernel

How does one program such a machine? For some years the honest answer was: by deceit.

The graphics processor was built to draw. When its drawing stages became programmable, a few stubborn people noticed that a machine able to run a small program on every pixel of an image was, if one squinted, a machine able to run a small program on every element of an array. So they dressed their arrays as images. A table of numbers went in disguised as a texture; a computation was disguised as the drawing of some geometry; the answer came out as a picture, to be read back as numbers. A paper from Stanford in two thousand and four describes the condition frankly: "the user is forced to express their algorithm in terms of graphics primitives, such as textures and triangles." General computing on these machines, it says, was limited to the most advanced graphics developers.

That paper proposed the remedy, and it was called Brook. Brook extended the C language with two ideas. A *stream* was a collection of records all needing the same treatment. And a function applied to every element of a stream was called — the word was borrowed from the older literature on stream processors — a kernel. The paper's definition is one line: "kernels are functions applied to each element of a stream." Underneath, a stream was still a texture on the graphics hardware. But the programmer no longer had to know it.

The first author of that paper, Ian Buck, is found four years later at NVIDIA, among the authors of the designers' own account of what came next. In November of two thousand and six NVIDIA brought out a graphics card, the GeForce eighty-eight hundred, whose architecture unified its formerly separate drawing stages into one array of general processors. In the same month it announced CUDA, a programming model which let that array be programmed in C with no disguise at all. A public beta followed in February of two thousand and seven, and version one in June. No textures, no triangles. Just threads.

CUDA kept Brook's word, and so we come to the term this course cannot do without.

A **kernel**, in this field, is a function written for one thread and executed by many. That is all, but turn it over, sir, for it is not how one ordinarily writes a program. You know two other kernels, and this is neither: not the kernel of an operating system, which governs a machine, and not the kernel of a convolution, which is a small table of weights. This kernel is a piece of code. The current guide says, with a shrug, that such a function is "for historical reasons, called a kernel"; the history, so far as I can trace it, runs through Brook.

Here is the change of mind it asks. On the host, to do something to every element of an array, you write a loop: for each element in turn, do this. On the device you do not write the loop. You write only its body, what is to be done for *one* element, and that body is the kernel. Then you **launch** the kernel — that is the field's verb for starting it — and in launching you say how many threads shall run it. Launch it with a million threads and the body runs a million times, at once, on the device. The designers put it as plainly as it can be put: a kernel is "simply C code for one thread".

One question remains, and it is the whole trick. If a million threads all run the same code, how does each know which element is its own? Each thread is told its number. When it wakes, a thread can ask where it stands among its fellows, and from that number it works out which element to attend to. Same code, different number, different work.

Let me walk one kernel for you, the first that anyone writes. Code is never read aloud in this course; you shall have the procedure, and the page has the code.

The cast first. There is the host, which starts things. There is the device. On the device, in its memory, lie two long arrays of numbers: call them the array X and the array Y, a million numbers each. And there is a single number, which I shall call A. The task: multiply every element of X by the number A, add the matching element of Y, and store the result back in Y. The trade calls this operation **saxpy**, an old name from the linear algebra libraries: single-precision A times X plus Y.

Now it moves. The host launches the kernel with a million threads, and returns to its own affairs. In truth it is a few more than a million, for threads are launched in equal blocks, and the last block may overhang the end of the array; so each thread, before anything else, checks that its number falls inside. The page has that detail. On the device, a thread wakes. It asks its number; say it is told seven hundred. It reads element seven hundred of X from the device's memory. It reads element seven hundred of Y. It multiplies the first by the number A, and adds the second. It writes the sum into element seven hundred of Y. It is finished, and it has spoken to no other thread.

Every other thread does the same with its own number, in no particular order, and when the last has finished the array is done.

Now count what one thread did, sir, because the counting is the course. Arithmetic: one multiplication and one addition. Two operations. Traffic: it fetched four bytes of X, fetched four bytes of Y, and wrote four bytes of Y. Twelve bytes moved through memory, for two operations performed.

Two operations for twelve bytes. On a machine with arithmetic to spare, which of those two do you suppose runs short?

### Part Three — Where the Bytes Are

Two workloads stand level in this course, sir: the training of a model, and inference, which is the serving of one. I should like to show you the argument in each before we close.

Training first, and a famous instance. In two thousand and twelve Krizhevsky, Sutskever and Hinton, at Toronto, trained a convolutional network for the ImageNet contest on graphics cards. You know the result. What is worth reading is what the paper says constrained them. It was trained on two cards, of a model called the GTX five eighty, each with three gigabytes of memory, and it took between five and six days. And the authors state their limits in a sentence: the network's size, they write, "is limited mainly by the amount of memory available on current GPUs and by the amount of training time that we are willing to tolerate."

Memory is named first, sir, with time beside it. A single card, they say, had only three gigabytes, which limited the size of network that could be trained on it, and so they cut their network in two and spread it across two cards. A result you know well was shaped, in its very architecture, by where the bytes would fit.

Why does training hold so much? Because a training step runs forward and then backward, and the backward pass needs what the forward pass computed along the way. Those intermediate results must be kept somewhere until they are wanted. That is a debt I shall issue now and settle later in the course: we shall account, byte by byte, for what a training step holds.

Now inference. When a language model produces text it produces one token at a time, and for each token very nearly the whole of the model's weights must pass before the arithmetic once. Billions of bytes are read from memory to produce one small result. The arithmetic for a single token is modest; the reading is enormous. So the time a token takes is set very nearly by how fast the device can read its own memory, and hardly at all by how fast it can multiply. That is why, as the folklore has it, generation is bound by memory. Next time I shall turn that folklore into a bound you can compute on the back of an envelope.

Two workloads, two stories, one moral. In training, the first question was where the bytes could be kept. In inference, it is how fast they can be fetched. In neither did the answer begin with how fast the machine can multiply — though in training, mark you, it does not end without it.

### The Bill

Let me present the account, sir, as I shall at the end of every chapter: what the chapter's mechanisms cost, in bytes moved and operations done.

There are two kinds of machine. The host's processor is built for latency: a few tens of threads, each as fast as possible, with its transistors spent on caches and on control so that no thread need wait. The device is built for throughput: thousands of threads, each individually slower, with its transistors spent on arithmetic, and with the wait for memory hidden behind other threads' work. Small jobs belong to the host. Large and uniform ones belong to the device, provided the bytes can keep pace.

The unit of work on the device is the kernel: a function written for one thread and executed by many, each thread told its own number, and from the number finding its own work. To start one is to launch it. The word came by way of Brook, at Stanford, in two thousand and four, which had it from the stream processors; the model that made it general is CUDA, announced with the GeForce eighty-eight hundred in November of two thousand and six.

The threads of a kernel do not run singly. They run in warps of thirty-two, a whole warp obeying one instruction at once, and the warp is named for the loom. How warps are formed, and what happens when the threads of one wish to do different things, is the business of the third chapter.

And the bill itself, for our one small kernel: two operations performed, twelve bytes moved. That ratio, operations to bytes, is the most useful single number one can know about a kernel, and it has a name, which you shall have next time.

So: on a graphics processor, the multiplication is the solved part. Performance is decided by where the bytes are when the arithmetic wants them, and by everything that is not multiplication.

The reading is short. NVIDIA's own programming guide, its opening pages, for the two machines in the maker's words. Nickolls, Buck, Garland and Skadron, "Scalable Parallel Programming with CUDA", from two thousand and eight: fourteen pages, and still the best short account of the model by the people who made it. Lindholm and his colleagues, of the same year, on the processor itself, where the remark about weaving sits beside a photograph of threads. Buck and his colleagues, "Brook for GPUs", from two thousand and four: the first four pages, for the state of things before. And Krizhevsky, Sutskever and Hinton, from two thousand and twelve, to be read this once not for the network but for the sentences about the cards.

At the desk you will find the kernel we walked, written out with the line that launches it, and at the bench a first launch of your own: the same kernel, on whatever card you have, against the host, at lengths from a handful of numbers to tens of millions. Somewhere between, the two machines change places.

Next time, the roof. Every machine has a limit set by its arithmetic and another set by its memory, and one small drawing shows which of the two a given kernel will strike. We shall draw it, and then we shall stand four pieces of work beneath it — a matrix multiplication, a training step, and the two halves of serving a language model — and see at a glance which of them are waiting for arithmetic, and which are waiting for bytes.

Mind where the bytes are, sir.

*— End of Chapter One.*

## Episode 2 — Chapter Two — The Roof

*Warp and Weft — An Audio Course in GPU Programming*

### A Number on a Box

Good day, sir.

The maker of a graphics card prints a number on its specification sheet, and the number is very large. For the card called the H one hundred, in the row for half-precision arithmetic on its tensor cores, NVIDIA prints one thousand nine hundred and seventy-nine teraflops. The unit is flops, floating-point operations per second, and a teraflops, which the trade shortens to a **teraflop**, is a trillion of them. So the sheet promises, near enough, two thousand trillion multiplications and additions every second.

There is a footnote, to which I shall return. But let me first tell you where this chapter ends. Last time we wrote the smallest of kernels, saxpy, which multiplies each element of an array by a number and adds another array to it. By the end of today you will be able to show, on the back of an envelope, that on this very card that kernel is permitted about half of one teraflop. Not half of the two thousand, sir. Half of *one*.

The complaint is an old one. John McCalpin, who has kept a benchmark of memory speed since the nineteen nineties, observed in its pages that several of the grandest machines of the day ran simple arithmetic over large arrays at four or five percent of their rated peak. The rest of the time, he wrote, they were idle, "waiting for cache misses to be satisfied." The ratings have grown beyond recognition since, and the complaint has not changed in the least.

What has changed is that we now have an instrument for it: one small drawing that says, for any machine and any kernel, which of two limits the kernel will strike. It is called the roofline, and it is the instrument we shall carry through every chapter that follows. Today we build it, and then we stand four pieces of work beneath it.

### Part One — Two Numbers Describe a Machine

For the purposes of this instrument, sir, a machine is two numbers and nothing else.

The first is the one on the box: its peak rate of arithmetic, in operations per second. That is how fast the machine can compute when the numbers it needs are already in its hands.

The second is its **memory bandwidth**: the rate at which bytes can be moved between the machine's memory and its arithmetic, in bytes per second. That is how fast the numbers can be put into its hands, and taken away again.

Let me give you both for a real card, as the maker prints them, and I must be careful here, because one of them comes with that footnote.

The H one hundred, in the form the maker calls SXM. For ordinary single-precision arithmetic the maker says sixty-seven teraflops. For half-precision arithmetic on the tensor cores it says one thousand nine hundred and seventy-nine. The **tensor cores** are the units built specially for matrix multiplication, and they have a chapter of their own later. But that row is marked, and the mark reads "with sparsity". It is a figure for sparse arithmetic, a special case, and not for the ordinary dense kind. For this card the maker prints no figure without that qualification. For its later machines it does print the rule: the ordinary figure is one half of the one shown. I shall apply that rule here and take half, and I tell you plainly that the halving is my reading and not the maker's sheet. That gives a peak of about nine hundred and ninety teraflops. Call it a thousand.

And the memory bandwidth of the same card, the maker says, is three point three five terabytes a second.

Now divide the one by the other, sir, because the quotient is the most revealing thing about the machine. A thousand trillion operations a second, against three and a third trillion bytes a second. That is about three hundred operations for every byte.

In plain terms: in the time this card's memory takes to deliver one byte, its arithmetic could have performed three hundred operations. If your program does three hundred operations with each byte it fetches, the two halves of the machine are in balance. If it does fewer, the arithmetic stands waiting for the memory. If it does more, the memory waits for the arithmetic.

That balancing figure has a name. The authors of the roofline call it the **ridge point**. NVIDIA's own performance guide calls it, more bluntly, the machine's ops to byte ratio. For the H one hundred, on my reading of the sheet, it is about three hundred operations per byte.

Where do the two numbers come from? There are two sources, and the authors of the roofline name both: the maker's specification, or a measurement of one's own. I have used the specification, and you should know which way that errs. A printed peak is what the hardware could do with nothing in its way, and a card in service can only do the same or less. So a roof drawn from the sheet, granted my halving, is the highest that roof could possibly stand. The true one lies somewhere inside it.

Hold on to that. A machine is two numbers, and their quotient is the number of operations it wants you to do with every byte.

### Part Two — One Number Describes a Kernel

A machine is two numbers. A kernel, for this instrument, is one.

At the end of the last chapter we billed saxpy: two operations performed, twelve bytes moved. I said the ratio of those had a name. Here it is. The ratio of the operations a kernel performs to the bytes it moves through memory is its **operational intensity**. The definition, in the words of the paper that introduced it, is "operations per byte of DRAM traffic" — DRAM being the main memory — and traffic, the authors are careful to say, means the bytes that actually travel to and from that memory, not bytes that were found waiting in a cache, or in any nearer store. On our device, that means bytes travelling to and from the device's memory.

You will also hear it called **arithmetic intensity**, sir, and you should know both names, because NVIDIA's guide and most engineers say arithmetic intensity, and the paper says operational. The authors chose their word on purpose, for two reasons: they wished to count the traffic at the memory itself, and they expected the idea to serve for operations that are not arithmetic at all. This course is partly about operations that are not arithmetic, so I shall keep the paper's word.

Saxpy, then: two operations for twelve bytes. Its operational intensity is one sixth of an operation per byte.

Now put the kernel on the machine. There are exactly two ways for it to be slow, and it must suffer whichever is worse.

It cannot finish its arithmetic faster than the arithmetic units can do it. That is one limit.

And it cannot finish before its bytes have been moved, and the bytes move no faster than the bandwidth allows. That is the other.

Take the second limit and turn it into a rate of arithmetic, because that is the form in which it pinches. The memory delivers three point three five trillion bytes a second. The kernel does one sixth of an operation with each byte. So the memory can feed the kernel enough bytes for only about half a trillion operations a second. Three point three five, divided by six: a little over half a teraflop.

There it is, sir. The card, on my reading of its sheet, can perform a thousand teraflops. Saxpy, on this card, can be fed fast enough for half of one. And even against the sixty-seven of plain single precision, which is all that so plain a kernel could use, that is under one part in a hundred. The rest of the arithmetic is not slow. It is not *used*. The arithmetic units stand idle, exactly as McCalpin's machines did, waiting for bytes.

The field has words for the two conditions, and you need them. A kernel whose rate is set by the memory is **memory bound**. A kernel whose rate is set by the arithmetic is **compute bound**. NVIDIA's guide says memory limited and math limited, and means the same. And the test is a single comparison: is the kernel's operational intensity below the machine's ridge point, or above it? One sixth is below three hundred by a factor of some eighteen hundred. Saxpy is memory bound, and it is not close.

### Part Three — The Drawing

Now the drawing, which puts all of that on one sheet. I shall describe it slowly, because you cannot see it and it is worth being able to draw from memory.

Take a sheet of paper. Along the bottom, left to right, runs operational intensity: operations per byte. Kernels that do little with each byte are at the left; kernels that do a great deal with each byte are at the right. Up the side runs the rate of arithmetic actually attainable, in operations per second. Both scales are logarithmic, so that each step along either is a multiplication by ten.

Draw the first limit. The machine's peak rate of arithmetic does not depend on the kernel at all, so it is a horizontal line, high up, straight across the sheet. Nothing can be above it.

Draw the second limit. The memory can feed a kernel its bandwidth multiplied by the kernel's intensity. Double the intensity and that doubles. So this limit is a line that climbs from the lower left toward the upper right, and on these scales it is a straight line at forty-five degrees.

The two lines cross. To the left of the crossing the slanted line is the lower; to the right, the flat one. Take, at every point, whichever is lower, and you have a shape: a slope rising from the left, and then a flat top. A lean-to and a flat top. That shape is the **roofline**, and the corner where the slope meets the flat is the ridge point.

To use it, find your kernel's intensity along the bottom and stand a column there, straight up, until it touches the roof. The authors say what the column tells you, in these words: "either it hits the flat part of the roof, which means performance is compute bound, or it hits the slanted part of the roof, which means performance is ultimately memory bound."

Under the slope, memory bound. Under the flat, compute bound. That is the entire instrument.

It comes from three men at Berkeley, Samuel Williams, Andrew Waterman and David Patterson, in a paper published in two thousand and nine, and three things they say about it are worth carrying away.

First, it is a bound and not a prediction. A real kernel sits *under* the roof, often well under, and never above. The model tells you what you cannot have. Their own defence of it is the best sentence in the paper: "A model need not be perfect, just insightful."

Second, the roof belongs to the machine. It is drawn once for a card, and then every kernel you ever write is a column standing somewhere beneath the same roof. You do not redraw it for each program.

Third, there may be lower roofs beneath the roof, each standing for something you have neglected to do, which you cannot rise above until you do it. The authors call each one a **performance ceiling**. We have met one already. Single-precision arithmetic done without the tensor cores has its ceiling on the H one hundred not at my thousand teraflops but at sixty-seven. That line sits far below the true roof, and no cleverness about memory will carry you through it.

Now a second card, sir, because two roofs teach more than one. The H two hundred is a later card of the same family, and I have its data sheet before me. Read down the rows for arithmetic and you will find every one of them identical to the older card's. Sixty-seven. One thousand nine hundred and seventy-nine with sparsity. Not one figure changed. What changed is the memory: there is more of it, and its bandwidth is four point eight terabytes a second where the older card's was three point three five.

Draw that. The flat part of the roof is at the same height exactly. The slope has been raised, by a little over four tenths, and so the ridge point has moved to the left: from about three hundred operations per byte to about two hundred.

Consider what that means. For any kernel under the flat part, the new card is no faster than the old one. Not by a hair. For a kernel under the slope, it is faster by as much as four tenths. The maker of the world's most celebrated multipliers brought out a new card and, on its own printed sheet, improved nothing about its multiplying. It improved the rate at which bytes arrive. One may take it, sir, that the maker has read its own roofline.

### Part Four — Work Beneath the Roof

Now let us stand real work under the roof: four pieces of it, two from training and two from inference, since in this course the two stand level. But first, one piece that belongs to neither, because it is the plain case and it teaches the most.

Take two large square matrices, each four thousand by four thousand, in half precision, and multiply them. I shall bill that one job twice.

The arithmetic is the same both times. Every entry of the result is a row of the one matrix against a column of the other: four thousand multiplications and four thousand additions. And there are four thousand times four thousand entries. That is a fixed quantity of arithmetic, and nothing I am about to say changes it.

Now the bytes, done carelessly. Suppose the kernel fetches each number from memory at the moment it is needed, every time it is needed. Each multiplication wants two numbers, at two bytes apiece. So four bytes are fetched for one multiplication and the addition that follows it. Two operations for four bytes. The operational intensity is one half.

Now the bytes, done with care. Three matrices are involved: the two being multiplied, and the result. Suppose every number in them travels to or from memory exactly once, and is otherwise kept close at hand. Then the traffic is three matrices' worth of bytes and no more, while the arithmetic is unchanged. Divide the one by the other and the intensity comes to the width of the matrix divided by three: about fourteen hundred operations per byte. That is the best that can be had. A real kernel approaches it and does not quite arrive.

One half, or fourteen hundred. The same arithmetic, to the last operation, stands either at the bottom of the slope or well under the flat, and all that changed was where the bytes were when the arithmetic wanted them. This is the multiplication the machine was built for, and when it is done properly the machine is content. How one gets from the careless form to the careful one, and where *close at hand* is, belongs to a later chapter.

Now the transformer. The work it mostly consists of, as you know, is a layer that multiplies the activations of some tokens by a large matrix of weights.

The cast, before anything moves. One matrix of weights, four thousand by four thousand, so nearly seventeen million weights, stored in half precision at two bytes apiece. And some number of tokens, each of which must be multiplied by that matrix. The number of tokens is the only thing I shall vary. Call it the count of tokens.

The bill, one item at a time.

The arithmetic. Each token meets each weight once: one multiplication and one addition. So the operations are two, times the number of weights, times the count of tokens. More tokens, proportionally more arithmetic.

The traffic. The weights must be read from memory: two bytes each, some thirty-three million bytes. And here is the point on which everything turns. The weights are read *once*, however many tokens there are. A hundred tokens can all be multiplied by the same weights after a single reading.

So divide. The operations grow with the count of tokens. The bytes, so far, do not. The operational intensity of this layer is therefore, very nearly, *the count of tokens itself*. One token, one operation per byte. A hundred tokens, a hundred operations per byte.

It does not climb for ever, and I must tell you why before I use it. Each token has activations of its own, going in and coming out, and those are traffic too. While the tokens are few they are a trifle beside the matrix. When the tokens are many they come to weigh as much as the matrix, and then more. So the intensity levels off, and it can never exceed half the layer's width: some two thousand. But while the tokens are few beside that, the rule could not be simpler. The intensity is the number of tokens passing through together.

Now the four pieces of work.

The first is a training step. In training, many sequences go through the layer together: say thirty-two sequences of a little over two thousand tokens each, some sixty-five thousand tokens at once. That is far past the point where the simple rule holds. The intensity is close to its limit, about two thousand. Under the flat. Compute bound, and comfortably. The backward pass through the same layer is two more multiplications of the same shape and sits in the same place. So the heavy part of a training step is waiting for arithmetic, which is as it should be. And mark the consequence, sir. The later card, with its faster memory, does almost nothing for this work, because under the flat the two roofs are one roof.

The second is also from training, and it is the line of the step that looks cheapest: the optimizer's update, which takes each weight, and its gradient, and nudges the one by the other. In its plainest form, with the weights kept in single precision, that is a multiplication and an addition per weight, reading two numbers and writing one. You have met that bill before, sir. It is saxpy, exactly, with an intensity of one sixth. So even in training, the most compute-bound work there is, one stage of every step sits at the very bottom of the slope, waiting for bytes. We shall price that properly when we take the training step apart.

The third is the first half of inference: **prefill**, as the serving engines call it, in which the whole of a prompt is pushed through the model at once. A prompt of two thousand tokens is two thousand tokens through the layer together. Two thousand is no longer few beside the layer's width, so the simple rule overstates it: the tokens' own activations now weigh as much as the matrix, and the intensity is about a thousand, not two thousand. That is still far to the right of the ridge. Under the flat. Compute bound. Prefill, on the roof, stands beside training.

The fourth is the second half of inference: **decode**, in which the model produces its answer one token at a time. One request, one new token, through the whole matrix. The count of tokens is one. The intensity is one. One operation per byte, on a machine whose ridge, on my reading, is at three hundred. That column stands so far down the slope that the card's arithmetic is idle for all but a three-hundredth part of the time.

So there is the folklore, sir, converted. *Decode is memory bound, they say.* Now you can say why, and by how much. The intensity of a decode step is one operation per byte; the machine wants three hundred.

And now the envelope I promised you. If each step must read every weight once, then a step cannot take less time than the reading. Take a model of eight billion weights in half precision: sixteen gigabytes. Divide by the bandwidth. On the H one hundred, sixteen gigabytes at three point three five terabytes a second is a little under five thousandths of a second. So that model, on that card, cannot produce more than about two hundred and ten tokens a second for one request, however fast the card can multiply. On the H two hundred, with its faster memory, the same division gives three hundred. Two numbers from a specification sheet, one division, and you have a bound on a product's speed.

Three consequences drop out, and each is something you have been told without being told why.

Why is it nearly free to batch requests at decode? Because the weights are read once for the whole batch. Sixty-four requests decoding together are sixty-four tokens through the layer: an intensity of about sixty, still far under the slope. The step takes scarcely longer than it did for one, since the reading was the whole cost and the reading has not grown. Sixty-four times the tokens, in the same time. On the slope, a larger batch is very nearly a gift.

Why does a larger batch eventually stop paying? Because the batch is the intensity, and the intensity moves the column to the right. When the batch reaches the ridge — about three hundred requests on the one card, about two hundred on the other, on my reading of the sheets — the column touches the flat part. From there, each further request costs its full share of arithmetic, the step grows longer in proportion, and the gift is over.

And why do prefill and decode, the same model on the same card, behave like two different programs? Because they are under different parts of the roof. One is waiting for arithmetic, the other for bytes, and what helps the one does nothing for the other.

Let me be honest about what I have left out. I counted only the weights. At decode each request must also read its own stored context, and that traffic, unlike the weights, is not shared: every request brings its own. A batch does not lift it as it lifts the weights, so a batched column stands further to the left than I have drawn it. That stored context, and what it costs to reach, belongs to the chapters on memory and on decoding. And I have drawn every kernel as though it touched the roof, which real kernels do not: the roof is where they would be if nothing else went wrong.

One debt, issued now. Attention, the operation that makes a transformer a transformer, is in its plain form a heavy mover of bytes, and it sits well down the slope. I undertake that before this course is done we shall bring it under the flat part of the roof.

### The Bill

The account, sir.

A machine, for our purposes, is two numbers: its peak rate of arithmetic, and its memory bandwidth. Their quotient is the ridge point, the number of operations the machine would like you to perform with each byte. For the H one hundred that is about three hundred; for the H two hundred, whose arithmetic is identical and whose memory is faster, about two hundred. Both figures rest on the maker's printed sheets and on my halving of a figure that the sheets give only with sparsity.

A kernel is one number: its operational intensity, operations performed per byte moved through memory. You will also hear it called arithmetic intensity.

Put the two together and you have the roofline: a slope rising from the left, where the memory sets the pace, and a flat top, where the arithmetic does. A kernel is a column under that roof. Under the slope it is memory bound; under the flat it is compute bound. The roof is a bound, never a prediction, and it is drawn once for the machine.

And beneath it, the work. A matrix multiplication done with care: under the flat, at some fourteen hundred operations per byte at best; done carelessly, at one half. A training step at a large batch: under the flat, save for the optimizer's update, which sits at one sixth. Prefill: under the flat. Decode: at one operation per byte for a single request, far down the slope, climbing by one for each request added to the batch, until the batch reaches the ridge and stops paying.

Saxpy's bill, as promised: two operations, twelve bytes, an intensity of one sixth, and on a card I have taken at a thousand teraflops, room for half of one.

The reading. Williams, Waterman and Patterson, "Roofline: An Insightful Visual Performance Model": some ten pages without its appendix, plainly written, and you need only the first half to own the idea. NVIDIA's guide to the performance background of its cards, which makes the same argument in the maker's own words, with the names math limited and memory limited. The two specification sheets themselves, footnotes included; they are the shortest documents on the shelf and the most instructive. And McCalpin's page on his benchmark, for the complaint in its original form.

At the desk the bound is derived, both roofs are drawn, and the envelope is worked for two sizes of model. At the bench there are two labs. One does all of today's arithmetic, so that you may change the card or the model and watch the columns move. The other measures the two numbers on whatever card you own, and then walks a kernel along the bottom of the drawing, from few operations per byte to many, until you can see the slope give way to the flat.

Next time, the loom itself. We have treated a kernel as a crowd of threads and asked nothing about how the crowd is organised. It is organised very particularly: into blocks, and within the blocks into warps of thirty-two that must move as one. What that buys, and what it costs when thirty-two threads wish to do thirty-two different things, is the third chapter.

Mind where the bytes are, sir.

*— End of Chapter Two.*

# Part Two — The Desk Volume

## How to Use This Volume

Each chapter of this volume is the desk companion to one chapter of the audio course, and each is written to stand on its own. A chapter walks its ground in the order the course walks it, in one narrated pass — the same story, told for the page, with less conversation and more derivation — and the apparatus is set where the story reaches it: a definition where a term is first needed, a derivation immediately after the claim it supports, a kernel at the point where its procedure is described, and its bill directly beneath it. The chapters are of very unequal length, by design: each is as long as its matter, and no chapter has been stretched to match a neighbour.

The division of labour between the two registers is strict in one respect. *Code is never read aloud.* The audio gives a kernel as a procedure — who holds what, what moves, in what order — and this volume gives the kernel itself. The teaching dialect is NVIDIA's CUDA, because the maker's manuals and the kernels in production use speak it; a kernel is written in CUDA C++ and, at the Bench, launched from Python.

Four kinds of box recur. A *kernel box* holds a kernel in full, with the line that launches it. A *bill box* states what a kernel costs: the bytes it moves to and from memory, the arithmetic operations it performs, and the ratio of the second to the first, its *operational intensity* — the number that says which part of the roofline the kernel sits under. A *trace box* follows a warp, a tile or a launch step by step. And a *model box* declares a cost model: every bill is relative to a decision about what is counted and what is ignored, and each model stands immediately before the first claim it governs. Boxes and exhibits are numbered by hand in the order of the text, and a citation of one is a link to it.

The course's two images — the *loom*, for threads that move together and what is passed between them, and the *roof*, for the bound a kernel climbs toward — are standing vocabulary here, always beside the terms of the field and never in their place. The loom is the field's own image: a warp of threads is named for weaving.

The course treats training and inference as two workloads on one device, and neither as the default. A mechanism is shown on whichever workload shows it best, and the instrument of Chapter 2 is applied to both from the start.

*The Bench* has labs of two kinds. A *pencil lab* needs no graphics card: it is arithmetic done by a script, it runs on any ordinary computer in seconds, and every number it feeds to an exhibit is copied from its output. A *device lab* needs a graphics card, and says which is the least that will do. Each device lab checks itself — it asserts what must hold on any device and prints what it measures beside the range or the ordering expected — and each carries a status: *authored, unverified* until it has been run on a device, and thereafter *verified*, with the device and the date. No measured figure appears in this volume before the lab that produces it has been verified; until then the text states an ordering or a bound derived on the page, and an exhibit that depends on a measurement is marked *awaiting the device run*. Figures that describe a particular card are quoted from its maker's own page, and say so.

Each narrated body closes with *The Bill*: what the chapter's mechanisms cost, in bytes moved and operations done. Then come the problems, in three tiers. Tier I is calisthenics; Tier II is the real thing, including, from the first chapter that has a kernel to break, a *sabotage* problem, in which a kernel is supplied with a seeded fault — a race, an access that defeats coalescing, a silent fallback — or, where a chapter has no kernel to break, an analysis with one, and the task is to find it and to price it; Tier III is starred and optional. Hints are segregated and spoiler-safe. Solutions are complete for Tier I, complete for the Tier II problems that finish arguments a chapter sketches and for every sabotage problem, and withheld — hints only — for Tier III. *The Reading* closes each chapter: every entry was read at the page before it was cited.

Nothing here appears unmotivated by the audio, and nothing in the audio pretends to a derivation that is not here.

## Chapter 1. Two Kinds of Machine

*Companion to Chapter One. The two machines of the course — the host, built for latency, and the device, built for throughput — and why the second is not a faster version of the first; a cost model in which the two change places exactly once; how graphics processors came to be programmed without disguise, from textures and triangles through Brook to CUDA; the kernel, a function written for one thread and executed by many, with the first of them written out, launched, traced and billed; and the thesis of the course, stated and shown once on each of its two workloads.*

### 1.1 Part One — A Machine for Latency, a Machine for Throughput

**The loom.** NVIDIA's programming guide, in its account of how the processor groups its threads, allows itself one sentence of history: "The multiprocessor creates, manages, schedules, and executes threads in groups of 32 parallel threads called *warps*. […] The term *warp* originates from weaving, the first parallel thread technology" (*CUDA C++ Programming Guide*, Release 12.9, §7.1; the sentence survives in the current guide). It stood already in the two papers of 2008 in which the machine's designers described it, where the architecture is introduced as "a new processor architecture we call single-instruction, multiple-thread (SIMT)" (Lindholm and others, 2008). On a loom the warp is the set of threads stretched lengthwise under tension; a whole rank of them is lifted in one motion, and the weft is carried across the opening. The course takes its two images from that sentence: the *warp* is the threads, and the *weft* is what passes between and through them — the bytes. Chapter 3 treats warps properly; this chapter needs only the two machines and the unit of work.

> **Definition 1.1 (Host and device).** The *host* is the central processor together with its memory: the machine on which a program starts and from which work is sent. The *device* is the graphics processor together with its own, separate memory. Code that runs on the device is *device code*. Bytes do not pass between the two memories except by being copied.

> **Definition 1.2 (Latency and throughput).** The *latency* of a piece of work is the time from its start to its finish. The *throughput* of a machine is the amount of work it completes per unit of time, counted over all the work in hand.

The two machines are designed to different ends, and the maker says so in terms: "While the CPU is designed to excel at executing a sequence of operations, called a *thread*, as fast as possible and can execute a few tens of these threads in parallel, the GPU is designed to excel at executing thousands of them in parallel (amortizing the slower single-thread performance to achieve greater throughput)" (*CUDA C++ Programming Guide* 12.9, §3.1). The difference is a difference in where the transistors are spent. A central processor spends them on what shortens one thread's latency: large caches, so that the byte next wanted is probably near; prediction of branches and execution out of order, so that no instruction waits that need not. A graphics processor is "designed such that more transistors are devoted to data processing rather than data caching and flow control", and it deals with slow memory by other means: it "can hide memory access latencies with computation, instead of relying on large data caches and complex flow control to avoid long memory access latencies, both of which are expensive in terms of transistors" (the same section). When one thread waits for its bytes, another runs. That stratagem needs other threads to exist; a throughput machine with one thread is merely slow.

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
% ---- the host
\node[lbl,anchor=south] at (22,47) {\textbf{the host}: a few tens of threads, each fast};
\foreach \i in {0,1,2,3} {
  \node[unit,minimum width=9mm,minimum height=9mm,font=\footnotesize] at (4.5+\i*10.5,40) {core};
}
\node[unit,minimum width=40.5mm,minimum height=7mm] at (20.25,30.5) {control: prediction, reordering};
\node[mem,minimum width=40.5mm,minimum height=9mm] at (20.25,21) {large caches};
\node[mem,minimum width=40.5mm,minimum height=8mm] (hm) at (20.25,6) {host memory};
\draw[flow,{Stealth[length=2.4mm]}-{Stealth[length=2.4mm]}] (20.25,10) -- (20.25,16.5);
% ---- the device
\node[lbl,anchor=south] at (93,47) {\textbf{the device}: thousands of threads, each slower};
\foreach \i in {0,...,11} {
  \foreach \j in {0,1,2,3} {
    \node[unit,minimum width=3mm,minimum height=3mm,inner sep=0pt] at (74+\i*3.45,42.5-\j*3.45) {};
  }
}
\node[lbl] at (93,28) {arithmetic, and little else};
\node[unit,minimum width=18mm,minimum height=6mm] at (82.5,21) {control};
\node[mem,minimum width=18mm,minimum height=6mm] at (103.5,21) {caches};
\node[mem,minimum width=40.5mm,minimum height=8mm] (dm) at (93,6) {device memory};
\draw[flow,{Stealth[length=2.4mm]}-{Stealth[length=2.4mm]}] (93,10) -- (93,17.5);
% ---- the journey
\draw[flow,{Stealth[length=2.4mm]}-{Stealth[length=2.4mm]}] (hm.east) -- node[lbl,above] {a copy} (dm.west);
\end{tikzpicture}
```

**Exhibit 1.1.** Two kinds of machine, schematically: where the transistors are spent. Areas are not to scale, and are not a claim about any particular chip.

Two consequences follow, and the chapter turns on them. *For a small job the host is quicker*: starting work on the device has a fixed cost, and a single thread of the device is slower than a single thread of the host. *For a large and uniform job the device is quicker, provided the bytes arrive as fast as the arithmetic consumes them.* Both can be had from the simplest model that distinguishes the two machines.

> **Model — Box 1.1: a fixed cost and two rates**
> A job consists of $n$ identical elements. On the host it takes time $T_{\mathrm{h}}(n) = n\,t_{\mathrm{h}}$. On the device, with the bytes already in device memory, it takes $T_{\mathrm{d}}(n) = L + n\,t_{\mathrm{d}}$, where $L > 0$ is the fixed cost of a launch and $t_{\mathrm{d}} < t_{\mathrm{h}}$: per element, in bulk, the device is the quicker. Counted: time, and nothing else. Ignored: every effect by which the time per element might itself depend on $n$ — the host's caches above all, which make $t_{\mathrm{h}}$ smaller for small $n$ and so only strengthen the first of the two consequences above.

> **Proposition 1.3 (The two machines change places once).** Under the model of Box 1.1, the device is quicker than the host if and only if
>
> $$n > n^{*} = \frac{L}{t_{\mathrm{h}} - t_{\mathrm{d}}} .$$
>
> For $n < n^{*}$ the host is quicker, however large the device's advantage per element.

*Proof.* $T_{\mathrm{d}}(n) < T_{\mathrm{h}}(n)$ reads $L + n\,t_{\mathrm{d}} < n\,t_{\mathrm{h}}$, that is, $L < n\,(t_{\mathrm{h}} - t_{\mathrm{d}})$; the bracket is positive, so one may divide by it. The difference $T_{\mathrm{h}}(n) - T_{\mathrm{d}}(n) = n\,(t_{\mathrm{h}} - t_{\mathrm{d}}) - L$ is increasing in $n$, negative at $n = 0$, and so changes sign exactly once. ∎

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}
\begin{loglogaxis}[width=10cm,height=5.6cm,xlabel={elements, $n$},ylabel={time},xmin=1,xmax=1e8,ymin=1e-7,ymax=1,xtick={1,1e2,1e4,1e6,1e8},ytick=\empty,legend pos=north west,legend style={font=\footnotesize,draw=none}]
\addplot[roof,domain=1:1e8,samples=60] {2e-9*x};
\addlegendentry{host: $n\,t_{\mathrm{h}}$}
\addplot[ceil,domain=1:1e8,samples=60] {2e-5+1e-10*x};
\addlegendentry{device: $L + n\,t_{\mathrm{d}}$}
\addplot[drop] coordinates {(1.0526e4,1e-7) (1.0526e4,2.105e-5)};
\node[lbl,anchor=west] at (axis cs:1.3e4,4e-7) {$n^{*}$};
\end{loglogaxis}
\end{tikzpicture}
```

**Exhibit 1.2.** The crossing of Proposition 1.3, on logarithmic axes. The curves are the model's, drawn for an arbitrary $L$ and arbitrary rates: the shape is the claim, and the position of $n^{*}$ on any real pair of machines is a measurement.

The model says nothing of how the bytes came to be on the device. If they start and must finish on the host, the journey is extra work, and Problem 1.4 shows that it does more than move $n^{*}$: a slow enough journey means the device never wins at all. Where the bytes are is thus already decisive in the first chapter, before any kernel has been examined.

**Exhibit 1.3.** *Awaiting the device run.* Lab 1a measures both sides of Proposition 1.3 for one kernel, at lengths from $2^{4}$ to $2^{26}$ elements, with the bytes on the device and again with the journey counted, and reports $n^{*}$ for the card it runs on. The lab is authored and has not yet been run on a device; no figure from it is quoted here until it has.

### 1.2 Part Two — Triangles, a Brook, and a Kernel

**Computing in disguise.** A graphics processor was built to draw, and when its drawing stages became programmable it could be made to compute, provided the computation was dressed as drawing: an array passed off as a texture, a calculation as the rendering of some geometry, the answer read back from an image. The paper that proposed the remedy describes the condition: "the user is forced to express their algorithm in terms of graphics primitives, such as textures and triangles. As a result, general-purpose GPU computing is limited to only the most advanced graphics developers" (Buck and others, 2004). Its remedy, *Brook*, extended C with two notions taken from the literature on stream processors: "A *stream* is a collection of records requiring similar computation while *kernels* are functions applied to each element of a stream." Underneath, a stream was still a texture ("Brook represents streams as floating point textures on the graphics hardware"); the programmer no longer had to know it.

| When | What |
| --- | --- |
| 2004 | Brook for GPUs (Stanford): C extended with streams and kernels, compiled to the graphics pipeline |
| November 2006 | The GeForce 8800, whose architecture "unifies the vertex and pixel processors and extends them"; in the same month NVIDIA introduces CUDA |
| February 2007 | CUDA 0.8, the initial public beta |
| June 2007 | CUDA 1.0 |
| 2008 | The designers' two accounts in print: the architecture (*IEEE Micro*) and the programming model (*ACM Queue*) |

**Exhibit 1.4.** From disguise to a programming model. Sources: Buck and others (2004); Lindholm and others (2008); the *CUDA C++ Programming Guide* 12.9, §3.2; NVIDIA's release notes for CUDA 1.0.

> **Definition 1.4 (Kernel; launch).** A *kernel* is a function written for one thread and executed by many: when called, it is "executed N times in parallel by N different *CUDA threads*, as opposed to only once like regular C++ functions" (*CUDA C++ Programming Guide* 12.9, §5.1). To start a kernel running is to *launch* it, and the launch states how many threads shall execute it.

The word is Brook's, and before Brook the stream processors'; the current guide records only that such a function is "for historical reasons, called a kernel". It is neither the kernel of an operating system nor the kernel of a convolution. Its designers' gloss is the shortest: "A *kernel* is simply C code for one thread of the hierarchy" (Nickolls and others, 2008).

The change of habit is this. On the host, work over an array is a loop and the programmer writes the loop. On the device the programmer writes only the loop's body — what is to be done for one element — and the launch supplies the multiplicity. Every thread executes the same code; what distinguishes them is that each is told its own position among the threads launched, and computes from it which element is its own. The threads of a launch are organized in equal *blocks*, and the blocks in a *grid* (Chapter 3 explains why); a thread learns the number of its block and its own number within the block, and the two together number every thread.

The first kernel anyone writes is *saxpy*, the name the linear-algebra libraries (the BLAS) give to single-precision $a x + y$: given a number $a$ and two arrays $x$ and $y$ of $n$ single-precision numbers, replace each $y_i$ by $a x_i + y_i$. Box 1.2 is the whole of it.

> **Kernel — Box 1.2: saxpy, one thread to an element**
> ```cuda
> extern "C" __global__
> void saxpy(const float a, const float* x, float* y, const int n)
> {
>     // Which element is mine? Blocks are numbered along the grid and
>     // threads within a block; together they number every thread.
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>
>     // The grid is a whole number of blocks, so the last block may
>     // reach past the end of the arrays. Those threads do nothing.
>     if (i < n) {
>         y[i] = a * x[i] + y[i];
>     }
> }
> ```
>
> The launch, from C++ on the host: enough blocks of 256 threads to cover $n$ elements.
>
> ```cuda
> int block = 256;
> int grid  = (n + block - 1) / block;
> saxpy<<<grid, block>>>(a, x, y, n);
> ```
>
> The same launch at the Bench, from Python, where the kernel's source is compiled when first launched:
>
> ```python
> saxpy = cupy.RawKernel(source, 'saxpy')
> saxpy((grid,), (block,), (numpy.float32(a), x, y, numpy.int32(n)))
> ```

Three things in the box are the device's own. The qualifier `__global__` marks a function as a kernel: one that the host may launch. The variables `blockIdx`, `blockDim` and `threadIdx` are supplied to every thread and differ from thread to thread: the number of its block, the number of threads in a block, and its own number within its block. And the launch names two sizes — the number of blocks and the number of threads in each — between its triple brackets (in Python, as its first two arguments). The guard — the test that $i < n$ — is not decoration: a grid is a whole number of blocks, so for most $n$ more threads are launched than there are elements, and Problem 1.5 removes the guard to see what they do.

> **Trace — Box 1.3: one thread of saxpy, among a million**
> The cast: the host; the device; in device memory, $x$ and $y$, a million single-precision numbers each; the number $a$.
>
> 1. The host launches the kernel with 3907 blocks of 256 threads, and continues with its own work.
> 1. On the device a thread starts. It is thread 188 of block 2, so it computes $i = 2 \times 256 + 188 = 700$.
> 1. $700 < n$, so it proceeds. It reads $x_{700}$ from device memory: four bytes.
> 1. It reads $y_{700}$: four bytes.
> 1. It multiplies $x_{700}$ by $a$ and adds $y_{700}$: two operations.
> 1. It writes the sum to $y_{700}$: four bytes. It is finished, and has communicated with no other thread.
> 1. Every other thread does the same with its own $i$, in no guaranteed order. The 192 threads whose $i$ is a million or more fail the test at step 3 and do nothing.

> **The Bill — Box 1.4: saxpy, per element**
> *Operations done*: one multiplication and one addition — 2. *Bytes moved* to and from device memory: $x_i$ read, $y_i$ read, $y_i$ written, four bytes each — 12. The ratio is one operation for every six bytes. Chapter 2 gives that ratio its name and its use: it is the number that says whether a kernel, on a given machine, runs short of arithmetic or of bytes.

### 1.3 Part Three — Where the Bytes Are

**The thesis.** *On a graphics processor the multiplication is the solved part. Performance is decided by where the bytes are when the arithmetic wants them, and by everything that is not multiplication.* The device was designed so that arithmetic should be plentiful; it follows that arithmetic is seldom what a program on it runs short of. The rest of the volume is the evidence, kernel by kernel. Here the claim is shown once on each of the two workloads the course keeps level.

**Training.** The network of Krizhevsky, Sutskever and Hinton (2012), built for the ImageNet contest, was trained on two graphics cards: "Our network takes between five and six days to train on two GTX 580 3GB GPUs" (Krizhevsky, Sutskever and Hinton, 2012). The authors name what bounded it: "In the end, the network's size is limited mainly by the amount of memory available on current GPUs and by the amount of training time that we are willing to tolerate." Memory is named first, with time beside it, and it shaped the architecture: "A single GTX 580 GPU has only 3GB of memory, which limits the maximum size of the networks that can be trained on it. […] Therefore we spread the net across two GPUs." A training step holds a great deal because its backward pass needs what its forward pass computed, and those intermediate results must be kept until they are used. What exactly is kept, and what it costs, is accounted for in Chapter 9.

**Inference.** A language model generating text produces one token at a time, and for each token very nearly all of its weights are read from device memory once. The arithmetic done for one token is small beside the bytes read to do it, so the time a token takes is set very nearly by the rate at which the device can read its own memory. Chapter 2 turns that observation into a bound that can be computed from two numbers on a maker's specification sheet.

In training the first question was where the bytes could be kept; in inference it is how fast they can be fetched. In neither does the answer begin with the rate of multiplication — though in training it does not end without it: five to six days is a limit of arithmetic.

### 1.4 The Bill

There are two kinds of machine. The host is built for latency: a few tens of threads, each as fast as possible, its transistors spent on caches and control so that no thread need wait. The device is built for throughput: thousands of threads, each slower, its transistors spent on arithmetic, the wait for memory hidden behind other threads' work. Under a fixed cost of launching and a better rate per element, the two change places exactly once (Proposition 1.3); when the bytes must make the journey from host to device and back, they may not change places at all (Problem 1.4). The unit of work on the device is the kernel, a function written for one thread and executed by many, each thread told its position and finding its work from it. The first kernel's bill is two operations and twelve bytes an element (Box 1.4).

**The register.** *Debts issued*: the memory a training step holds will be accounted for (payable in Chapter 9); the claim that a generated token waits on memory will be made a computable bound (payable in Chapter 2); warps, and what happens when the threads of one wish to differ, will be treated properly (payable in Chapter 3). *Debts paid*: none. *The audio chapter*: 3,216 spoken words. *The Bench*: lab 1a (a first launch; a device lab, authored and unverified — Exhibit 1.3 awaits it) and lab 1b (the missing guard; a pencil lab, run).

### 1.5 Problems

#### Tier I

> **Problem 1.1 (Blocks enough).** An array has $n = 1{,}000{,}000$ elements and a kernel is to be launched with blocks of 256 threads, one thread to an element. How many blocks must the grid have? How many threads are launched, and how many of them find no element?

> **Problem 1.2 (Four small bills).** State the bill per element — operations done, bytes moved to and from device memory — for each kernel, and the ratio of the first to the second. (a) saxpy in double precision. (b) $z_i = a x_i + y_i$ in single precision, the result written to a third array. (c) $y_i = a x_i$ in single precision. (d) The share of one element in a dot product: $x_i$ and $y_i$ are read in single precision and multiplied, and the product is added to a sum held in a register.

> **Problem 1.3 (Which machine).** For each job say which machine should do it, and which of the chapter's two consequences decides. (a) Adding two vectors of sixteen numbers that are in host memory. (b) Adding a constant to each of $2^{28}$ numbers that are already in device memory. (c) Parsing a configuration file of four kilobytes. (d) Adding a constant to each of $2^{28}$ numbers that are in host memory and are next needed in host memory.

#### Tier II

> **Problem 1.4 (The journey).** Extend the model of Box 1.1: the bytes start in host memory and the result must finish there, and the two copies together take time $n\,t_{\mathrm{j}}$. (a) Show that the device is quicker than the host for some $n$ if and only if $t_{\mathrm{d}} + t_{\mathrm{j}} < t_{\mathrm{h}}$, and find the crossing. (b) For saxpy, suppose each machine is limited only by the rate at which it moves bytes: the host moves its twelve bytes per element at $B_{\mathrm{h}}$ bytes per second, the device its twelve at $B_{\mathrm{d}}$, and the journey carries twelve bytes per element (eight out, four back) at $B_{\ell}$. Express the condition of (a) in the three rates. What does it require of the link between the two memories when $B_{\mathrm{d}}$ is very large?

> **Problem 1.5 (Sabotage: the missing guard).** The kernel of Box 1.2 is rewritten without its test:
>
> ```cuda
> int i = blockIdx.x * blockDim.x + threadIdx.x;
> y[i] = a * x[i] + y[i];
> ```
>
> It is launched on arrays of $n = 1000$ elements with blocks of 128 threads, the grid sized as in the box. (a) How many threads are launched, and which values of $i$ do the surplus threads compute? (b) What does each surplus thread read, and what does it write, and where? (c) Why might a test that compares the first $n$ elements of $y$ with the right answer pass? (d) Name one thing, available before the kernel is ever launched, that could have exposed the fault.

#### Tier III

> **Problem 1.6 (Hiding the wait ($\ast$)).** A thread of some kernel alternates between computing for a time $c$ and waiting for memory for a time $w$, during which it needs no arithmetic unit. One arithmetic unit serves a pool of such threads, switching between them at no cost. How many threads must the pool hold if the unit is never to be idle? What is the unit's throughput then, in computations per unit time, and what is the latency of any one thread's computation-and-wait? Relate your answers to the two definitions of Part One.

### 1.6 Hints

> **Hint (Problem 1.1).** A grid is a whole number of blocks: round up.

> **Hint (Problem 1.2).** Count a read and a write separately, and count only what passes to or from device memory: a sum held in a register moves no bytes.

> **Hint (Problem 1.3).** Ask first where the bytes are and where they are next wanted; then how many elements there are.

> **Hint (Problem 1.4).** The journey changes the device's time per element, not its fixed cost. For (b), a time per element is bytes per element divided by bytes per second.

> **Hint (Problem 1.5).** The grid is sized by rounding up. What lies in memory just past the end of an array is not nothing; it is whatever was put there.

> **Hint (Problem 1.6).** While one thread waits for $w$, how many others can each compute for $c$?

### 1.7 Solutions

> **Solution (Problem 1.1).** $1{,}000{,}000 / 256 = 3906.25$, so the grid needs $3907$ blocks. That launches $3907 \times 256 = 1{,}000{,}192$ threads, of which $192$ compute an $i$ of a million or more and find no element.

> **Solution (Problem 1.2).** (a) Two operations; three accesses of eight bytes, 24 bytes; ratio $1/12$. (b) Two operations; $x_i$ and $y_i$ read and $z_i$ written, 12 bytes; ratio $1/6$, the same as saxpy, though a third array now occupies memory. (c) One operation; one read and one write, 8 bytes; ratio $1/8$. (d) Two operations, the multiplication and the addition to the sum; two reads, 8 bytes, and no write to memory; ratio $1/4$. In every case the bytes outnumber the operations.

> **Solution (Problem 1.3).** (a) The host: sixteen elements lie far below any crossing, the launch's fixed cost alone exceeding the work (the first consequence). (b) The device: the job is large and uniform and the bytes are already where the arithmetic is (the second). (c) The host: the work is one thread's, full of branches, and has no uniform elements to distribute; a throughput machine with one thread is merely slow. (d) Not decided by the count of elements. The bytes must make the journey both ways, and by Problem 1.4 the device wins only if the journey is quicker than the host's own handling of the same bytes; for an operation as slight as one addition per element there is no arithmetic for the device to save, so the host is the presumption, to be overturned only by measurement.

> **Solution (Problem 1.4).** (a) With the journey the device takes $L + n\,(t_{\mathrm{d}} + t_{\mathrm{j}})$. This is less than $n\,t_{\mathrm{h}}$ exactly when $L < n\,(t_{\mathrm{h}} - t_{\mathrm{d}} - t_{\mathrm{j}})$. If $t_{\mathrm{d}} + t_{\mathrm{j}} < t_{\mathrm{h}}$ the bracket is positive and the device is quicker for
>
> $$n > n^{**} = \frac{L}{t_{\mathrm{h}} - t_{\mathrm{d}} - t_{\mathrm{j}}} ,$$
>
> which exceeds the $n^{*}$ of Proposition 1.3, the denominator being smaller. If $t_{\mathrm{d}} + t_{\mathrm{j}} \ge t_{\mathrm{h}}$ the right-hand side is never positive while $L$ is, and the device is quicker for no $n$. (b) The times per element are $t_{\mathrm{h}} = 12/B_{\mathrm{h}}$, $t_{\mathrm{d}} = 12/B_{\mathrm{d}}$ and $t_{\mathrm{j}} = 12/B_{\ell}$, so the condition is
>
> $$\frac{1}{B_{\mathrm{d}}} + \frac{1}{B_{\ell}} < \frac{1}{B_{\mathrm{h}}} .$$
>
> As $B_{\mathrm{d}}$ grows the first term vanishes and the condition becomes $B_{\ell} > B_{\mathrm{h}}$: the link between the two memories must move bytes faster than the host moves them within its own memory. For a kernel that does so little arithmetic per byte, no speed of the device compensates for a slow journey; the device's memory is not where the bytes were.

> **Solution (Problem 1.5).** (a) The grid has $\lceil 1000/128 \rceil = 8$ blocks, so $1024$ threads are launched. The $24$ surplus threads are threads 104 to 127 of block 7, and compute $i = 1000, \dots, 1023$. (b) Each reads $x_i$ and $y_i$ from the four bytes that lie $4i$ bytes beyond the start of each array — past its end — and writes $a x_i + y_i$ over the latter. What it reads is whatever those bytes hold; what it overwrites is whatever lay after $y$ in device memory. (c) The first $n$ elements are computed correctly by the other thousand threads, and the damage is elsewhere: in another array, if one was allocated after $y$, or in unused space, in which case nothing visible happens at all. Nothing need crash. The fault is silent corruption of a neighbour, appearing or not according to how memory happened to be laid out. This very instance is likely to be the invisible case at the Bench: CuPy's memory pool rounds an allocation up to a multiple of 512 bytes, so 1000 single-precision numbers are given 4096 bytes, room for exactly 1024, and the stray writes land in the array's own slack. (d) A compiler's warning: with the test removed the parameter `n` is unused, and the kernel's source compiled as ordinary C++ with warnings on, as lab 1b compiles it, says so. (The compiler that builds device code need not.) *Demonstrated* (lab 1b, on the host, the grid's threads run one after another over arrays with room to spare): 1024 threads launched for 1000 elements; 24 elements past the end overwritten, elements 1000 to 1023; and the warning of an unused parameter.

### 1.8 The Reading

Each entry was read at the page; where the page was a copy of the printed article hosted elsewhere than by its publisher, the entry says so.

- NVIDIA, [*CUDA C++ Programming Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Programming_Guide.pdf) (9 June 2025). §3.1 for the two machines in the maker's words; §5.1 for the kernel; §7.1 for the warp and the loom. Its successor, the restructured [*CUDA Programming Guide*](https://docs.nvidia.com/cuda/cuda-programming-guide/), is the one to work from, and keeps the weaving sentence in its chapter on advanced kernel programming.
- J. Nickolls, I. Buck, M. Garland and K. Skadron, ["Scalable Parallel Programming with CUDA"](https://queue.acm.org/detail.cfm?id=1365500), *ACM Queue*, March/April 2008, pp. 40–53. Fourteen pages, and still the best short account of the model by those who made it. Read whole in a hosted copy of the printed article.
- E. Lindholm, J. Nickolls, S. Oberman and J. Montrym, "NVIDIA Tesla: A Unified Graphics and Computing Architecture", *IEEE Micro*, March–April 2008, pp. 39–55. The processor itself: where SIMT is named, and where the remark about weaving sits beside a photograph of threads. Savour the section on the streaming multiprocessor; skim the graphics pipeline. Read whole in a hosted copy of the printed article.
- I. Buck, T. Foley, D. Horn, J. Sugerman, K. Fatahalian, M. Houston and P. Hanrahan, ["Brook for GPUs: Stream Computing on Graphics Hardware"](https://graphics.stanford.edu/papers/brookgpu/), SIGGRAPH 2004. Read the first four pages, for the state of affairs before and for the kernel's first definition in this line of descent.
- A. Krizhevsky, I. Sutskever and G. E. Hinton, ["ImageNet Classification with Deep Convolutional Neural Networks"](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html), *Advances in Neural Information Processing Systems* 25 (2012). Read this once not for the network but for §1 and §3.2, on the cards.

## Chapter 2. The Roof

*Companion to Chapter Two. The roofline model: a machine described by two numbers, its peak rate of arithmetic and its memory bandwidth, and by their quotient, the ridge point; a kernel described by one, its operational intensity; the bound that follows, proved; the drawing, for two cards from their maker's printed figures; and four pieces of work stood beneath it — a matrix multiplication, a training step with its optimizer's update, prefill and decode — with the decode bound that can be computed from a specification sheet, and the reason a larger batch is at first nearly free and then stops paying.*

### 2.1 Part One — Two Numbers Describe a Machine

**A number on a box.** For its H100, in the row for half-precision arithmetic on the tensor cores, NVIDIA prints 1,979 teraFLOPS — with a footnote, taken up below — which is very nearly two thousand trillion floating-point operations a second. This chapter ends by showing that the kernel of Chapter 1, on that card, is permitted about half of *one*. The complaint is old. The reference page of the STREAM benchmark records that "several current high-end machines run simple arithmetic kernels for out-of-cache operands at 4-5% of their rated peak speeds — that means that they are spending 95-96% of their time idle and waiting for cache misses to be satisfied" (McCalpin). The instrument for the complaint is the *roofline* of Williams, Waterman and Patterson, and it needs very little.

> **Definition 2.1 (The two numbers of a machine).** The *peak arithmetic rate* $\pi$ of a machine is the greatest number of floating-point operations it can perform per second, its operands being already at hand. Its *memory bandwidth* $\beta$ is the greatest number of bytes per second that can be moved between its memory and its arithmetic. Rates are quoted in *FLOPS*, floating-point operations per second, with the usual prefixes: a teraFLOPS is $10^{12}$ operations a second.

The authors of the model name two sources for the pair: "Peak floating-point performance can be found using the hardware specifications or microbenchmarks", and for memory they "wrote a series of progressively optimized microbenchmarks designed to determine sustainable DRAM bandwidth". This chapter uses the maker's specifications, which err in a known direction: a printed peak is what the hardware could do with nothing in its way, so a roof drawn from it is, granted the halving described below, the highest that roof could stand. Lab 2b measures the pair instead.

| As printed by the maker | H100 SXM | H200 SXM |
| --- | --- | --- |
| FP32 | 67 teraFLOPS | 67 TFLOPS |
| FP16 Tensor Core, *with sparsity* | 1,979 teraFLOPS | 1,979 TFLOPS |
| GPU memory | 80 GB | 141 GB |
| GPU memory bandwidth | 3.35 TB/s | 4.8 TB/s |

**Exhibit 2.1.** Two cards, from NVIDIA's own pages (read 26 November 2026): the H100's specification table and the H200's data sheet, whose columns are marked "Preliminary specifications. May be subject to change." The tensor-core rows carry the footnote "With sparsity" on both.

Two things in the table want care. First, the two cards' rows for arithmetic are identical; they differ in memory alone. Second, the tensor-core figure is printed for sparse arithmetic only, and for these cards no dense figure is printed. For its later systems the maker prints the rule — "Dense performance is $\tfrac{1}{2}$ sparse spec shown" — and *this volume applies that rule to these cards, as its own reading*: where a dense half-precision rate is needed it takes half the printed figure, 989.5 teraFLOPS, and says so. The single-precision row carries no footnote. (Tensor cores are the units built for matrix multiplication; Chapter 7 treats them.)

> **Definition 2.2 (Ridge point).** The *ridge point* of a machine is the quotient $\rho = \pi / \beta$, in operations per byte: the number of operations the machine can perform in the time its memory takes to deliver one byte.

The name is the model's: "the ridge point, where the diagonal and horizontal roofs meet, offers an insight into the overall performance of the computer. The x-coordinate of the ridge point is the minimum operational intensity required to achieve maximum performance" (Williams, Waterman and Patterson). NVIDIA's performance guide has the same quantity under a blunter name: "the ratio of a processor's math and memory bandwidths, is sometimes called ops:byte ratio", and works it for an older card, which "has a peak math rate of 125 FP16 Tensor TFLOPS, an off-chip memory bandwidth of approx. 900 GB/s, and an on-chip L2 bandwidth of 3.1 TB/s, giving it a ops:byte ratio between 40 and 139".

| Ridge point, operations per byte | H100 SXM | H200 SXM |
| --- | --- | --- |
| single precision, 67 teraFLOPS | 20.00 | 13.96 |
| half precision, tensor cores, printed figure | 590.7 | 412.3 |
| half precision, tensor cores, halved (our dense reading) | 295.4 | 206.1 |

**Exhibit 2.2.** Ridge points of the two cards (lab 2a). The last row is the one the chapter works with: about three hundred operations per byte, and about two hundred.

### 2.2 Part Two — One Number Describes a Kernel

> **Definition 2.3 (Operational intensity).** The *operational intensity* of a kernel that performs $W$ operations and moves $Q$ bytes to and from memory is $I = W / Q$, in operations per byte.

The definition is the paper's: "we use the term operational intensity to mean operations per byte of DRAM traffic. We define total bytes accessed as those that go to the main memory after they have been filtered by the cache hierarchy." The quantity is more often called *arithmetic intensity* — NVIDIA's guide uses that name — and the authors explain why they did not: the older terms "measure traffic between the processor and cache, whereas we want to measure traffic between the caches and DRAM", and "we think the model will work with kernels where the operations are not arithmetic". This volume keeps the paper's word, and takes "memory" to be the device's memory: $Q$ counts the bytes that travel between device memory and the processor, not bytes found in a nearer store. The paper itself allows the choice ("Fallacy: The Roofline model must use DRAM bandwidth").

> **Model — Box 2.1: the roofline's cost model**
> *Counted*: $W$, the floating-point operations a kernel performs, a multiplication and an addition counting one each; and $Q$, the bytes it moves to and from device memory. *The machine*: at most $\pi$ operations per second, at most $\beta$ bytes per second, and the two kinds of work may overlap perfectly. *Ignored*: everything else — the cost of launching, of instructions that are not arithmetic, of waiting for anything but memory, and every way a real kernel falls short of either limit. The model therefore yields bounds, never predictions.

> **Proposition 2.4 (The roofline bound).** Under the model of Box 2.1, a kernel with $W$ operations and $Q$ bytes takes time
>
> $$t \ge \max\!\left(\frac{W}{\pi},\ \frac{Q}{\beta}\right),$$
>
> and its rate of arithmetic $W/t$ satisfies
>
> $$\frac{W}{t} \le \min\bigl(\pi,\ \beta I\bigr), \qquad I = \frac{W}{Q}.$$

*Proof.* The kernel's $W$ operations cannot be performed in less than $W/\pi$, nor its $Q$ bytes moved in less than $Q/\beta$; it is finished only when both are done, so $t$ is at least the larger. Dividing $W$ by each lower bound on $t$ gives $W/t \le \pi$ and $W/t \le W\beta/Q = \beta I$. ∎

The second form is the paper's formula, "Attainable GFlops/sec = Min(Peak Floating Point Performance, Peak Memory Bandwidth x Operational Intensity)". The first is how NVIDIA's guide states it: the time is the greater of a memory time and a math time, and "If math time is longer we say that a function is math limited, if memory time is longer then it is memory limited."

> **Definition 2.5 (Memory bound; compute bound).** On a given machine a kernel is *memory bound* if $\beta I < \pi$, that is, if its operational intensity is below the machine's ridge point, $I < \rho$; it is *compute bound* if $I \ge \rho$.

> **The Bill — Box 2.2: saxpy on the H100**
> From Box 1.4: $W = 2$ and $Q = 12$ per element, so $I = 1/6$. The ridge point is about $295$ (halved figure) and $1/6$ is below it by a factor of some $1{,}800$: the kernel is memory bound. The memory can feed it $\beta I = 3.35 \times 10^{12} / 6$, that is, $0.558$ teraFLOPS. On a card whose peak is taken as $989.5$ teraFLOPS that is $0.056\%$ of the peak; even against the footnote-free single-precision $67$ it is $0.83\%$. The remaining arithmetic is not slow. It is unused.

### 2.3 Part Three — The Drawing

Plot operational intensity along the horizontal axis and attainable rate up the vertical, both logarithmic. The bound $W/t \le \pi$ is a horizontal line. The bound $W/t \le \beta I$ rises in proportion to $I$, which on logarithmic axes is a straight line of unit slope. The lower of the two at each $I$ is the roof: a slope from the left, a flat top, and between them the ridge point, at $I = \rho$. A kernel is a column standing at its own $I$; in the authors' words, "either it hits the flat part of the roof, which means performance is compute bound, or it hits the slanted part of the roof, which means performance is ultimately memory bound."

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}
\begin{loglogaxis}[width=13cm,height=8.2cm,xlabel={operational intensity $I$ (operations per byte)},ylabel={attainable rate (teraFLOPS)},xmin=0.1,xmax=10000,ymin=0.2,ymax=3000,legend pos=south east,legend style={font=\footnotesize,draw=none},legend cell align=left]
\addplot[roof,black!45] coordinates {(0.1,0.48) (206.15,989.5) (10000,989.5)};
\addlegendentry{H200 SXM: $\beta = 4.8$ TB/s}
\addplot[roof] coordinates {(0.1,0.335) (295.37,989.5) (10000,989.5)};
\addlegendentry{H100 SXM: $\beta = 3.35$ TB/s}
\addplot[ceil] coordinates {(20,67) (10000,67)};
\addlegendentry{a ceiling: single precision, no tensor cores}
\addplot[drop] coordinates {(295.37,0.2) (295.37,989.5)};
\addplot[drop] coordinates {(206.15,0.2) (206.15,989.5)};
\node[kern] at (axis cs:0.1667,0.558) {};
\node[lbl,anchor=north west] at (axis cs:0.18,0.52) {1};
\node[kern] at (axis cs:1,3.35) {};
\node[lbl,anchor=north west] at (axis cs:1.08,3.1) {2};
\node[kern] at (axis cs:62.06,207.9) {};
\node[lbl,anchor=north west] at (axis cs:67,195) {3};
\node[kern] at (axis cs:1024,989.5) {};
\node[lbl,anchor=south] at (axis cs:1024,1100) {4};
\node[kern] at (axis cs:1365.3,989.5) {};
\node[lbl,anchor=south] at (axis cs:1420,1100) {5};
\node[kern] at (axis cs:1985.9,989.5) {};
\node[lbl,anchor=south] at (axis cs:2150,1100) {6};
\node[lbl,anchor=south east] at (axis cs:200,0.22) {$\rho = 206$};
\node[lbl,anchor=south west] at (axis cs:305,0.22) {$\rho = 295$};
\end{loglogaxis}
\end{tikzpicture}
```

**Exhibit 2.3.** Two roofs from the maker's printed figures, the flat part at half the printed tensor-core figure (our dense reading; Exhibit 2.1). On the H100's roof: 1, saxpy and the plain optimizer step; 2, decode, one request; 3, decode, 64 requests; 4, prefill, 2048 tokens; 5, matrix multiplication, $n = 4096$; 6, a training step, 65,536 tokens (Exhibit 2.5). The dotted lines mark the two ridge points. Every kernel is drawn on the roof; a real one lies beneath it.

Three properties of the instrument matter in use.

*It bounds; it does not predict.* A kernel lies under the roof, often far under, and never above. The authors' defence of that modesty — "A model need not be perfect, just insightful" — places the model in the tradition of bound-and-bottleneck analysis, of which they name the best-known instance: "The best-known example is surely Amdahl's Law".

*It belongs to the machine.* "Note that these limits are created once per multicore computer, not once per kernel." The roof is drawn once; every kernel is a column beneath the same one.

*It admits lower ceilings.* An optimization not made is a lower roof: "We can think of each of these optimizations as a 'performance ceiling' below the appropriate Roofline, meaning that you cannot break through a ceiling without performing the associated optimization." The dashed line of Exhibit 2.3 is one: single-precision arithmetic that does not use the tensor cores cannot rise above 67 teraFLOPS on either card, whatever is done about memory. Later chapters add others (an access pattern that defeats coalescing lowers the slope; Chapter 5).

**Two roofs.** The H200's arithmetic rows are the H100's; its bandwidth is $4.8/3.35 = 1.433$ times greater. Its roof therefore has the same flat part and a slope raised by that factor, and its ridge point lies to the left, at about $206$ where the H100's is at about $295$. For a compute-bound kernel the later card is, by these figures, no faster at all; for a memory-bound one it is faster by up to $43\%$. Its data sheet makes the claim in those terms: the H200 offers memory "at 4.8 terabytes per second (TB/s) — that's nearly double the capacity of the NVIDIA H100 Tensor Core GPU with 1.4X more memory bandwidth."

### 2.4 Part Four — Work Beneath the Roof

The work a transformer mostly consists of is the multiplication of the activations of some tokens by a matrix of weights. Let the matrix be $d \times d$, stored in half precision (two bytes a weight), and let $T$ tokens pass through it together. What $T$ is depends on the workload, and nothing else will be varied.

> **Proposition 2.6 (The intensity of a layer).** A $d \times d$ layer in half precision applied to $T$ tokens, the weights read once and each token's $d$ activations read once and its $d$ results written once, has
>
> $$W = 2Td^{2}, \qquad Q = 2d^{2} + 4Td, \qquad I(T) = \frac{Td}{d + 2T}.$$
>
> $I(T)$ increases with $T$, and $I(T) < T$ and $I(T) < d/2$ for every $T$.

*Proof.* Each token meets each of the $d^{2}$ weights in one multiplication and one addition: $W = 2Td^{2}$. The weights are $2d^{2}$ bytes, read once however many tokens there are; the activations in and out are $2Td$ bytes each. Dividing, $I = 2Td^{2}/(2d^{2} + 4Td) = Td/(d + 2T)$. Writing $I = T \cdot d/(d+2T)$ shows $I < T$; writing $I = (d/2) \cdot 2T/(d+2T)$ shows $I < d/2$; and $dI/dT = d^{2}/(d+2T)^{2} > 0$. ∎

So while $T$ is small beside $d/2$ the intensity of the layer is very nearly $T$ itself: *the number of tokens passing through together*. The weights are read once for all of them, so the bytes hardly grow while the operations grow in proportion. Only when the tokens are many do their own activations become the traffic, and the intensity levels off below $d/2$.

| $T$ | $I(T)$ | What $T$ might be |
| --- | --- | --- |
| 1 | 1.0 | decode, one request |
| 8 | 8.0 | decode, 8 requests in the batch |
| 64 | 62.1 | decode, 64 requests |
| 256 | 227.6 | decode, 256 requests |
| 2048 | 1024.0 | prefill of a prompt of 2048 tokens |
| 8192 | 1638.4 | prefill of a prompt of 8192 tokens |
| 65,536 | 1985.9 | training: 32 sequences of 2048 tokens |

**Exhibit 2.4.** One layer of width $d = 4096$ in half precision: $I(T) = Td/(d + 2T)$, with limit $d/2 = 2048$ (lab 2a). The layer reaches the H100's ridge point at $T = 345$ and the H200's at $T = 229$ (halved figure).

**A matrix multiplication.** The plain case first: two $n \times n$ matrices multiplied, $2n^{3}$ operations. What it costs in bytes depends entirely on how it is done.

> **The Bill — Box 2.3: one multiplication, two bills**
> $n = 4096$, half precision, $W = 2n^{3}$ in both. *Carelessly*: every operand is fetched from device memory each time it is used — $2n^{3}$ fetches of two bytes, and $n^{2}$ results written — so $Q = 4n^{3} + 2n^{2}$ and $I = 0.4999$. *With care*, at best: each element of the two operands is brought from memory once and kept at hand, and each result written once, so $Q = 6n^{2}$ and $I = n/3 = 1365.3$; a real kernel approaches that figure and does not quite reach it. The arithmetic is identical to the last operation. The intensity differs by a factor of $2{,}731$, and on either card the first form is memory bound by a factor of several hundred while the second is compute bound. How the second is achieved — where "at hand" is — is Chapter 7.

**A training step.** Many sequences pass through together: 32 sequences of 2048 tokens are $T = 65{,}536$, and $I = 1985.9$, close to the limit $d/2$ and far to the right of either ridge point. The layer is compute bound; so is the backward pass through it, which is two further multiplications of the same shape. But the step has one more stage, the optimizer's update. In its plainest form it replaces each weight $w$ by $w - \eta g$: one multiplication and one addition, two numbers read and one written. That is saxpy, with $I = 1/6$ in single precision (Box 2.2). So even the most compute-bound of workloads has, in every step, a stage at the bottom of the slope; Problem 2.3 prices a more realistic one, and Chapter 9 takes the whole step apart.

**Prefill.** The first half of inference from a language model: the whole prompt is pushed through at once. A prompt of 2048 tokens is $T = 2048$ and $I = 1024$. Compute bound: on the roof, prefill stands beside training.

**Decode.** The second half: one new token for each request, through the whole of the weights. For one request $T = 1$ and $I = 1.0$, on a machine whose ridge point is some three hundred: the column stands far down the slope.

| Kernel | $I$ | H100 SXM | H200 SXM |
| --- | --- | --- | --- |
| saxpy; the plain optimizer step | 0.167 | 0.56, memory | 0.80, memory |
| decode, 1 request | 1.000 | 3.35, memory | 4.80, memory |
| decode, 64 requests | 62.06 | 207.90, memory | 297.89, memory |
| prefill, 2048 tokens | 1024.0 | 989.50, compute | 989.50, compute |
| matrix multiplication, $n = 4096$ | 1365.3 | 989.50, compute | 989.50, compute |
| training, 65,536 tokens | 1985.9 | 989.50, compute | 989.50, compute |

**Exhibit 2.5.** Where each piece of work sits, and the rate each roof allows it, in teraFLOPS, with which limit binds (lab 2a; flat part at the halved figure). Under the slope the later card allows $1.433$ times more; under the flat, the same.

The decode step can be bounded without drawing anything.

> **Proposition 2.7 (The decode bound).** Let a model's weights occupy $P$ bytes in half precision, and let a decode step for a batch of $B$ requests read every weight once and perform two operations per weight per request. Then, counting the weights' traffic alone, the step has $W = PB$, $Q = P$ and $I = B$; it takes time at least $\max(P/\beta,\ PB/\pi)$; and the tokens produced per second are at most
>
> $$\min\!\left(\frac{B\beta}{P},\ \frac{\pi}{P}\right).$$
>
> The step is memory bound exactly while $B < \rho$.

*Proof.* $P$ bytes are $P/2$ weights, each met by each of the $B$ requests in two operations: $W = 2 \cdot (P/2) \cdot B = PB$. The traffic counted is the weights, $Q = P$. Proposition 2.4 gives the time; the step yields $B$ tokens, so the rate of tokens is at most $B/\max(P/\beta, PB/\pi) = \min(B\beta/P,\ \pi/P)$. The first term is the smaller exactly when $B\beta < \pi$. ∎

| Weights, half precision | H100 SXM | H200 SXM |
| --- | --- | --- |
| 8 billion, 16 GB | 4.78 ms; 209.4 steps/s | 3.33 ms; 300.0 steps/s |
| 30 billion, 60 GB | 17.91 ms; 55.8 steps/s | 12.50 ms; 80.0 steps/s |

**Exhibit 2.6.** The decode bound $P/\beta$: the least time a step can take, and the most steps a second, from the printed bandwidths alone (lab 2a). For one request, steps a second are tokens a second.

Three pieces of folklore are corollaries.

*Decode is memory bound.* Its intensity is the batch size, and a single request stands at $I = 1$ against a ridge point of some three hundred.

*Batching decode is at first nearly free, and then stops paying.* While $B < \rho$ the step's time is $P/\beta$, which does not depend on $B$: the weights are read once for the whole batch, and tokens per second grow in proportion to $B$. For 8 billion weights on the H100 that is $209.4 \times B$ tokens a second. At $B = \rho$ — about $295$ on the H100 and $206$ on the H200, by the halved figure — the column reaches the flat part; thereafter the rate of tokens is $\pi/P$, which for that model is $61{,}844$ tokens a second on either card, and a larger batch buys nothing but latency. (Exhibit 2.4 puts the layer's own crossing a little later, at $T = 345$ and $229$: the difference is the activations' traffic, which Proposition 2.6 counts and this bound omits.)

*Prefill and decode behave like different programs.* They are under different parts of the same roof. Whatever raises $\beta$ helps decode and does nothing for prefill; whatever raises $\pi$ does the reverse.

**What was left out.** Proposition 2.7 counts the weights alone. At decode each request also reads its own stored context in the attention layers. That traffic is not shared as the weights are: every request brings its own, so a batch does not raise its intensity as it raises the weights', and a batched column stands further left than it is drawn. That traffic, and the price of reaching it, is the matter of Chapters 5 and 10. And every kernel here has been set on the roof. Attention in its plain form is a heavy mover of bytes and sits well down the slope; bringing it under the flat part is the work of Chapter 8.

**Exhibit 2.7.** *Awaiting the device run.* Lab 2b measures a machine's two numbers on the device it runs on — memory bandwidth from two kernels that do little or no arithmetic, the rate of arithmetic from a kernel that evaluates a polynomial of degree $k$ at every element, $2k$ operations for 8 bytes — and walks $k$ from 1 to 4096, an intensity of $1/4$ to $1024$, to show the slope give way to the flat. The lab is authored, its kernels compile and compute correctly on the host, and it has not yet been run on a device; no figure from it is quoted here until it has.

### 2.5 The Bill

A machine is two numbers, $\pi$ and $\beta$, and their quotient $\rho = \pi/\beta$, the ridge point. A kernel is one number, $I = W/Q$, its operational intensity, also called arithmetic intensity. The kernel's rate is at most $\min(\pi, \beta I)$ (Proposition 2.4): memory bound under the slope, where $I < \rho$, and compute bound under the flat. The roof is a bound and belongs to the machine. By the maker's printed figures and this volume's halving of the tensor-core row, $\rho \approx 295$ for the H100 and $\approx 206$ for the H200, whose arithmetic is the same and whose memory is faster. A layer's intensity is very nearly the number of tokens through it together while that number is small beside $d/2$, and never more than $d/2$ (Proposition 2.6): one for a single decoding request, the batch size for a batch, 1024 for a prompt of 2048 tokens prefilled, 1986 in training. And the small kernel's bill: $I = 1/6$, and on a card of a thousand teraFLOPS, room for $0.558$.

**The register.** *Debts issued*: attention will be brought under the flat part of the roof (payable in Chapter 8); how a matrix multiplication is taken from $I = 1/2$ to $I = n/3$ (Chapter 7); the optimizer's step priced within a whole training step (Chapter 9); the stored context a decoding request reads (Chapters 5 and 10). *Debts paid*: Chapter 1's, that a generated token's wait on memory would be made a computable bound (Proposition 2.7). *The audio chapter*: 4,428 spoken words. *The Bench*: lab 2a (roofs by hand; a pencil lab, run — every computed figure above is from its output) and lab 2b (both numbers, measured; a device lab, authored and unverified — Exhibit 2.7 awaits it).

### 2.6 Problems

#### Tier I

> **Problem 2.1 (The maker's own example).** NVIDIA's guide gives an older card "a peak math rate of 125 FP16 Tensor TFLOPS, an off-chip memory bandwidth of approx. 900 GB/s, and an on-chip L2 bandwidth of 3.1 TB/s". Compute the two ridge points and confirm the guide's "between 40 and 139". Which of the two corresponds to the $\beta$ of this chapter, and for what kind of kernel would the other be the right one?

> **Problem 2.2 (Leaving the slope).** A kernel reads one single-precision number per element, evaluates a polynomial of degree $k$ at it by Horner's rule — $k$ multiplications and $k$ additions — and writes one single-precision result. State its bill and its intensity. On the H100, using the single-precision row of Exhibit 2.1, at what degree does it cease to be memory bound?

> **Problem 2.3 (A more realistic update).** An optimizer's update of the Adam kind, in single precision, reads for each weight the weight, its gradient and two running averages, performs some twelve operations, and writes back the weight and both averages. (a) State its bill and intensity. (b) What rate of arithmetic does the H100's roof allow it, and what is the least time one update of a billion weights can take? (c) By what factor is that time shorter on the H200?

#### Tier II

> **Problem 2.4 (When a layer reaches the ridge).** For the layer of Proposition 2.6: (a) find the number of tokens $T_{\rho}$ at which $I(T) = \rho$; (b) show that if $d \le 2\rho$ the layer is memory bound for every $T$; (c) evaluate $T_{\rho}$ for $d = 4096$ on both cards, and the least width for which (b) does not apply on the H100, with the halved figure throughout.

> **Problem 2.5 (Sabotage: the memo).** A memorandum recommends replacing H100 cards with H200 cards for a training workload. Its argument: "Memory bandwidth rises from 3.35 to 4.8 TB/s, a factor of 1.43. Our profile shows the cards' arithmetic units idle much of the time, so we are memory bound, and training will run 43% faster." The profile also shows that $95\%$ of a step's time is spent in the layers' multiplications, forward and backward, at tens of thousands of tokens a step, and $5\%$ in the optimizer's update. (a) Find the fault in the argument, using Exhibit 2.5. (b) Under the roofline's model, bound the speed-up the replacement can give. (c) Name a workload for which the memorandum's figure would be attainable.

#### Tier III

> **Problem 2.6 (Two memories, two roofs ($\ast$)).** Suppose a machine has, besides device memory with bandwidth $\beta$, a nearer store with a greater bandwidth $\beta' > \beta$ and a small capacity, and that a kernel's traffic can be arranged so that a fraction $f$ of its bytes are served from the nearer store. Write the kernel's time bound in the manner of Proposition 2.4, define an effective bandwidth, and say how the roof and the ridge point move as $f$ goes from 0 to 1. Relate the two ends to Problem 2.1 and to the two bills of Box 2.3.

### 2.7 Hints

> **Hint (Problem 2.1).** Mind the prefixes: one of the bandwidths is in gigabytes and the other in terabytes.

> **Hint (Problem 2.2).** Only the read and the write move bytes; the polynomial is evaluated in registers.

> **Hint (Problem 2.3).** Count reads and writes separately. The least time is the traffic divided by the bandwidth.

> **Hint (Problem 2.4).** Set $I(T)$ equal to $\rho$, and ask when a solution exists.

> **Hint (Problem 2.5).** Idle arithmetic units show that something is waiting; they do not show which stage. Treat the two stages of the step separately, as Amdahl would.

> **Hint (Problem 2.6).** The bytes from each store take their own time, and the two times add.

### 2.8 Solutions

> **Solution (Problem 2.1).** $125 \times 10^{12} / (900 \times 10^{9}) = 138.9$ and $125 \times 10^{12} / (3.1 \times 10^{12}) = 40.3$ operations per byte: the guide's "between 40 and 139". The first uses the bandwidth of the card's main memory and is the $\rho$ of this chapter. The second is the right ridge point for a kernel whose operands are served from the on-chip cache — a roofline drawn with the nearer memory, as the paper allows — and it is lower: against a faster memory, fewer operations per byte suffice to keep the arithmetic busy.

> **Solution (Problem 2.2).** $W = 2k$ and $Q = 8$ per element, so $I = k/4$. With $\pi = 67$ teraFLOPS and $\beta = 3.35$ TB/s the ridge point is $20$, and $k/4 \ge 20$ first at $k = 80$. Below degree 80 the kernel is memory bound and its time does not depend on $k$; above, its time grows in proportion to $k$. This is the kernel of lab 2b, whose measured knee may be expected to come earlier: its loop also counts and branches, work the bill does not include.

> **Solution (Problem 2.3).** (a) Four numbers read and three written, 28 bytes; 12 operations; $I = 12/28 = 0.429$. Memory bound on either reading of the roof: by a factor of 47 against the single-precision ridge point of 20, and of 689 against the tensor cores' 295. (b) $\beta I = 3.35 \times 12/28 = 1.436$ teraFLOPS. A billion weights are 28 GB of traffic, which at 3.35 TB/s takes at least $8.36$ ms. (c) On the H200 the same traffic takes at least $5.83$ ms: shorter by the ratio of the bandwidths, $1.433$, the kernel being under the slope on both.

> **Solution (Problem 2.4).** (a) $Td/(d+2T) = \rho$ gives $Td = \rho d + 2\rho T$, so
>
> $$T_{\rho} = \frac{\rho d}{d - 2\rho} .$$
>
> (b) By Proposition 2.6, $I(T) < d/2$ for every $T$; if $d \le 2\rho$ then $I(T) < \rho$ always, and the layer never leaves the slope. (Equivalently, $T_{\rho}$ has no positive value.) A narrow layer is memory bound at any batch. (c) With $d = 4096$: $T_{\rho} = 345.2$ on the H100 ($\rho = 295.4$) and $229.2$ on the H200 ($\rho = 206.1$). On the H100 the condition $d > 2\rho$ requires a width above $590.7$.

> **Solution (Problem 2.5).** (a) The memorandum infers from idle arithmetic units that the whole step is memory bound. Exhibit 2.5 places a layer's multiplication at tens of thousands of tokens at $I \approx 2000$, far to the right of both ridge points: compute bound, and allowed the same $989.5$ teraFLOPS by either roof. Only the optimizer's update is under the slope. (Idle units during the multiplications would mean those kernels lie beneath the roof for some reason the roof does not show; faster memory is not thereby indicated.) (b) Normalise the step's time to 1. At best the memory-bound $5\%$ shrinks by the ratio of the bandwidths and the compute-bound $95\%$ does not shrink: the new time is at least $0.95 + 0.05/1.4328 = 0.9849$, a speed-up of at most $1.0153$. The replacement can buy about one and a half percent, not forty-three. This is Amdahl's law with the roofline saying which part is which. (c) Decoding at a batch below the later card's ridge point — 64 requests, say — is memory bound on both cards, and there the factor $1.433$ is attainable in full.

### 2.9 The Reading

Each entry was read at the page; the entry says in what.

- S. Williams, A. Waterman and D. Patterson, ["Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures"](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.html), Technical Report EECS-2008-134 of the University of California at Berkeley, 17 October 2008; published in *Communications of the ACM* 52(4), April 2009. Read whole in the authors' manuscript, which is what the quotations here are from; the typeset article was not available to be read. Sections 3 and 4 are the model and suffice; the appendix on measuring bandwidth repays a second visit before lab 2b.
- NVIDIA, [*GPU Performance Background User's Guide*](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/index.html); read its section "Understanding Performance". This is the maker's own account of the same argument, worked for one card, and its names for things are math limited, memory limited, arithmetic intensity, and the ops:byte ratio.
- NVIDIA, the [H100](https://www.nvidia.com/en-us/data-center/h100/) and [H200](https://www.nvidia.com/en-us/data-center/h200/) product pages and the H200 data sheet (November 2024). Read the footnotes first.
- J. D. McCalpin, ["STREAM: Sustainable Memory Bandwidth in High Performance Computers"](https://www.cs.virginia.edu/stream/ref.html), the benchmark's reference page. The remark quoted in Part One is in its opening paragraphs.
