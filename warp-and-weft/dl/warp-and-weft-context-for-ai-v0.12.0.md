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

*This companion holds 12 spoken episodes and 11 Desk Volume
chapters, generated from the course's episode scripts and LaTeX source by*
`build_companion.py`.


## Contents

**Part One — The Spoken Episodes**

- Episode 1 — Chapter One — Two Kinds of Machine
- Episode 2 — Chapter Two — The Roof
- Episode 3 — Chapter Three — Threads, Blocks and Warps
- Episode 4 — Chapter Four — The Launch
- Episode 5 — Chapter Five — Where the Bytes Live
- Episode 6 — Chapter Six — Things That Are Not Multiplication
- Episode 7 — Chapter Seven — The Solved Problem
- Episode 8 — Chapter Eight, the first part — Attention as a Kernel
- Episode 9 — Chapter Eight, the second part — Attention as a Kernel
- Episode 10 — Chapter Nine — The Step Run Backwards
- Episode 11 — Chapter Ten — One Query, Many Contexts
- Episode 12 — Chapter Eleven — Sixteen, Eight, Four

**Part Two — The Desk Volume**

- Chapter 1. Two Kinds of Machine
- Chapter 2. The Roof
- Chapter 3. Threads, Blocks and Warps
- Chapter 4. The Launch
- Chapter 5. Where the Bytes Live
- Chapter 6. Things That Are Not Multiplication
- Chapter 7. The Solved Problem
- Chapter 8. Attention as a Kernel
- Chapter 9. The Step Run Backwards
- Chapter 10. One Query, Many Contexts
- Chapter 11. Sixteen, Eight, Four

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

## Episode 3 — Chapter Three — Threads, Blocks and Warps

*Warp and Weft — An Audio Course in GPU Programming*

### A Million Threads

Good day, sir.

NVIDIA's programming guide contains a sentence that anyone who has administered a Linux machine ought to find alarming. "When an application launches a kernel," it says, "it does so with many threads, often millions of threads."

Millions. On the host, sir, a thread is a considerable thing. It has a stack of its own, the operating system keeps a record of it, and to take one thread off a processor and put another on is a small ceremony. NVIDIA's guide to best practices makes the comparison itself. A server with two processors of thirty-two cores, it observes, can run only sixty-four threads at once, or some small multiple of that. Threads on a central processor, it says, "are generally heavyweight entities", and switching between them is "slow and expensive". And then: "By comparison, threads on GPUs are extremely lightweight."

That is the claim, and today we find out what stands behind it. How can a machine be handed a million threads and not collapse under the bookkeeping? The answer is that it never treats them as a million individuals. It organises them, three levels deep, and each level is there for a reason. The programmer arranges threads into *blocks*, and blocks into a *grid*. The hardware takes each block and cuts it into *warps*. Grid, block, warp. By the end of this chapter you will know what each is for, what each costs, and what happens when thirty-two threads that are obliged to march together would rather not.

One word before we begin, on how I shall say things. This chapter settles the spoken names for the rest of the course, and where the page spells something that the voice cannot manage, I shall say so once and then keep to the spoken form.

### Part One — The Grid and the Block

Let us begin with what the programmer sees, which is two levels of organisation, and with the question of why there are two and not one.

When you launch a kernel, you do not simply say *a million threads*. You say how many threads shall be in a group, and how many groups there shall be. The group is called a **thread block**, or simply a block. And the whole collection of blocks is called the **grid**. The guide's summary is brief: the threads "are organized into blocks", "thread blocks are organized into a grid", and all the blocks of a grid are the same size. The numbers you give at the launch, first among them so many blocks, of so many threads each, have a name too. They are the **execution configuration**.

Now why two levels? Why not a million threads in one long row?

Because of a bargain, sir, and it is the most important design decision in the whole model, so let me lay out both sides of it.

On one side: threads sometimes need to work together. Not in the kernel we wrote two chapters ago, where each thread minded its own element and spoke to nobody. But in many kernels, threads must share partial results, and wait for one another at agreed points. That is cooperation, and cooperation needs two things: a memory the cooperating threads can all reach quickly, and a way of making them all pause at the same line. The model provides both, and we shall use them in later chapters.

On the other side: cooperation is expensive to provide across a whole machine. A memory that a million threads can all reach quickly does not exist. A pause that a million threads must all observe would stop the entire device.

So the model draws a line. *Within a block, threads may cooperate. Between blocks, they may not.* The guide states the second half as a requirement, and I shall give it to you exactly: "Thread blocks are required to execute independently. It must be possible to execute blocks in any order, in parallel or in series."

Everything follows from that line. Since the threads of a block may cooperate, they must be near one another, physically, on the same piece of hardware, and that is why a block has a maximum size. The guide gives the reason in one sentence, which uses a term we shall come to in a moment: "all threads of a block are expected to reside on the same streaming multiprocessor core and must share the limited memory resources of that core." On current devices the limit is one thousand and twenty-four threads to a block.

And since blocks may not cooperate, the machine is free to do as it likes with them. It may run them in any order. It may run four at once or four hundred at once. A device with more hardware simply runs more blocks at a time, and your program neither knows nor cares. That is how one kernel runs unaltered on a small card and a large one.

Within a block, cooperation, and so a limit of size. Between blocks, independence, and so no limit worth the name. Hold that, sir, because the hardware is built along exactly the same line.

Now, how does a thread find its work? In the first chapter I told you each thread is told its number. That was a simplification, and here is the truth: each thread is told where it stands in its block, where its block stands in the grid, and how large a block is, and works out its number from those.

There are four pieces of information that every thread can ask for, and here I must settle how to say them. On the page they are spelled as single words with the letters run together: thread I D X, block I D X, block dim, grid dim. I shall say them as what they abbreviate, and I shall say them the same way for the rest of the course.

The **thread index**: where this thread stands within its own block.

The **block index**: where this thread's block stands within the grid.

The **block dimensions**: how large a block is. The same for every thread.

The **grid dimensions**: how many blocks there are. Also the same for every thread.

Two of these differ from thread to thread, the thread index and the block index, and two are the same for all. And from them the thread computes its place in the whole launch, by the one line of arithmetic that appears in nearly every kernel ever written. Take the block index. Multiply it by the size of a block. Add the thread index. A thread that is number one hundred and eighty-eight in block number two, with blocks of two hundred and fifty-six, stands at two times two hundred and fifty-six, plus one hundred and eighty-eight: seven hundred. That is the thread we followed in the first chapter. Now you know how it knew.

One refinement, and then the hierarchy is complete. Each of these four is not one number but three: an X part, a Y part and a Z part. A block may be a row of threads, or a rectangle of them, or a box; and the grid likewise may be a row, a rectangle or a box of blocks. So if your data is an image, or a matrix, you may launch a rectangular grid of rectangular blocks, and each thread finds its column from the X parts and its row from the Y parts, by the same line of arithmetic done twice. The guide is careful to say what this is worth: it "is for convenience only and does not affect performance." Underneath, the threads of a block are simply numbered in order, the X index running fastest: across the first row, then across the second, and so on. The guide calls that single number the thread I D, which is not the same thing as the thread index, and we shall want it presently.

And one housekeeping matter, which you met in the first chapter in a single sentence. A grid is a whole number of blocks. If you have a million elements and blocks of two hundred and fifty-six, you must launch three thousand nine hundred and seven blocks, which is a hundred and ninety-two threads too many. Those surplus threads compute a place that lies beyond the end of the data, and every kernel begins by checking for that and doing nothing. The guide remarks that such idle threads cost little. A whole block of idle threads, it says, should be avoided.

### Part Two — The Streaming Multiprocessor

Now the hardware, and you will see the same line drawn in silicon.

The guide describes the device in a sentence: "The NVIDIA GPU architecture is built around a scalable array of multithreaded Streaming Multiprocessors." The **streaming multiprocessor** is the unit the whole device is made of. The page abbreviates it SM, the two letters, and I shall say multiprocessor when the full name grows tiresome. A device is some number of these, all alike, side by side; a larger device has more of them.

What is in one? The guide lists it, generation by generation. NVIDIA gives each generation of device a version number, which it calls the **compute capability**, and for the compute capability to which the H one hundred belongs, one multiprocessor contains a hundred and twenty-eight units for single-precision arithmetic, sixty-four for double precision, sixty-four for integers, four tensor cores, sixteen units for the special functions, and four warp schedulers, of which more shortly. Beside those it has its registers, sixty-five thousand five hundred and thirty-six of them, each of thirty-two bits, known together as the **register file**; and a modest data cache, part of which serves as the small fast memory that the threads of a block may share.

Notice what kind of thing that is, sir. It is a great deal of arithmetic, and a pool of registers, and a little cache, and very little else. It is the second machine of our first chapter, in a single cell. And the guide confirms the other half of that picture in a sentence I should like you to have: unlike the cores of a central processor, the multiprocessor's instructions "are issued in order and there is no branch prediction or speculative execution." All the machinery we named in the first chapter, the guessing and the running ahead, is simply absent. A thread on this machine does one thing and then the next.

Now, how do blocks and multiprocessors meet? Here is the guide, and it is worth hearing whole. "When a CUDA program on the host CPU invokes a kernel grid, the blocks of the grid are enumerated and distributed to multiprocessors with available execution capacity. The threads of a thread block execute concurrently on one multiprocessor, and multiple thread blocks can execute concurrently on one multiprocessor. As thread blocks terminate, new blocks are launched on the vacated multiprocessors."

Let me walk that, because it disposes of the alarm with which we began.

The cast. A launch of a million threads, in three thousand nine hundred and seven blocks. A device of some number of multiprocessors. And a scheduler for the whole device, which deals out blocks, and which is not to be confused with the warp schedulers inside each multiprocessor.

The scheduler takes the first block and gives it to a multiprocessor. That block will, in all but unusual cases, live its whole life there: all its threads run on that one multiprocessor, which is exactly what allows them to cooperate. It takes the second block and gives it to another multiprocessor, or to the same one if there is room. A multiprocessor may hold several blocks at once.

It goes on dealing until every multiprocessor is full. *Full* has a precise meaning, to which we shall come: a multiprocessor can hold only so many threads at a time. The threads it holds are called its **resident** threads, and NVIDIA's guide to best practices puts their number, for modern devices, at up to two thousand and forty-eight. The figure differs from one compute capability to another, and the guide tabulates it.

And then the scheduler stops, with most of the three thousand nine hundred blocks not yet begun. They are not running. They are not even waiting on the multiprocessors. They are simply a count of work not yet handed out.

When a block finishes, its multiprocessor has room again, and the scheduler hands it the next block. And so on until the grid is exhausted.

So the million threads never exist at once, sir. What exists at any moment is, on each multiprocessor, at most a couple of thousand threads; the best-practices guide works the example of a device with eighty multiprocessors and arrives at something over a hundred and sixty thousand threads active together. The rest of the million are an intention. That, on my reading, is the first reason a device thread is light: most of them, at any instant, have not started.

The second reason is what happens to the threads that *have* started, and it is the mechanism behind something I asserted in the first chapter without explaining. I said that this machine, having declined to build great caches, deals with slow memory by running some other thread while one waits. Here is how.

On the host, to switch from one thread to another, the processor must save the first thread's registers somewhere and load the second's. That is the expensive ceremony. On a multiprocessor there is no ceremony, because nothing is saved and nothing is loaded. Every thread that is resident on the multiprocessor has its own registers, in that register file of sixty-five thousand, for as long as it lives. The guide says so directly: the state of each warp "is maintained on-chip during the entire lifetime of the warp. Therefore, switching from one execution context to another has no cost."

No cost. And so the multiprocessor switches constantly. That is the work of the **warp schedulers**, of which there are four. The guide's phrase is that "at every instruction issue time, a warp scheduler selects a warp that has threads ready to execute". Every time there is an instruction to issue, each scheduler picks whoever is ready. A thread whose bytes have not arrived is simply not picked, and loses nothing by it, and nobody else loses anything either. The guide calls this **hardware multithreading**.

And it gives the numbers that make it matter, for an older generation than the H one hundred's, the one called Volta. The guide's word for such a wait is a *latency*. After an ordinary arithmetic instruction, a thread there must wait typically four clock cycles before it can use the result. But if what it needs is in the device's main memory, the guide says, "the latency is much higher: typically hundreds of clock cycles." Hundreds of cycles in which that thread can do nothing. A latency machine would have built great caches to avoid that wait. This machine fills the wait with other threads' instructions, and the wait is said to be hidden; the guide's phrase for the practice is latency hiding.

But observe the condition, sir, for the rest of the chapter turns on it. The wait is hidden only if there are other threads ready. A multiprocessor with too few threads resident has nobody to turn to, and its arithmetic stands idle. How many threads are resident is therefore not a detail. It has a name, and it is the last thing we shall do today.

### Part Three — The Warp

I have been saying that the multiprocessor picks a *thread*. It does not, and I have been careful, where I quoted the guide, to let it say *warp*. Here is the third level, and it is the hardware's own.

The programmer makes blocks. The multiprocessor, on receiving a block, cuts it into groups of thirty-two threads, and each group is a *warp*. You met the word in the first chapter, and its origin at the loom. Now its definition, very nearly in the guide's words: the multiprocessor "creates, manages, schedules, and executes threads" in groups of thirty-two parallel threads called warps.

The cutting is entirely mechanical. The guide says that each warp "contains threads of consecutive, increasing thread IDs", the first warp beginning with thread zero. So in a block of two hundred and fifty-six threads, threads zero to thirty-one are the first warp, thirty-two to sixty-three the second, and so on: eight warps. The numbers meant are those thread I Ds, counted along the rows; so in a block of sixteen threads by sixteen, the first two rows are the first warp, the next two rows the second. Each thread has a fixed place in its warp, one of thirty-two, and the current guide has a name for the place: a **warp lane**. Lanes zero to thirty-one.

And now the rule that gives the chapter its subject. A warp does not run its thirty-two threads as thirty-two separate programs. The guide: "A warp executes one common instruction at a time." One instruction is fetched, and all thirty-two lanes perform it together, each on its own data. Thirty-two additions, in thirty-two lanes, at one stroke, from one instruction. That is the loom, sir: the whole rank of the warp lifted in a single motion.

The designers' name for this, which I gave you in the first chapter, is **single-instruction, multiple-thread**. The trade writes it by its four initials, SIMT, and you will meet it everywhere in the manuals. I shall generally say it in full.

Why build it so? The guide does not argue the economics, so this much is my own gloss, though it follows from what we have seen. The costly part of a processor is not its arithmetic but the machinery that decides what the arithmetic shall do: fetching an instruction, decoding it, keeping track of where the program is. In a warp, that machinery is provided once and serves thirty-two lanes. It is the bargain of the first chapter carried to its conclusion: spend on arithmetic, and share everything else among as many threads as will hold still for it.

*As will hold still for it.* There is the difficulty. For each of those thirty-two threads is, to the programmer, a free agent. You wrote the kernel as code for one thread. That thread may test its own data and go one way while its neighbour goes another. And the guide insists that this freedom is real: the threads of a warp "start together at the same program address, but they have their own instruction address counter and register state and are therefore free to branch and execute independently."

So we have a contradiction to resolve. Thirty-two threads that must perform one common instruction at a time. And thirty-two threads that are each free to go their own way. Both are true. How they are reconciled is the next part, and it is not free.

Before that, let me set this beside something you know. You have met vector instructions on the host: one instruction that adds eight numbers to eight numbers. That is called single instruction, multiple data, written SIMD, and the resemblance is plain. The guide draws the distinction carefully, and it is worth having. With vector instructions the programmer, or the compiler, must know the width of the vector and arrange the data to fit it. With a warp, you write code for one ordinary thread and never mention the number thirty-two at all. In the guide's words, such instructions "specify the execution and branching behavior of a single thread."

And from that comes the most useful sentence in the whole section. "For the purposes of correctness, the programmer can essentially ignore the SIMT behavior; however, substantial performance improvements can be realized by taking care that the code seldom requires threads in a warp to diverge."

For correctness, ignore the warp. For speed, never forget it. The guide offers a comparison from the host that you will recognise at once: it is like the cache line. You may write correct code without ever thinking of cache lines, and you cannot write fast code without them.

One small consequence before we go on. Since a block is cut into warps of thirty-two, a block whose size is not a multiple of thirty-two leaves a warp partly empty. A block of a hundred threads makes four warps, and the fourth has only four threads in it: twenty-eight lanes that will carry nothing for the whole of the kernel. The first rule of choosing a block's size, in the guide to best practices, is therefore: make it a multiple of thirty-two. It gives two reasons, of which the second, something called coalescing, must wait for the fifth chapter. Our own kernels have used two hundred and fifty-six, which the guide calls "quite often a good value to start with".

### Part Four — When Threads Disagree

Now the reconciliation. Thirty-two threads, one instruction at a time, and a branch in the code at which some wish to go one way and some the other. This is called **divergence**, and I shall walk it slowly, because once you have seen it happen you will see it in every kernel you read.

The cast, before anything moves. One warp: thirty-two threads, in lanes zero to thirty-one. A kernel that contains a branch: a fork in the road, if you like. At the branch each thread examines its own data, and takes either the first path or the second. Each path is some stretch of instructions; then the two paths rejoin, and the kernel continues.

To make it concrete: suppose each thread is attending to one position in a batch of sequences, in training or in inference alike. Some positions hold real tokens and need the work done. Some hold padding, put there to make the sequences the same length, and need something else: a different, shorter treatment. Suppose that in our warp, lanes zero to nineteen hold real tokens, and lanes twenty to thirty-one hold padding. Twenty and twelve.

It moves.

All thirty-two threads arrive at the branch together, and all thirty-two perform the test together. That is one common instruction, and no difficulty arises. Twenty find that they want the first path. Twelve find that they want the second.

Now the warp must issue its next instruction, and there is no single next instruction, for twenty threads want one and twelve want another. It cannot issue both. So it chooses. It takes the first path.

It issues the instructions of the first path, one after another. The twenty threads in lanes zero to nineteen perform them. The twelve threads in lanes twenty to thirty-one do nothing. The guide's word for their condition is that they are **masked off**. They are not paused in favour of some other work. They occupy their lanes, the arithmetic in those lanes stands idle, and they wait.

The first path ends. Now the warp goes back and takes the second path. It issues those instructions, one after another. The twelve threads perform them. And now it is the twenty who are masked off, occupying their lanes and waiting.

The second path ends. The paths rejoin, all thirty-two threads are once more at the same place, and the warp, in the model at least, proceeds as one.

That is the whole mechanism, and the guide states it in a sentence: "If threads of a warp diverge via a data-dependent conditional branch, the warp executes each branch path taken, disabling threads that are not on that path."

Now count the cost, sir, because it is not what intuition expects. How long did the warp take to get through the branch? It took the time of the first path *plus* the time of the second. Not the longer of the two. The sum. Every thread in that warp waited through a path it did not take.

And notice what did *not* matter. It did not matter that the split was twenty and twelve. Had it been thirty-one and one, the warp would still have run the first path, and then the second path for the benefit of a single thread, with thirty-one lanes idle throughout. One dissenter makes the whole warp wait. The cost of a path is paid by the warp if *any* of its threads takes it. And had the branch thirty-two ways out, with each thread taking a different one, the warp would run thirty-two paths, one after another, for one thread apiece.

So here is the rule in a form you can carry. *A warp pays for every path that any one of its threads takes.* A warp whose threads all agree pays for one path. A warp with a single dissenter pays for two.

And now the consequence that makes this a matter of programming and not merely of regret. The guide: "Branch divergence occurs only within a warp; different warps execute independently". Divergence is not a property of your data. It is a property of how your data is *arranged* among the warps.

Take a batch in which exactly half the positions are real tokens and half are padding. Arrange it one way: the real ones first, then the padding. Then every warp, but perhaps one at the boundary, is of one mind. The warps of real tokens take the first path only; the warps of padding take the second path only. No warp pays twice.

Arrange the same data another way: real, padding, real, padding, alternating. Now every single warp contains both, and every single warp runs the first path and then the second. Then the branch takes twice as long, whatever the two paths cost; and where the branch is most of the kernel, so does the kernel. The same threads, the same work, the same data. Twice the time. And what changed, once again, was where things were.

That is not a figure I have measured, sir; it is what the mechanism implies, and the desk derives it. It is a model of instructions issued, and it leaves things out: a path that is waiting on memory, for one, is not delayed by idle lanes in the same way, since idle lanes ask for no bytes. At the bench there is a lab that takes two sets of flags, arranges the one three ways and the other two, and times them; it will tell you how near to twice your own card comes.

Three qualifications, each of which you will need.

First: not every branch diverges. If the paths are very short, a few instructions each, the compiler may not branch at all. It issues the instructions of both paths to every thread, and attaches to each a condition, so that a thread performs only the ones that are its own. This is called **predication**, from predicate, and it is not to be confused with the prediction of branches, which this machine does not do. The guide to best practices says that for branches of just a few instructions divergence "generally results in marginal performance losses". So a small conditional, the choosing of one number or another, is nothing to fear. It is a branch with real work down each path that costs.

Second: a loop is a branch too. If each thread runs a loop, and the threads of a warp need different numbers of turns, then the threads that finish early are masked off while the others go round again. A warp runs for as long as its longest-running thread. Think of a batch of sequences of very different lengths, one thread to a sequence, whether they are examples in a training batch or requests at inference: thirty-one short ones wait for the one long one. We shall meet that again when we come to decoding for many contexts of many lengths, and it is one reason that the arrangement of a batch is never an indifferent matter.

Third, and this is about the hardware's history. On devices from the generation called Volta onward, the guide describes something named **independent thread scheduling**. Each thread keeps its own record of where it is in the program, and the hardware may regroup the threads of a warp as it sees fit.

You should know the term, and two things about it. One: it does not, so far as I read the guide, abolish the cost. An instruction is still issued to a group of threads that agree, and threads who disagree still take turns. Two: on such devices a warp is not obliged to come together again the moment the paths rejoin, as it did in my walk; the guide to best practices says it may remain divided for a while. So my rule is a floor on those devices, and not the whole bill.

And the current guide adds a caution: to exploit knowledge of how warps are really carried out by the hardware, it says, "is discouraged". Write for the model.

For correctness, ignore the warp. For speed, never forget it.

### Part Five — Occupancy

One thing remains, and it is the condition I left hanging in the second part. The multiprocessor hides the wait for memory by turning to another warp. That works only if another warp is there. How well supplied a multiprocessor is with warps is called its **occupancy**.

The definition is NVIDIA's, from its guide to best practices: "Occupancy is the ratio of the number of active warps per multiprocessor to the maximum number of possible active warps." A multiprocessor that could hold sixty-four warps and holds forty-eight has an occupancy of three quarters.

And the same guide says why it matters, in a sentence that ties this chapter to the first: "executing other warps when one warp is paused or stalled is the only way to hide latencies and keep the hardware busy." The only way, sir. There is no great cache to fall back on. Either another warp is resident and ready, or the arithmetic waits.

So what decides how many warps a multiprocessor holds? Four budgets: threads, blocks, registers, and shared memory. A block must fit within all four before it is admitted. I shall take them one at a time.

The first budget is threads. A multiprocessor has a maximum number of resident threads: in the example the current guide works, which I shall borrow, two thousand and forty-eight, which is sixty-four warps. Launch a kernel with blocks of seven hundred and sixty-eight threads, which is twenty-four warps to a block. Two such blocks are forty-eight warps, and fit. A third would make seventy-two, and does not. So two blocks are resident, and the occupancy is forty-eight warps of a possible sixty-four: three quarters. A quarter of the multiprocessor's capacity for warps is unused, not because anything is scarce but because blocks come only in whole numbers.

The second budget is blocks. A multiprocessor will hold at most so many blocks at a time, whatever their size: in the guide's example, thirty-two. So launch the same kernel with tiny blocks of thirty-two threads, one warp each. Thirty-two blocks are admitted, and no more. That is thirty-two warps where sixty-four would fit, and the occupancy is one half. Blocks too large waste capacity at the edges; blocks too small exhaust the allowance of blocks. The advice of the guide to best practices is a middle course: from one hundred and twenty-eight threads to a block, up to two hundred and fifty-six, as a place to begin.

The third budget is registers, and it is the one the programmer does not directly control. Recall the file of registers: sixty-five thousand five hundred and thirty-six to a multiprocessor. Every resident thread must be given its own, for as long as it lives; that was the price of switching at no cost. How many a thread needs depends on the kernel: the compiler decides it, according to how many values the thread must keep in hand at once.

Do the division. Sixty-five thousand five hundred and thirty-six registers, among two thousand and forty-eight threads, is thirty-two registers apiece. So a kernel that needs no more than thirty-two registers to a thread can fill the multiprocessor. A kernel that needs sixty-four can fill only half of it, for the registers run out when half the threads have been given theirs. The best-practices guide draws the same conclusion: for full occupancy, on such a device, each thread can use at most thirty-two registers.

There is the trade, sir, and it is a real one. A more elaborate kernel keeps more values in hand, wants more registers to a thread, and so admits fewer threads to the multiprocessor. Richness in each thread is paid for in the number of threads.

The fourth budget is the small fast memory that the threads of a block share. Each block takes its portion, and when the portions are gone no further block is admitted. We have not used that memory yet, so I name the budget now and shall price it when we do.

Four budgets: threads, blocks, registers, shared memory. A block is admitted only while all four have room, and the occupancy is whatever results.

Now a caution, because occupancy is a figure that people chase, and the guide to best practices warns against chasing it. "Higher occupancy does not always equate to higher performance", it says; there is a point beyond which more warps buy nothing. And then the other half: "low occupancy always interferes with the ability to hide memory latency".

Set that beside the roof of our last chapter and you will see at once which kernels care. A kernel that is compute bound, with its bytes close at hand, waits only those few cycles between arithmetic instructions. The older guide does the reckoning for that Volta generation: four schedulers, each wanting an instruction to issue in each of four cycles, are satisfied by sixteen warps. But a kernel that is memory bound is, by definition, a kernel that waits for memory, for hundreds of cycles at a time. That is the kernel that needs a multiprocessor full of other warps to turn to. Under the slope of the roof, occupancy is what keeps the memory busy.

And there, sir, is the chapter's argument in one line, joined to the course's. The warp exists so that control may be shared; the many resident warps exist so that the wait for bytes may be hidden. Both are arrangements for a machine in which arithmetic is plentiful and everything else is not.

A last word, on something new. The current edition of NVIDIA's guide describes, beside everything I have told you today, a second way of writing kernels, which it calls the *tile* programming model. In it the programmer does not write code for one thread at all. One writes for a whole block, in terms of operations on collections of data that the guide calls tiles, and the compiler decides how many threads there shall be and what each shall do. The guide notes the consequence that concerns us: in such a kernel, it says, "there is no concept of warp divergence." It does not replace what we have learned; the guide is plain that both ways of writing rest on the same multiprocessors, blocks and grids. When we come to ask who writes kernels nowadays, we shall take it up.

### The Bill

The account, sir.

A launch is organised three levels deep. The programmer gives the execution configuration: a grid of thread blocks, all of one size, each of at most one thousand and twenty-four threads. Within a block, threads may cooperate, and so a whole block lives on one streaming multiprocessor. Between blocks they may not, and so blocks may be run in any order, on any multiprocessor, as room allows. Every thread finds its place from four things it is told: the thread index, the block index, the block dimensions and the grid dimensions. Block index times the size of a block, plus thread index.

The device is an array of streaming multiprocessors, each a great deal of arithmetic and a file of sixty-five thousand registers. Blocks are dealt out to multiprocessors until each is full, and the rest wait their turn; so the million threads of a launch are never alive at once. Those that are alive keep their registers for life, so that to switch from one to another costs nothing, and the multiprocessor switches at every instruction to whoever is ready. That is hardware multithreading, and it is how the wait for memory is hidden.

The multiprocessor cuts each block into warps of thirty-two threads, in lanes zero to thirty-one, and a warp executes one common instruction at a time: single-instruction, multiple-thread. Its price is divergence. When the threads of a warp disagree at a branch, the warp runs each path in turn with the other threads masked off, and so a warp pays for every path that any one of its threads takes. One dissenter costs as much as sixteen. Divergence belongs to the arrangement of the data among warps, and a branch over data arranged so that warps agree can take half the time of the same branch over the same data arranged so that they do not.

And occupancy is the number of warps resident on a multiprocessor, as a fraction of the most it could hold. Four budgets limit it: threads, blocks, registers, and shared memory. On the devices we discussed, thirty-two registers to a thread fill a multiprocessor, and sixty-four fill half of it. Low occupancy hurts most where the wait is longest, which is under the slope of the roof.

In bytes and operations, today's bill is of a different kind from the last two. Nothing in this chapter moved a byte more or did an operation more. What it priced is idleness: lanes masked off while a warp runs somebody else's path; lanes empty in a warp that was never filled; a multiprocessor with nobody to turn to. On a machine of plentiful arithmetic, that is what there is to waste.

For correctness, ignore the warp. For speed, never forget it.

The reading. NVIDIA's programming guide, in its current edition, the sections on thread blocks and grids, on warps, and on the hardware model: now you will know every term in them. Its older edition, the chapter called "Hardware Implementation": three pages, denser and better, and the source of most of what I have quoted. And the guide to best practices, its chapter on execution configurations, for occupancy and for the rules of thumb about the size of a block.

At the desk you will find the hierarchy drawn, a kernel in two dimensions with its launch, a kernel with a branch and one of its warps traced through it, the cost of divergence derived, and occupancy worked through the maker's own examples, one of which the simple arithmetic gets wrong until a rule from the maker's own calculator is added, as the desk shows. At the bench there are two labs for the device. In the first, every thread writes down who it is, and the bookkeeping is checked. In the second, the same work is arranged among the warps in different ways, and timed under each.

Next time we turn round and look at the host. A kernel does not launch itself. Something on the host must start it, hand over its arguments, and at some point wait for it; and in a training loop or a serving engine that something is a program written in Python, of all things. How a slow language manages to drive a fast machine, and where it must stop and wait, is the fourth chapter.

Mind where the bytes are, sir.

*— End of Chapter Three.*

## Episode 4 — Chapter Four — The Launch

*Warp and Weft — An Audio Course in GPU Programming*

### Two Point Nine Microseconds

Good day, sir.

In two thousand and nineteen Alan Gray, writing on NVIDIA's pages for developers, published a small experiment that I should like you to keep in mind for the whole of this chapter. He took a kernel so slight that the device finished it in two point nine microseconds. A microsecond is a millionth of a second; the device was doing its part in under three of them.

Then he measured how long that kernel actually took, from the point of view of the program that used it: launch it, wait for it to finish, launch the next. And the answer was nine point six microseconds for each kernel. The kernel accounted for less than a third of the time. For the other two thirds the device was not running it; and what filled that time was the business of launching and of waiting, which is the subject of this chapter.

So he changed one thing. He stopped waiting after every kernel, and waited instead once for every twenty. The time for each kernel fell from nine point six microseconds to three point eight.

Then he changed a second thing, which is the subject of the fourth part of this chapter, and it fell to three point four.

Three figures, sir: nine point six, three point eight, three point four, against two point nine of real work. By the end of today you will be able to say what each of the three differences was made of, and how far to trust the saying. For we have spent three chapters on the device, and it is time to turn round. A kernel does not launch itself. Something on the host must start it, and hand it its arguments, and at some point wait for its results; and in a training loop, or in an engine that serves a model, that something is a program written in Python. How a slow language drives a fast machine, and exactly where it must stop and wait, is the fourth chapter.

### Part One — The Host Does Not Wait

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

### Part Two — Where the Host Must Wait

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

The people who build the serving engines have published what they found, and what they did. The authors of one, called vLLM, published a profile in two thousand and twenty-four in which scheduling — gathering the results of the last step, choosing the requests for the next, and preparing their inputs — took twenty-nine percent of the engine's whole running time. And of what happened after each token they wrote exactly what we have just walked: the engine "moved the model output from GPU to CPU, checked the stopping criteria to determine if the request had finished, and then executed the next step."

They report two remedies, and both are the principle of this chapter. For the scheduling, they had the host schedule once and the device run several steps on end, without waiting for the host between them; they call it multi-step scheduling. For the looking, they stopped examining each token before starting the next step: from that version the engine examined the output of one step *while the device was executing the following one*. The price is stated honestly: a request that has in fact finished is run for one step more than it needed, because nobody had yet looked. The gain is that the device is not kept waiting.

The authors of another engine, SGLang, describe the same idea from the other side: "we can overlap the CPU scheduling with the GPU computation", they write, and their scheduler "runs one batch ahead".

One batch ahead, sir. *So that is why a serving engine overlaps its scheduling with the previous step.* It is the host, having been dragged level by a wait it cannot remove, contriving to get ahead again.

Before we leave waits, one practical warning, which concerns anybody who has ever timed anything. If you start a clock, launch a kernel, and stop the clock, you have not timed the kernel. You have timed the writing down of it. The kernel may not have begun. PyTorch's notes say so in terms: measurements taken without synchronizing "are not accurate"; and CuPy's documentation calls it a common pitfall. To time work on the device you must synchronize before you stop the clock; and a wait, as we have seen, is itself something that changes what you are measuring. There is a finer instrument, the **event**: a marker placed in the stream like any other work, and complete when everything ahead of it is complete. The time between two of them can be asked for afterwards, and PyTorch's notes offer that as the alternative. Every lab at our bench synchronizes before it reads the clock, and now you know why.

### Part Three — What a Launch Costs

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

### Part Four — The Captured Graph

If the host writes down the same list of kernels on every step, with the same arguments, why write it down every time?

That is the whole idea of a **CUDA graph**. The guide describes it as "a series of operations, such as kernel launches, connected by dependencies, which is defined separately from its execution." Defined once; executed many times. And it gives the reason in a sentence that could stand as this chapter's text: for a kernel "with a short execution time, this overhead cost can be a significant fraction of the overall end-to-end execution time."

There are three stages, and the guide names them: definition, instantiation, execution. I shall walk them.

Definition. The easiest way to define a graph is to have a stream take down what you launch into it, and this is called **stream capture**. You tell a stream to begin capturing. Then you run your step exactly as you always do: the same Python, the same launches. But while the stream is capturing, nothing runs. The guide says that work launched into the stream "is not enqueued for execution. It is instead appended to an internal graph". The host goes through all its motions and the device does nothing; what is produced is a list of which kernels were launched, with which arguments, in what order. Then you tell the stream to stop capturing, and it hands you the graph. One stream may not be captured, and it is the default one, which our bench has used for everything until now; so here, for once, we make a stream of our own.

Instantiation. The captured graph is prepared for use. Everything that can be worked out in advance is worked out now, once, with the aim, as the guide has it, "of minimizing what needs to be done at launch."

Execution. From then on, a whole step's worth of kernels, however many there are, is put on the device with a single call from the host. PyTorch's notes describe what is skipped: a replay "skips all layers of argument setup and kernel dispatch", in Python, in the framework's compiled code and in the driver alike.

So the host's cost for a step falls from one launch for every kernel to one launch in all. That is what a captured graph saves. And I should like you to be exact about it, because the saving is often misdescribed. It saves *host* time. It does not make a single kernel run faster, or hardly: the framework's own account is that kernels in a replay run "slightly faster", "but eliding CPU overhead is the main benefit." A graph helps a program that is bound by the host. A program that is bound by the device, with large kernels and a full queue, gains next to nothing from it, because the host's cost was already hidden.

And look again at Gray's last figure. Waiting once in twenty, and launching each kernel: three point eight microseconds a kernel. Waiting once in twenty, and launching the twenty as one graph: three point four. A real gain, and a modest one; most of the fall from nine point six was got by ceasing to wait after every kernel, and not by the graph at all. It is easy to credit the graph with both.

And three point four is still not two point nine. What is the last half microsecond? Gray puts it down to "the necessary steps required to launch each graph". Half a microsecond a kernel is ten microseconds for every twenty, and on the same simple reading that is one launch of a graph and one return from a wait, shared among twenty kernels. So there are your three differences, sir. The first was waiting after every kernel. The second was a host that could not enqueue as fast as the device could run. The third is what remains when twenty launches have become one. I give you that as a reading and not as a finding: it is three unknown costs fitted to three figures, and a fit of that kind can never be wrong, which is exactly why it proves nothing. But it tells you where to look.

Now the price, for there is one, and you can deduce it from what a graph is. A graph is a recording. It replays the same kernels, with the same arguments. The framework's notes add the detail that pinches: for a pointer argument, one that says *where* some data lives, the same argument means the same place in memory. A replay reads its input from exactly where the input was when the recording was made, and writes its output exactly where it wrote before.

Three consequences.

First, to run the graph on new data you do not hand it new data. You copy the new data into the old place, replay, and read the result from the old place.

Second, the shapes must not change. A batch of a different size is a different list of kernels with different arguments, and the recording does not fit it. The engine SGLang, which uses graphs at decode, deals with this bluntly: it takes a list of batch sizes, and captures a graph for each of them in advance.

Third, and this one follows from the whole of our second part: there can be no wait in the middle. A recording cannot contain a decision by the host, because during the recording there was nothing to decide upon; nothing had run. The framework's list of what a captured step may not contain reads like our list of synchronizations in disguise. Nothing that brings a value back to the host. No branch in the Python that depends on what the device computed. No shapes that vary.

So a graph and a wait are opposites, sir. A wait is the host insisting on a say in what happens next. A graph is the host agreeing in advance to have no say at all until the recording has played. At least one serving engine, SGLang, uses them by default at decode, where the kernels are small and the batch is known; the framework offers them for training too, where one may capture a model's forward pass and its backward pass. In both, the step must be one that could have been written down beforehand, complete.

### Part Five — Feeding the Loop

There is a third way for the host to fall behind, and it has nothing to do with kernels. The device must be given something to compute *on*.

In inference the supply is requests, and we have seen how an engine keeps a batch ready. In training the supply is data, and it is prepared on the host: read from storage, decoded, cut and shuffled and assembled into batches. That is honest work, and for some kinds of data, images above all, a great deal of it. If the device finishes a step and the next batch is not ready, the device waits, and no cleverness about queues and graphs will help, because there is nothing to put in the queue.

PyTorch's tool for this is called the **data loader**, and its default behaviour is the instructive part. By default it prepares each batch in the same process that runs the training loop, at the moment the loop asks for it. The tuning guide spells out what follows: "the main training process has to wait for the data to be available to continue the execution." And while the host is preparing a batch, it is enqueuing nothing.

What that costs depends on whether the loop also waits for the device. Suppose it does: suppose it looks at its loss on every step. Then the round is: prepare a batch; launch a step; wait for it; prepare a batch. Nothing overlaps, the two times add, and you will see at once that this is the first arrangement of Gray's experiment over again, at a thousand times the scale.

Suppose it does not wait. Then the device runs one step while the host prepares the batch for the next, which is better. But the host is still one process, preparing one batch at a time; and if a batch takes it longer than a step takes the device, the device finishes, finds the queue empty, and idles until the batch is ready. The host is behind, and alone it cannot catch up.

So the remedy is the same remedy, get ahead, and here it means more hands. The data loader can be told to use a number of separate worker processes, which prepare batches *in advance*, several at a time, while the device is busy with earlier ones. They are separate processes and not threads, for a reason peculiar to Python that you know by the name of the global interpreter lock. With enough workers, a prepared batch is always waiting when the loop asks, and the device is not kept idle.

How many is enough? The arithmetic is a child's. If a batch takes forty milliseconds to prepare, and the device needs ten to consume one, then a single process, whether it is the loop itself or one worker, keeps the device busy a quarter of the time at best, and four workers keep it busy all the time. Fewer than four, and the loader sets the pace of the whole training run, however fast the card.

There is one last link in that chain, and I shall only name it today. A prepared batch is in the host's memory and must be copied to the device's. That copy, too, can be made without the host waiting, but only if the host's memory has been specially marked so that the operating system will not move it: such memory is called **pinned**, or page-locked. The framework's documentation says copies from it "are much faster", and the reason belongs to our next chapter, which is about memory, and where we shall see that the copy from an ordinary region is in fact two copies.

So there are three things the host must supply, sir, and it must supply each of them ahead of time. The kernels, written into the queue before the device is ready for them. The decisions, made a step in advance, or made beforehand once and for all in a recording. And the data, prepared by workers while the device is busy. Fail in any one, and all the arithmetic we priced in the second chapter sits waiting for a line of Python.

### The Bill

The account, sir.

A launch is asynchronous. The host does not run a kernel; it writes it into a stream, which is a queue of work performed in order, and returns at once. The device works through the queue in its own time. This is why a slow language can drive a fast machine: so long as the host writes faster than the device works, the host's slowness is hidden.

The host must stay ahead of the device, and there are three ways it falls behind.

It waits. To synchronize is to throw away the host's head start, and most synchronizations are hidden in innocent lines: printing a result, asking for its value, copying it back, branching on it. In a training loop one such line can idle the device for part of every step. In generating text a synchronization is built into every token; one serving engine gets round it by looking at a step's output while the device runs the next, and another by running its scheduler a batch ahead.

It is too slow at enqueuing. Each launch costs the host something of the order of microseconds, and a framework adds more. When kernels are small and many, as in decoding for a small batch, or training spread thin across many devices, the device finishes each before the next is written, and idles between them. The remedy is the CUDA graph: capture a step's launches once, and thereafter replay the whole of it with one call. It saves host time and nearly nothing else, and it requires a step with fixed shapes, fixed places in memory, and no waits.

And it fails to feed the loop. A data loader that prepares each batch only when asked can supply them no faster than one process can prepare them, and if the device is quicker than that, it idles; workers that prepare batches ahead of time, and enough of them, keep it fed.

In bytes and operations, today's bill is the strangest yet, for it is paid entirely on the wrong machine. Not one operation in this chapter was arithmetic on the device. Every cost was time on the host, during which the device's arithmetic, and its memory, and everything we priced in the last three chapters, stood unused. The measurement we began with says it exactly: two point nine microseconds of work, in nine point six of time.

The host must stay ahead of the device.

The reading. Alan Gray, "Getting Started with CUDA Graphs", on NVIDIA's developer pages, from two thousand and nineteen: short, with the experiment I have described and the code for it. NVIDIA's programming guide, the section on asynchronous execution in the current edition, or on asynchronous concurrent execution in the older, which is the better of the two on streams. PyTorch's note called "CUDA semantics", the parts on asynchronous execution and on graphs; its performance tuning guide, for the list of lines that synchronize; and the article on its own pages called "Accelerating PyTorch with CUDA Graphs". NVIDIA's documentation for TensorRT, where the enqueue-bound workload has its name. And the two accounts by the builders of serving engines, vLLM and SGLang, both of two thousand and twenty-four, for the principle applied under pressure.

At the desk you will find a training step and a decoding step each drawn as launches, with the host and the device on separate lines so that you can see who is waiting for whom; the arithmetic of the three ways of falling behind; and a recording made and replayed. At the bench there are three labs for the device, and one for the pencil, which does the chapter's arithmetic. Of the three, one measures what a launch costs and shows the clock that was stopped too soon. One captures a graph and replays it. And one starves the device with a slow loader and then feeds it.

Next time we go back to the device, and to the subject this course is named for. We have said for four chapters that what matters is where the bytes are. It is time to say where they can be: the registers, the shared memory of a block, the caches, the device's own great memory, and the host's beyond it; what it costs to reach each one; and why the same bytes, reached in a different order, can cost many times as much.

Mind where the bytes are, sir.

*— End of Chapter Four.*

## Episode 5 — Chapter Five — Where the Bytes Live

*Warp and Weft — An Audio Course in GPU Programming*

### Twelve Point Eight

Good day, sir.

NVIDIA keeps, beside its programming guide, a second and shorter book of advice, which it calls the best practices guide; and in that book's chapter on memory there is a table of three lines which I should like to read to you, because it is this whole course in miniature.

The kernel in the table multiplies a matrix by its own transpose. The card was a V one hundred, two generations older than the H one hundred we have been pricing. And the guide measures the kernel by what it calls its **effective bandwidth**: the bytes the program asked to read and to write, divided by the time it took. Written in the obvious way, that kernel achieved twelve point eight gigabytes a second. The memory of that card, on NVIDIA's own figure, can deliver nearly nine hundred. The kernel was running, by my division, at about a seventieth of its roof.

Then the authors changed where the kernel fetched its bytes from. They did not change the arithmetic. The same multiplications, the same additions, the same answer. The figure rose from twelve point eight to a hundred and forty point two.

Then they made a second change, which amounts to altering one number in one line, and it rose to a hundred and ninety-nine point four.

From twelve point eight to a hundred and ninety-nine point four, sir. The division is mine and not the guide's: fifteen and a half times, for the same arithmetic on the same numbers.

I said at the end of our last chapter that the same bytes, reached in a different order, can cost many times as much. There is the instance. By the end of today you will be able to say what each of those two changes was, and what kind of fault each removed. You will also be able to answer two questions that sound as though they belonged to another subject, and do not: why a training run can die for want of memory with gigabytes of memory apparently free; and what it costs an engine that serves a model to keep each request's stored context in pages. They are all one subject. Where the bytes live, what it costs to reach them, and what it costs to hold them.

### Part One — The Shelves

We begin with geography.

You know the arrangement on the host, and I shall only remind you of it. A processor keeps its data on a series of shelves, each further away than the last, each larger, each slower: the registers, inside the processor itself; then two or three levels of cache; then main memory; then the disk. And the caches manage themselves. The hardware guesses what you will want next, keeps it near, and you are not consulted.

The device has shelves of the same kind, and one great difference in how they are run. Let me take them from the nearest outward.

The nearest is the registers. We met them in our third chapter: each multiprocessor has sixty-five thousand five hundred and thirty-six of them, thirty-two bits apiece, divided among all the threads resident on it, and no thread may have more than two hundred and fifty-five. A value in a register costs nothing to reach. The best practices guide says that accessing a register generally "consumes zero extra clock cycles per instruction". It is simply there.

The second shelf is **shared memory**, and it is the one with no counterpart on the host. It is a small memory on the multiprocessor itself, and it belongs to a thread block. The guide's sentence is exact: "Each thread block has shared memory visible to all threads of the block and with the same lifetime as the block." Every thread of the block may read it and write it. No thread of any other block can see it. When the block finishes, it is gone. You ask for it inside the kernel, by declaring an array with the word *shared* in front of it, written between two pairs of underscores. And it is small: on the generation of the H one hundred, a block may have at most two hundred and twenty-seven kilobytes.

What is it for? The guide says it is "equivalent to a user-managed cache", and adds: "The application explicitly allocates and accesses it." There is the great difference. On the host, the cache is the hardware's business. On the device, there is a cache which you run yourself. We shall spend the third part of this chapter on how.

The third shelf is the caches proper, and here there is a fact that surprises people. Each multiprocessor has a first-level cache, the L one cache, managed by the hardware in the ordinary way. But the L one cache and shared memory are the same physical memory. NVIDIA calls the whole of it the **unified data cache**. On the H one hundred's generation it is two hundred and fifty-six kilobytes for each multiprocessor, and whatever a kernel takes as shared memory is taken out of that. The current guide says so in terms: using shared memory, it says, "reduces the size of the usable" L one cache "for a kernel." So the cache you run yourself is carved out of the cache that runs itself. Behind those there is a second-level cache, the L two cache, which is larger and is shared by all the multiprocessors of the card: fifty megabytes on the H one hundred, by the preliminary figure NVIDIA published with the card.

The fourth shelf is the one that matters most, because nearly everything lives there. It is the device's own main memory, and its proper name is **global memory**. The current guide says that the memory attached to the device "is called global memory, because it is accessible" to every multiprocessor. Eighty gigabytes, on the card we have been using. This is where the weights of a model are, and its activations, and the stored context of every request being served. And the memory bandwidth of our second chapter, the sloping part of the roof, is the rate at which bytes can pass between this memory and the chip. Every byte we counted in that chapter was a byte of global memory.

Before the fifth shelf, a trap, which I mention because the name sets it. A thread's private variables normally live in registers. But if a kernel declares a large array of its own, or simply uses more variables than it has registers for, which is called **register spilling**, the overflow goes to what is called **local memory**. The name suggests somewhere near. It is not near. The best practices guide is blunt about it: "Local memory is so named because its scope is local to the thread, not because of its physical location. In fact, local memory is off-chip." It is a piece of global memory, and it costs what global memory costs. Local means private. It does not mean near.

And the fifth shelf is not on the device at all. It is the host's memory, and between it and the device lies a bus, called P C I Express. For the H one hundred NVIDIA's preliminary figure for the bus is sixty-four gigabytes a second in each direction. Set that beside the three point three five terabytes a second of our second chapter, between the device's memory and its own chip, and the ratio, by my division, is some fifty to one. The guide says of transfers between host and device only that they "have much lower bandwidth". Fifty times lower, on that card.

So: five shelves. The registers. Shared memory, with the L one cache it is carved from. The L two cache. Global memory. And the host, across the bus. In size they run from kilobytes, to megabytes, to gigabytes. And in cost?

Here I must be careful, sir, because this is where folklore supplies numbers and the makers do not. The best practices guide gives an order: global and local memory "have the greatest access latency", followed by shared memory and the register file. I looked for a figure of latency for each shelf on NVIDIA's own pages, and found none, and so I shall give you none. What NVIDIA does print is of two kinds: measurements of whole kernels, like the three with which we began; and rules by which the cost of a pattern of access can be counted. The rules are the substance of this chapter.

One remark before we count. Registers and shared memory hold kilobytes. A model holds gigabytes. So nearly every byte that matters begins in global memory and ends in global memory, and there are exactly two crafts to learn. The first is to fetch from global memory in the cheapest pattern. The second is to fetch each byte as few times as possible, by keeping what you will need again on a nearer shelf. Part Two is the first craft. Part Three is the second.

### Part Two — Thirty-Two Bytes at a Time

Here is the fact on which the first craft rests. Global memory is not read one number at a time.

It is read in pieces of a fixed size, and the current guide gives the size in a sentence: global memory is accessed in transactions of thirty-two bytes. A **memory transaction** is one fetch, and what it fetches is a whole segment of thirty-two bytes. The segments are fixed in place: bytes zero to thirty-one are one segment, bytes thirty-two to sixty-three the next, and so on through the whole of memory. A thread that wants a single number of four bytes does not get four bytes. The segment that contains them is fetched, all thirty-two.

Now bring in the warp. You recall from our third chapter that the thirty-two threads of a warp execute the same instruction together. When that instruction is a read from global memory, there are thirty-two addresses to be served at once; and the device does not serve them one by one. It looks at all thirty-two, works out which segments they fall in, and fetches each of those segments once. That merging has a name, and it is the term of this chapter: **coalescing**. The best practices guide: "Global memory loads and stores by threads of a warp are coalesced by the device into as few as possible transactions."

How few? That depends entirely on where the thirty-two addresses are. Let me walk three cases.

The cast. One warp: thirty-two threads, numbered from zero to thirty-one. And an array of numbers in global memory, which begins on a segment boundary; each number is of four bytes, so that eight of them lie in each segment.

The first case. Each thread reads the element of its own number: thread zero reads element zero, thread one reads element one, and so on. The thirty-two elements lie side by side. Thirty-two elements of four bytes are a hundred and twenty-eight bytes, and a hundred and twenty-eight bytes are four segments. So the device makes four transactions. It moves a hundred and twenty-eight bytes, and the warp uses a hundred and twenty-eight bytes. Nothing is wasted.

The second case. Each thread reads every *second* element: thread zero reads element zero, thread one reads element two, thread two reads element four. The distance from one thread's element to the next thread's is called the **stride**, and here the stride is two. Now the thirty-two elements are spread across sixty-four, which is eight segments. Eight transactions. Two hundred and fifty-six bytes moved, and still only a hundred and twenty-eight used. Half of what was moved was never wanted. The best practices guide says of exactly this case that half the elements in each transaction "are not used and represent wasted bandwidth".

The third case. Each thread reads every *eighth* element, or anything further apart than that. Now no two threads share a segment. Each thread's four bytes sit in a segment of their own. Thirty-two transactions. One thousand and twenty-four bytes moved, for a hundred and twenty-eight used. One byte in eight. The older guide gives the consequence in five words: throughput is divided by eight.

So here is the rule, and it is the whole of the first craft. For one read by one warp, count the segments that its thirty-two addresses touch. The device moves thirty-two bytes for every one of them, whether the warp wanted them or not.

And now connect that to our second chapter, because this is where it bites the arithmetic we did there. The memory bandwidth of a card is a limit on the bytes it can *move*. It knows nothing of which bytes you wanted. In our second chapter we counted the bytes a kernel needed, divided by the bandwidth, and called the result the least time the kernel could take. We were assuming, without saying so, that every byte moved was a byte needed. Coalescing is the name of the condition under which that is true. Where it fails, the roof over your kernel comes down: to a half, at a stride of two; to an eighth, at a stride of eight or more.

Let me put it as the rule of this chapter, sir. *You are billed for the bytes you move, not for the bytes you use.*

What makes a read coalesce? One thing: neighbouring threads must read neighbouring memory. The order within the neighbourhood does not matter; the best practices guide observes that the threads may take their elements in any permuted order and the transactions are the same four. What matters is that thirty-two threads, between them, touch as few segments as they can.

That has three consequences, and the first pays a debt. In our third chapter the best practices guide gave two reasons why a block should be a multiple of thirty-two threads, and I told you that the second reason, coalescing, must wait. Here it is. The device's allocator hands out memory that begins on a segment boundary. If the blocks are multiples of thirty-two threads, every warp's hundred and twenty-eight bytes begin on a boundary too, and fall in exactly four segments. If they are not, a warp's bytes may straddle the boundaries, and fall in five. NVIDIA measured a copy displaced in just that way, on the same V one hundred. Five transactions where four would do suggests the loss of a fifth of the speed; what they observed was the loss of about a tenth, because neighbouring warps made use of segments their neighbours had already fetched. A tenth, then, for misalignment. A small price, and an entirely needless one.

The second consequence is about how data is laid out. Suppose each record you keep has eight numbers in it, thirty-two bytes, and your kernel wants one of the eight from every record. If the records are stored whole, one after another, then the number you want from one record is eight numbers away from the number you want from the next. A stride of eight. One byte in eight. If instead you keep each of the eight kinds of number in an array of its own, the ones you want lie side by side. This is why, on the device, one keeps a **structure of arrays** and not an **array of structures**; and the desk has a kernel broken in just this way for you to mend.

The third consequence concerns anything with two dimensions. A matrix is stored row after row. Thirty-two threads that run along a row read neighbouring memory. Thirty-two threads that run down a column are each a whole row's width from the next.

And with that, sir, you can read the first of the three figures. To multiply a matrix by its transpose, the kernel in NVIDIA's table had its warps running down the columns of a matrix stored by rows. The best practices guide describes what followed as "a strided access of global memory" with a stride of the whole width, "resulting in plenty of wasted bandwidth." Twelve point eight gigabytes a second, on a card good for nine hundred.

One caution, of the same kind as we attached to the roofline. This rule counts transactions and nothing else. It leaves out the caches, which sometimes spare you a fetch, as they did in that measurement of nine tenths; and it leaves out whatever else the memory does. It is a way of counting, and a kernel may do somewhat better than the count.

### Part Three — A Cache You Run Yourself

The second craft is to fetch each byte only once.

Suppose every thread of a block needs the same piece of data from global memory, and needs it many times over. Multiplying matrices is the standard case. A block is given a *tile* of the matrix to work on, which is to say a square of it, thirty-two numbers by thirty-two; and each number in the tile is wanted by thirty-two different threads. If the kernel is written innocently, each time a number is used is another read from global memory. The hardware's own cache may save you, or it may not; the best practices guide warns that when many warps are executing on the same multiprocessor, "as is generally the case", a line of the cache "may easily be evicted" between one use and the next.

So you do the cache's work yourself, in shared memory. The guide gives the pattern in five steps, and they are worth having in order. Load the data from global memory into shared memory. Synchronize. Process the data in shared memory. Synchronize again if need be. Write the results back to global memory.

Let me walk it, because the second step is the one that needs explaining.

The cast. A block of a thousand and twenty-four threads, which is thirty-two warps. A tile of data in global memory, a thousand and twenty-four numbers. And an array of the same size in the block's shared memory, at first empty.

Step one. Each thread copies one number from global memory into shared memory: thread zero the first, thread one the second, and so on. Neighbouring threads, neighbouring memory. The reads coalesce perfectly.

Step two. Every thread stops, and waits. Why? Because thread seven is about to use a number that it did not fetch. Thread nine hundred fetched it. And thread nine hundred is in a different warp, and you will remember from our third chapter that the warps of a block run in whatever order the multiprocessor's schedulers please. Nothing whatever guarantees that thread nine hundred has done its copying before thread seven wants the result.

So there is a call that makes them wait for one another. It is the pause I promised you in our third chapter, and its name is a **barrier**. On the page it is written *sync threads*, as one word, with two underscores in front of it. The guide defines it: the call "waits until all threads in the thread block have reached this point" and until all the accesses to memory they made before it "are visible to all threads in the block." Every thread of the block, on reaching the barrier, stops. When the last one has arrived, they all go on together; and each may now rely on the shared array's being complete.

Step three. The threads compute, reading from shared memory as often as they like and in any order they like. And that last phrase matters as much as the first. The best practices guide: "Aside from memory bank conflicts, there is no penalty for non-sequential or unaligned accesses by a warp in shared memory." In shared memory there are no segments of thirty-two bytes and no stride to fear.

So shared memory does two jobs, and they are the two crafts. It saves fetching the same bytes twice. And it is the place to *reorder*. You fetch from global memory in the order that coalesces, whatever order the arithmetic would have liked; and then you take the numbers out of shared memory in the order the arithmetic does like.

One rule about the barrier before we go on, since it catches people. The guide permits a barrier inside a branch only if the branch goes the same way for every thread of the block; "otherwise the code execution is likely to hang or produce unintended side effects." You can see why. A barrier waits for all. If some threads took the other path and will never arrive, it waits for ever.

Now, sir, the first of the two changes in NVIDIA's table, and it is exactly this reordering. Let me walk it.

The cast. One warp. One row of the matrix, in global memory. And one column of a tile, in shared memory.

The warp reads thirty-two neighbouring numbers along the row. Four transactions, and nothing wasted.

And it sets those thirty-two numbers down one beneath another, down a column of the tile. The turning of the matrix is done in the setting down.

Then the barrier. And after it, every thread takes what it needs along the rows of the tile, where there is no stride to pay for.

So the kernel that had been running down the columns of its matrix in global memory now never does so. It reads global memory only along rows, and does its turning in shared memory. Twelve point eight became a hundred and forty point two.

And the second change needs one more fact about shared memory, which is the exception the best practices guide made a moment ago: bank conflicts.

Shared memory is built as thirty-two separate memories side by side, called **banks**. Successive numbers go to successive banks: the first number to the first bank, the second to the second, and after the thirty-second, round again to the first. Each bank can serve one request at a time. So if the thirty-two threads of a warp ask for numbers in thirty-two different banks, they are all served at once. But if two of them ask for different numbers that happen to lie in the same bank, there is a **bank conflict**, and they are served one after the other. If all thirty-two ask for numbers in the same bank, they are served in thirty-two turns. The guide: throughput falls "by a factor equal to the number of separate memory requests."

When do thirty-two threads all land in one bank? When their numbers are exactly thirty-two apart. And that is exactly what happens when a warp runs down a column of a tile that is thirty-two numbers wide. Which is what the rewritten kernel was doing, as it set its numbers down the columns of its tile. The best practices guide: "every thread of the warp hits the same bank."

The remedy is almost comic. Declare the tile thirty-three wide instead of thirty-two. One column is wasted. But now a step down a column is a step of thirty-three numbers, and thirty-three, going round thirty-two banks, lands one bank further on each time. Every thread in a different bank. No conflict.

A hundred and forty point two became a hundred and ninety-nine point four.

So there are your three figures, sir. Twelve point eight: strided reads from global memory, at one byte used in every eight moved. A hundred and forty: the reads coalesced into shared memory, but colliding in the banks. A hundred and ninety-nine: neither. And notice that both faults were the same fault. Thirty-two threads whose addresses were spaced wrongly: too far apart for global memory, and exactly thirty-two apart for shared memory. In neither case was there anything the matter with the arithmetic.

Shared memory has its price, and you already know what it is. It is small. It is taken out of the L one cache. And it is the fourth of the budgets that limit occupancy, in our third chapter: a block that takes a great deal of it leaves room for fewer blocks beside it. A cache you run yourself is also a cache you must pay for yourself.

You will meet this pattern twice more, grown larger. A matrix multiplication done properly, in our seventh chapter, is this pattern applied to tiles of two matrices. And the attention kernels of our eighth are this pattern with considerable ingenuity added.

### Part Four — Memory Apparently Free

We turn now from reaching bytes to holding them.

Global memory has to be asked for. The device has a call that allocates a piece of it and another that gives it back, and the best practices guide says of the pair that they are "expensive operations". A training step creates and discards tensors by the hundred. No framework could afford to go to the device for each one.

So the frameworks do not. PyTorch's notes say that it "uses a caching memory allocator to speed up memory allocations", and add, in a phrase you will now hear with the ears of our fourth chapter: "This allows fast memory deallocation without device synchronizations."

A **caching allocator** works like this. When a tensor is discarded, its memory is not given back to the device. The framework keeps it, in a pool of its own, against the next tensor that can use it. From which it follows that there are two different amounts of memory to speak of, and most confusion about memory comes from running them together. There is the memory **allocated**: what the living tensors occupy. And there is the memory **reserved**: what the framework is holding from the device, in use or not. Reserved is never less than allocated, and is often a great deal more.

The first lesson is immediate. NVIDIA's monitoring tool, the one everybody watches, which is called NVIDIA S M I, sees what the framework holds and cannot see what the tensors occupy. PyTorch's notes: "the unused memory managed by the allocator will still show as if used". The monitor does not tell you what your model needs.

Now the rules by which the pool is run. They are in the allocator's source, most of them stated at its head, and each is perfectly sensible. PyTorch calls the things in its pool blocks; we have blocks enough already, and I shall say pieces. When a request arrives, find the smallest piece in the pool that will fit it. If that piece is larger than the request, it may be split: serve the request from one part and keep the remainder in the pool. If nothing in the pool fits, ask the device for a new piece. And when a piece is given back, if its neighbour from the same original piece is free as well, join them together again.

Let me walk those rules to a death, slowly.

The cast. The pool. The device's memory, which this training run has nearly filled. And one layer of a model, which at each step needs two tensors, a smaller and a larger.

The first step of training. The layer asks for its smaller tensor, of forty megabytes. The pool is empty, so it asks the device, and gets a piece of forty. Then the layer asks for its larger tensor, of sixty-four, and the pool gets a piece of sixty-four. At the end of the step both tensors are discarded. Both pieces stay in the pool. So far, admirable: at the next step the same pieces will be used again, and the device need not be troubled.

The next step. But at this step the batch is a little larger. Perhaps one sequence more; perhaps the sequences are longer. Every shape has grown slightly.

The layer asks for its smaller tensor, which was forty megabytes and is now forty-eight. The piece of forty is too small. The smallest piece in the pool that fits is the sixty-four. So the pool splits it. Forty-eight are in use; sixteen remain, free.

Then the layer asks for its larger tensor. It was sixty-four last time. It is seventy-two now. The pool has a free forty and a free sixteen, and neither will do. So it asks the device for a new piece of seventy-two.

Now do that for layer after layer. Every layer leaves behind a sliver of sixteen megabytes, and an old piece of forty which nothing now fits. A model of fifty layers could leave fifty slivers: eight hundred megabytes of free memory, and not one piece of it larger than sixteen.

Somewhere along the way, the device has no more to give. A request for seventy-two megabytes arrives, and fails.

The pool has a last resort, and the source describes it: give back to the device every piece in the pool that is wholly unused, and try again. The old forties are whole, and they go back, and that buys a few layers more. But the slivers are not whole pieces. Each one is the tail of a piece whose head is still in use. They cannot be given back. The source has a comment at exactly this point, and it reads like an epitaph: the only memory remaining in the pool "is split from a larger block that is partially in-use."

So the run dies, and it prints a message, and now you can read that message. It says how much it tried to allocate. It says how much the device has, and how much of that is free, which is next to nothing. It says how much is allocated by PyTorch. And then comes the line to look for: how much "is reserved by PyTorch but unallocated."

*So that is why a training run dies with memory apparently free.* The memory is free. It is free in pieces, no piece is large enough, and the pieces can neither be joined nor given back, because every one of them is tied to a neighbour that is still in use. The name for this condition is **fragmentation**. And it is the rule of this chapter with one word changed: you are billed for the bytes you *hold*, not for the bytes you use.

I have not invented the mechanism, sir. It is PyTorch's own account of the matter, in its notes, and its own example is a batch that changes size in inference; the mechanism does not care which workload it kills. A batch goes from one size to the next size up. The new tensors fit into the pieces left by their predecessors, but not exactly, "leaving unusable free slices of memory at the end of these segments"; and with a model of fifty layers and more, the notes say, the pattern might repeat fifty times and more, "creating many slivers".

What is to be done? Three things, and the order of preference is mine.

The first is to keep the shapes fixed. If every step asks for exactly the sizes the last step asked for, every request finds a piece that fits it exactly, and nothing is ever split. The notes say the allocator "works well when the program makes many requests of exactly the same size". So one pads the batches to a small number of fixed sizes. You will notice that this is the third time fixed shapes have been the answer. A captured graph required them, in our last chapter. So did an engine's graphs for each size of batch. And now the allocator.

The second is a setting the error message itself recommends, called *expandable segments*, which the notes still mark as experimental. With it, the allocator keeps one region that it lengthens as needed, where before it kept many separate pieces; so that what is freed lies together and can be joined.

The third the notes call a last resort: a limit on the size of piece that may be split at all.

And one thing that helps less than people hope, though it is the first thing everybody tries. There is a call named *empty cache*, which gives the pool's unused pieces back to the device. But only whole pieces. In the middle of a step, with the slivers held fast by their neighbours, it recovers nothing; PyTorch's own reference says that the call "doesn't increase the amount of GPU memory available for PyTorch", and adds that it may help with fragmentation in certain cases. Between two steps, when every tensor has been discarded and every piece is whole again, is such a case.

A caution, lest I leave you seeing fragmentation everywhere. Many a run that dies for want of memory has simply run out of it. The first cause PyTorch lists is the dullest: holding on to things. Add each step's loss to a running total, without first turning it into an ordinary number, and you keep alive the whole history of every step. So when a run dies, compare the two amounts. If the memory allocated is close to all the device has, you are full, and no setting will save you. If the memory reserved stands far above the memory allocated, you are fragmented. The message gives you both figures; it is a pity not to read them.

How much a training step must truly hold, and for how long, is a debt I issued in our first chapter and renew here. It falls due in the ninth, when we run the step backwards.

### Part Five — Pages

Inference has the same disease, and has it worse, and its cure is the more interesting.

In our second chapter I spoke of the stored context that every request being served must keep. It has a name in the trade, which it is time you had: the **K V cache**, K for keys and V for values, the two quantities that each layer of the model stores for every token it has seen, so that it need not compute them again. It grows by one token's worth at every step of decoding. And nobody knows, when a request arrives, how long it will run.

The authors of the engine called vLLM, whom we met last chapter, published the figures for one model of thirteen billion parameters. The K V cache of a single token takes eight hundred kilobytes. That model may run to two thousand and forty-eight tokens. So one request's K V cache may come to one point six gigabytes; and it may stop at a twentieth of that.

The older engines dealt with this in the obvious way. They reserved memory for every request in advance; at the simplest, one unbroken region large enough for the longest the request could possibly become. The vLLM authors measured three such ways of reserving. Under them, only between twenty and thirty-eight percent of the memory given over to K V caches was, in their words, "used to store the actual token states". The rest was held and empty.

They name the two ways memory is lost, and the names are worth having, for they apply to the last part as well. **Internal fragmentation** is waste inside what has been reserved: a region big enough for two thousand tokens, holding two hundred. **External fragmentation** is waste between reservations: free memory in pieces of the wrong sizes, which is exactly what killed our training run.

Their remedy is one you know from operating systems, and they say so. Cut the K V cache into blocks of a fixed size; sixteen tokens to a block is the engine's default. Let a request hold its blocks wherever blocks happen to be free; they need not be together. And keep for each request a small table, the **block table**, which says where each of its blocks is. First block: there. Second block: over there. It is paging, and the authors call their arrangement PagedAttention, written as one word. In their own words: "one can think of blocks as pages, tokens as bytes, and requests as processes."

See what it buys. Every block is the same size, so any free block will serve any request, and external fragmentation is abolished outright. A request wastes at most the unfilled end of its last block, so internal fragmentation is under one block. The authors report ninety-six percent of the memory holding real tokens, where the older arrangements managed twenty to thirty-eight. More requests fit in the same memory. A larger batch can be served. And you remember from our second chapter what a larger batch is worth at decode, where a step is paid for chiefly in reading the weights, however many requests share it. The authors report from two to four times the throughput, at the same latency.

And now the question we came for. What does it cost?

It costs an indirection. The kernel that computes attention can no longer simply run along a request's K V cache from one end to the other. It must look in the table to find where a block is, and then go there. Reading memory at an address that was itself fetched from memory has a name: a **gather**. And we have, since Part Two, the means to price one.

A gather of single numbers at scattered addresses is the worst case we counted. Every thread's four bytes in a segment of their own; one byte used in eight moved; and the table to be read besides.

But a gather of *large* things is another matter. A block of sixteen tokens, for that model, is by my multiplication nearly thirteen megabytes. The blocks are scattered. But inside a block, the bytes lie side by side. So if the threads of a warp read side by side *along* a block, every read coalesces, exactly as in our first case. The only scattered step is the jump from the end of one block to the start of the next, once in thirteen megabytes. The vLLM paper has a sentence which is our Part Two applied by people with a system to build: "To ensure coalesced memory access, we assign a GPU warp to read each block."

So here is the rule for a gather, sir. You pay one scattered start for each thing you gather. Whether that matters depends on how large the thing is, beside thirty-two bytes. Gather things of megabytes and the starts vanish in the bill. Gather things of four bytes and the bill is multiplied by eight. And arrange, always, that the threads of a warp run *along* the thing gathered, and never one thread to each thing. The same holds on the training side, wherever a model looks up the rows of an embedding table by token: a row is thousands of numbers long, and it is cheap to fetch exactly so long as the warps run along it.

And yet the measured cost of paging was not nothing, and the authors printed it. Their kernel took between twenty and twenty-six percent longer over attention than the kernel of an established engine, Faster Transformer, reading an unbroken cache; and they say where the time went: "accessing the block table, executing extra branches, and handling variable sequence lengths". I must attach three cautions. That was the kernel of two thousand and twenty-three, and the engine's own documentation now says that the description no longer matches its code. It is the cost on the attention kernel alone, and the other kernels of a step are untouched. And it was measured against one competitor.

But as the price of an idea, it stands. A fifth to a quarter on one kernel, to have ninety-six percent of the memory in use where there had been under two fifths at best.

*So that is what a paged K V cache costs.* An indirection is a trade. It pays in a table to be read, and in branches, to stop paying in bytes held. And the authors themselves say where the trade goes the other way: in training, where shapes are fixed and memory can be laid out in advance, their technique "may rather degrade the performance".

The gather has not finished with us. We shall meet its price again in our tenth chapter, on decoding, where it is paid at every token.

### Part Six — Across the Bus

The last shelf is the host's, and it lies across a bus some fifty times slower than the device's own memory.

Both of NVIDIA's guides draw the conclusion, and the best practices guide marks it as of high priority: minimize the transfer of data between host and device, "even if it means running some kernels on the device that do not show performance gains". That is a remarkable sentence. It says: once your data is on the device, keep it there, and do on the device even the work the host could do as well, sooner than carry the data back across the bus.

The second rule is that one large transfer beats many small ones, "because of the overhead associated with each transfer". The vLLM authors met that rule from the wrong side, when they tried moving blocks out to the host and back: with small blocks, they report, the "numerous small data transfers" wasted the bus.

Now I owe you a debt from our last chapter. I told you there that memory on the host can be *pinned*, or page-locked, and that a copy from ordinary memory is in fact two copies. Here is why.

Ordinary memory on the host is **pageable**. You know what that means: the operating system is free to move it about, or to write it out to disk, behind the program's back. And a device cannot be told to read from a place that may not be there when it looks. So the driver does not let it. Mark Harris, writing on NVIDIA's developer pages in two thousand and twelve, describes what the driver does when asked to copy from pageable memory: it "must first allocate a temporary page-locked" array, "copy the host data to the pinned array, and then transfer the data from the pinned array to device memory".

Two copies. One from host memory to host memory, made by the host's processor. Then one across the bus. Pinned memory is memory that the operating system has promised not to move, so the device may read it where it lies: one copy. And there is the second advantage, which is the one our fourth chapter needed. Only a copy from pinned memory can be made asynchronously. From pageable memory, the current guide says, an asynchronous copy still works, but it "will revert to a synchronous behavior which will not overlap with other work." The host waits.

How much faster is the pinned copy? I shall give you the honest answer, which is that it depends on the host. Harris measured two machines. On a laptop, pinned transfers were more than twice as fast. On a desktop with a quicker processor, they were faster, by my division, by about a seventh. Harris's guess, and he calls it one, is that the quicker processor makes the host's own copy cheaply; and the host's own copy is what pinning saves. There is no one ratio, and anybody who quotes you one is quoting a machine.

And pinning has a price. Memory the operating system may not move is memory it cannot manage. The best practices guide: "Pinned memory should not be overused", because it "is a scarce resource"; and the act of pinning is itself "a heavyweight operation". So one pins the buffers that travel, and no others. In a training loop the data loader will do it for you, in a thread of its own, if asked. And PyTorch's tutorial on the subject warns against the obvious improvement: to pin a tensor yourself, just before sending it, gains nothing, because you are asking Python to perform "an operation that CUDA will perform anyway".

One last piece of furniture, and I shall be brief, because in our two workloads you will rarely touch it. The device has virtual memory too. Under the name **unified memory**, a program may allocate memory with a single address that is good on the host and on the device alike. The pages themselves live on one side or the other; and when the side that does not have a page touches it, there is a page fault, as on Linux, and the page is moved across. It even permits a program to allocate more than the device holds.

It is a real convenience, and you should know what it is made of. The guide is candid: "data movement still takes place". Moving a page "can be an expensive operation", and the work grows with the size of the page; and the device prefers large pages, of two megabytes. I found no figure for the cost of a fault on NVIDIA's pages and I offer none. But the principle needs no figure. Unified memory does not abolish the bus. It hides the bus, and sends the bill later.

### The Bill

The account, sir.

A device keeps its bytes on five shelves. Registers, private to a thread and free to reach. Shared memory, private to a block, small, on the chip, and carved from the same two hundred and fifty-six kilobytes as the L one cache. The L two cache, shared by the whole card. Global memory, where nearly everything lives and which the roof of our second chapter measures. And the host's memory, across a bus some fifty times slower than the device's own.

Global memory is fetched in transactions of thirty-two bytes, and a warp's thirty-two reads are coalesced into as few transactions as their addresses allow. Side by side: four transactions, nothing wasted. Eight apart or more: thirty-two transactions, seven bytes in eight wasted. Neighbouring threads must read neighbouring memory. That is why blocks are multiples of thirty-two, why one keeps a structure of arrays, and why a warp runs along a row and never down a column.

Shared memory is the cache you run yourself. Fetch into it in the order that coalesces; wait at the barrier until every thread has done its fetching; then compute from it in any order you please, minding only that thirty-two threads do not all land in the same bank. Those two repairs, and no others, took one kernel from twelve point eight gigabytes a second to a hundred and ninety-nine.

Memory is held as well as reached. A framework keeps a pool, and splits its pieces, and when shapes vary the pool fills with slivers that can be neither joined nor returned: a run dies with memory reserved and unallocated. A serving engine that reserves each request's K V cache ahead of need wastes most of it; one that keeps it in pages wastes almost none, and pays for the indirection with a fifth or a quarter more time in one kernel. A gather costs one scattered start for each thing gathered; make the things large and run the warps along them.

And across the bus: move little, move it in large pieces, and move it from pinned memory, since from any other kind the copy is made twice and the host must wait for it.

In bytes and operations, then. Not one operation in this chapter was arithmetic. Every price was a price in bytes: bytes moved that nobody wanted, bytes held that nobody was using, bytes copied twice. You are billed for the bytes you move and the bytes you hold, and never for the bytes you use.

The reading. NVIDIA's best practices guide, the chapter on memory optimizations: the measurements I have quoted are there, with their kernels, and it is the best twenty-five pages on this subject that I know. The programming guide, on shared memory and on the barrier, and in the current edition its section on coalescing. PyTorch's note called "CUDA semantics", the part on memory management, for the allocator and the story of the slivers. The paper by Kwon and others, "Efficient Memory Management for Large Language Model Serving with PagedAttention", of two thousand and twenty-three, for the paged K V cache and its price. And Mark Harris, "How to Optimize Data Transfers in CUDA C and C plus plus", on NVIDIA's developer pages, for the two copies.

At the desk you will find the shelves drawn, and their sizes set out; a warp's reads counted segment by segment in each pattern; an allocator's pool followed, piece by piece, to its death; and a block table followed to memory. At the bench there are two labs for the device and two for the pencil. One device lab times reads that are coalesced, strided and gathered against the roof. The other makes a fragmentation in a real pool, on purpose, and diagnoses it.

We have now the whole of the machine: how it executes, how it is launched, and where it keeps its bytes. Next time we begin on what it computes, and we begin with everything that is not multiplication. Here is the question to take away. Thirty-two thousand threads have each one number, and the sum of all of them is wanted. No two threads may safely write to the same place at once. How do they add?

Mind where the bytes are, sir.

*— End of Chapter Five.*

## Episode 6 — Chapter Six — Things That Are Not Multiplication

*Warp and Weft — An Audio Course in GPU Programming*

### Thirty-Two Thousand Numbers

Good day, sir.

I left you with a question. Thirty-two thousand threads have each one number, and the sum of all of them is wanted. No two threads may safely write to the same place at once. How do they add?

Let me begin with the answer that everybody gives first. It is wrong, and the manner of its being wrong is the foundation of the chapter.

Make one place in memory for the total. Let every thread add its own number to it. That is all.

But consider what *add its number to it* consists of. A thread reads the total. It adds. It writes the result back. Three acts. And between one thread's reading and its writing, another thread may read; and it reads the old total, the one that does not yet include the first thread's number. Both add. Both write. The second write lands on top of the first, and one of the two additions has vanished. This is a **data race**, and NVIDIA's guide does not soften what it thinks of one: "Any data-race is undefined behavior, and has no defined semantics." Of the particular case in which the threads of a warp all write to one place in the same instruction, it says that "which thread performs the final write is undefined". So the obvious answer does not give a total that is a little out. It gives a number of which nothing can be said.

There is a right way to add. There is a second right way, for the cases in which the first will not serve. And the two of them, with what is built on them, are today's subject: the operations that are not multiplication. A sum. A write to a place worked out on the spot. A running total. The softmax, where two authors at NVIDIA, in a paper of nine pages, found a pass over memory that every major framework of the day was making and none of them needed. And last, the few largest of many. These operations have one thing in common. Until now, every thread has minded its own element. In every one of these, the threads must cooperate on a result.

### Part One — The Tree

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

### Part Two — The Order of the Sum

There is a consequence of the tree that surprises nearly everybody who comes to the device from the host, and it is better met here than in a debugger.

The tree does not add in the same order as the loop. For integers that is of no account. But the numbers in a model are floating point, and floating-point addition is *not* associative. Every addition is rounded to fit; and rounding the sum of the first two before adding the third is not the same as rounding the sum of the last two before adding the first.

NVIDIA has a white paper on floating point, by Whitehead and Fit-Florea, with an example small enough to hold in the head. Two vectors of four numbers each, and their dot product, computed three ways: by a loop; by a loop using an instruction that multiplies and adds in one rounding; and by a tree, which they call the parallel method. Three ways, every one obeying the standard for floating-point arithmetic to the letter. And three answers, all of which have parted company by the seventh significant figure. In their words, "each algorithm yields a different result, and they are all slightly different from the correct mathematical dot product."

Which was nearest? The loop with the single rounding; and after it the tree, well ahead of the plain loop. Of those last two the paper says: "parallel tree reductions for summation are usually much more accurate than serial summation."

So the first lesson is one of manners. When the device's sum differs from the host's in the last places, that is not a fault in the device; and if either is to be preferred, it is usually the tree's. The paper again: "Differences are not automatically evidence that the result computed by the GPU is wrong".

The second lesson is less comfortable. The grouping of a tree depends on how the work was cut up. Change the number of threads in a block and, the paper says, you rearrange the parentheses "in the long string of additions". CUB promises the same sum from one run to the next on the same device, and by default does not promise it between devices of different compute capability, because it cuts the work differently on each. The same model, the same input, two different cards: the last bits of a sum may differ. In training, that is one reason two runs on different hardware do not match bit for bit. In inference, it follows that where two logits are very nearly tied, the last bits can decide which token is chosen.

### Part Three — Many Hands, One Address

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

### Part Four — The Running Total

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

### Part Five — Softmax in One Pass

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

### Part Six — The Few Largest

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

### The Bill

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

*— End of Chapter Six.*

## Episode 7 — Chapter Seven — The Solved Problem

*Warp and Weft — An Audio Course in GPU Programming*

### Three Lines

Good day, sir.

I left you with a question. A matrix multiplication can be written in three lines, and those three lines will be correct. What is it that the rest of a vendor's library is doing?

The short answer is that the three lines get the arithmetic right and the bytes wrong, and that the rest of the library is about the bytes. The long answer is this chapter.

Two debts fall due in it. In our second chapter I billed one multiplication twice. Done carelessly, it stood at an operational intensity of one half. Done with care, it stood at the width of the matrix divided by three. And I said that the road from the one to the other belonged to a later chapter. This is the chapter. Then in our fifth I showed you a pattern: a block copies a tile into shared memory, waits at the barrier, and works from the copy. I said you would meet it again, applied to tiles of two matrices. You are about to.

We shall climb in three steps. The careless kernel, which is the three lines. The tiled kernel, which is the one every tutorial teaches, NVIDIA's included. And the library's kernel. At each step I shall ask the same two questions: how many bytes did it ask memory for, and where does that put it under the roof? Then the tensor cores, which I have owed you since the second chapter. And then the question the title begs: if this problem is solved, what precisely is left?

One word first. The trade calls this operation **GEMM**. It is the name given to general matrix-matrix multiplication by the standard set of linear algebra routines, the BLAS, and you will find it in every vendor's documentation. I shall say matrix multiplication, and GEMM where a source does.

### Part One — The Careless Kernel

NVIDIA's programming guide prints both of the kernels we need, a few pages apart, and I shall follow it, since it is the text everybody learns from.

The first is the three lines. The launch gives every element of the result its own thread. That thread has a row number and a column number, and its whole task is one sum. It walks along its row of the first matrix and down its column of the second, multiplying as it goes, and adding each product into a running total, which it keeps in a register. When it reaches the end it writes the total to the result. That is all.

It is correct. And every thread is independent of every other, so there is no race, no barrier, none of our last chapter's difficulties. As a piece of parallel programming it is beyond reproach.

Now bill it. The guide's matrices are in single precision: four bytes a number. For each step of its walk a thread asks global memory for two numbers, which is eight bytes, and does one multiplication and one addition with them. Two operations for eight bytes. An operational intensity of one quarter.

That is the careless bill of our second chapter. There I had the numbers in half precision, two bytes apiece, and it came to one half; the kernel is the same, and so is the fault. The guide states the fault itself: the first matrix is read from global memory as many times over as the second is wide, and the second as many times over as the first is tall. Every number is fetched afresh by every thread that wants it. For a matrix four thousand wide, each number is carried from memory four thousand times.

Where does one quarter stand? Take the H one hundred of our second chapter. For ordinary single-precision arithmetic its maker prints sixty-seven teraflops, and for memory bandwidth three point three five terabytes a second. Divide the one by the other, and by my division the ridge point for this kind of arithmetic is twenty operations per byte. The careless kernel offers one quarter. It is at the bottom of the slope, eighty times short of the ridge, and the roof permits it less than one teraflop of the sixty-seven.

I must enter one qualification, and it will follow us through the chapter. The bill I keep counts what the threads ask of global memory. The roofline, as its authors defined it, counts only the bytes that actually travel from the memory chips, after the caches have had their chance to answer. And on the device there are caches between: the L one and the L two of our fifth chapter. So a request need not become a journey.

Will a cache rescue the careless kernel? NVIDIA's guide to best practices, discussing a kernel of this kind, is not encouraging about the nearer of the two. When many warps run on the same multiprocessor at once, as they generally do, a line fetched for one turn of the loop, it says, "may easily be evicted from the cache" before the next. That is said of the L one, the cache nearest the threads. Of what the L two does for such a kernel the guide says nothing. So a cache may help, and it cannot be counted on; what it does on a given card is a thing to measure, and one of this chapter's labs is written to measure it. One quarter is the bill if nothing is filtered. It is the bill the kernel deserves.

### Part Two — The Tile

The repair is the pattern of our fifth chapter, and the reasoning runs so.

Why is each number fetched four thousand times? Because four thousand threads want it, and no thread can see what another has fetched: a register is private. But shared memory is not private. It belongs to a block. If the threads of a block could agree to fetch each number once, and put it where all of them can reach it, the block would pay once for what its threads now pay for severally.

Which numbers do the threads of a block have in common? Give a block a square of the result to compute. In the guide's kernel the square is sixteen by sixteen, one element to a thread, two hundred and fifty-six threads. The sixteen threads along one row of that square all want the same row of the first matrix. The sixteen threads down one column all want the same column of the second. So the block as a whole wants sixteen rows of the first matrix, at their full width, and sixteen columns of the second, at their full height. Call them the block's two bands; the literature of the host would say panels.

The bands are far too large for shared memory: a band is sixteen numbers one way and four thousand the other. So the block takes its bands a square at a time: sixteen by sixteen from the one band, and the matching sixteen by sixteen from the other. Each such square is a tile, and taking the work a tile at a time is called **tiling**. The older literature, written for the host and its caches, calls the same thing **blocking**, and so, in one sentence, does the guide. I shall say tiling, since on the device the word *block* is spoken for.

Let me walk it, and slowly, because the order is the whole of it.

The cast, before anything moves. One block of two hundred and fifty-six threads, arranged sixteen by sixteen. Each thread owns one element of the result, and keeps a running total for it in a register, which begins at zero. Two arrays in the block's shared memory, each sixteen by sixteen: one to hold a tile of the first matrix, one to hold a tile of the second. And the two bands, out in global memory.

First move: the load. Each thread fetches one number of the current tile of the first matrix, the one at its own position in the square, and sets it down at that position in the first shared array. Then it does the same for the second matrix and the second array. Two hundred and fifty-six threads, two numbers apiece. Both tiles are now in shared memory, and each number in them was fetched exactly once.

Second move: the barrier. Every thread waits until every thread has arrived. The guide's comment on this line reads: "Synchronize to make sure the sub-matrices are loaded before starting the computation".

Third move: the multiplication. Each thread takes its own row of the first tile and its own column of the second, sixteen numbers of each, out of shared memory. It multiplies them in pairs and adds the sixteen products to its running total. Notice what the thread is reading. Fifteen of the sixteen numbers in its row were fetched by other threads. That is the cooperation, and it is why the barrier had to come first.

Fourth move: the barrier again. The guide's comment: "Synchronize to make sure that the preceding computation is done before loading two new sub-matrices of A and B in the next iteration".

Then the block steps along its bands to the next pair of tiles, and does the four moves again. Load, barrier, multiply, barrier. For a matrix four thousand wide, some two hundred and fifty times. And at the last, each thread writes its one total to the result.

Two barriers, and each guards against a different accident. The guide has names for accidents of this sort, and I shall fit them to ours. Each name says what ought to happen. Without the first barrier, a thread may begin multiplying while a neighbour has not yet set its number down: it reads a cell before the write it was waiting for. The read ought to come after the write, and so this is a **read-after-write hazard**. Without the second, a thread that has finished its sixteen products may go on to the next load, and overwrite a cell that a slower neighbour has not yet read. The write ought to come after the read: a **write-after-read hazard**. Either way some thread multiplies by a number from the wrong tile, and nothing announces it.

I can report this from the bench, and not only from the page. The bench's kernels can be tried on an ordinary processor, with each thread of a block a real thread and the barrier a real barrier. Run so, the tiled kernel agrees exactly with the careless one. With either barrier taken out it went wrong, and wrong almost everywhere. On a device the same sabotage awaits its run; and a race, as we learned last time, is under no obligation to show itself.

Now the bill. In one round of the four moves, each thread fetched two numbers from global memory: eight bytes. And it did sixteen multiplications and sixteen additions: thirty-two operations. Thirty-two operations for eight bytes is an intensity of four. The careless kernel stood at one quarter. The gain is a factor of sixteen, which is the width of the tile, and the reason is plain. Every number fetched is now used sixteen times, by sixteen threads, where before it was used once.

So here is the rule, and it is the chapter's first. *In single precision, the intensity of the tiled kernel is the width of its tile divided by four.* In half precision, where a number is two bytes, it is the width divided by two. The arithmetic has not changed by one operation. What changed is how many times each byte is used once it has been brought. Bring a byte once, and use it many times: that is the whole of tiling.

The guide to best practices has kernels of its own on this pattern, and says of them where the gain does not come from: "Note that the performance improvement is not due to improved coalescing in either case, but to avoiding redundant transfers from global memory."

### Part Three — How Wide a Tile

Four is better than one quarter. Is it enough?

The H one hundred's ridge point, for this arithmetic, was twenty. The guide's tile of sixteen gives four. So the kernel the tutorial teaches as the careful one is still on the slope: still memory bound, by a factor of five. The roof permits it some thirteen teraflops of the sixty-seven.

Very well: widen the tile. The rule says a tile of eighty would reach twenty. And here the tutorial's design runs into a wall from our third chapter. It gives one thread to each element of the tile, and a block may hold at most a thousand and twenty-four threads, which is thirty-two by thirty-two. A tile of thirty-two gives an intensity of eight. That is the best this design can do on any card: eight, where this card wants twenty.

Notice that the limit is not shared memory. Two tiles eighty wide are some fifty kilobytes, and a block on this generation of device may have over two hundred. The limit is the rule of one thread, one element. To go wider, a thread must be responsible for more than one element of the result. It must keep several running totals in its registers, and not one. Hold that thought; it is the door to the library.

But first let me pay the debt properly, because we now have what is needed.

The careful bill of our second chapter supposed that every number crossed from memory exactly once. For a tiled kernel that would need a tile as wide as the matrix: the whole problem held close at hand at once. Neither the registers nor shared memory will hold a matrix four thousand wide. So the width of the matrix over three was a ceiling and not a destination. I said then that a real kernel approaches it and does not arrive.

What a real kernel can reach is set by how much it can hold close. This is old knowledge, older than the device. I read the classical analysis of blocked matrix multiplication in a set of Berkeley lecture notes of nineteen ninety-six. In it, the operations done for each fetch grow as the square root of the size of the fast memory. And the notes cite a theorem of Hong and Kung, of nineteen eighty-one, that no blocking of this algorithm does better than that order. The square root, because a tile is a square: to double its width you must hold four times as much.

And here is the part of the answer that I think matters most. The kernel does not need to arrive. Under the roof, intensity is worth something only up to the ridge point. Past it the kernel is compute bound, the memory has stopped being the limit, and a wider tile buys nothing. So the task was never to reach the width of the matrix over three. It was to pass twenty.

The authors of the roofline remark on dense matrix problems in particular. They say that there are kernels whose operational intensity grows with the size of the problem, and they name dense matrices among them. And they give the advice in a sentence: "The advice is generally to improve operational intensity of the kernel before other optimizations."

That, then, is the road from one half to the width over three. It is tiling. Each widening of the tile is a step along it. And one walks it only as far as the ridge point of the machine in hand.

### Part Four — What the Library Does

Now the library. And I must say at once which library, because the obvious one will not tell us.

The library a program actually calls is cuBLAS, NVIDIA's implementation of the BLAS. Its documentation says what its multiplication promises, and nothing of what its kernels look like inside. Of how it picks one, it says little more than that it will "Apply Heuristics to select the GEMM algorithm". But NVIDIA publishes a second library, in source: CUTLASS, a collection of the parts from which such kernels are built, with a document on how it is done. So what follows is the CUTLASS account of a kernel of the library's grade. I think it a fair guide to the species. I cannot tell you that it describes cuBLAS line for line, and nor does NVIDIA.

The idea is our door of a moment ago, walked through. The tutorial tiled once: at the step from global memory into shared memory. But a byte takes two more steps before it is multiplied. From shared memory it goes into a warp's registers; and from the registers it goes to the arithmetic. CUTLASS tiles at each of the three.

The outermost is the **thread-block tile**: the part of the result that one block computes, with the tiles of the two inputs that it brings from global memory into shared memory. This is the tutorial's tile, and it obeys our rule. CUTLASS gives the motive in our own terms: "A larger threadblock means fewer fetches from global memory, thereby ensuring that DRAM bandwidth does not become a bottleneck." DRAM is the memory chips: our global memory.

Inside it is the **warp tile**: the share of the block's tile that one warp computes. The warp fetches its share of the two input tiles out of shared memory into its registers, and keeps in its registers the running totals for its share of the result. Remember the warp tile. It is the unit the tensor cores will work on, when we come to them.

And inside that is the **thread tile**. Here is the departure. Each thread holds a small rectangle of running totals in its registers, and not one total. CUTLASS, like the rest of the trade, calls a running total an **accumulator**. The thread fetches a few numbers of each input, and multiplies every one of the first by every one of the second, each product going to its own accumulator. Four numbers of the one and four of the other are eight fetches and sixteen products. CUTLASS calls it an accumulated outer product. And so the reuse that the tile bought at the first step is bought again at the last: each number a thread holds is used several times before it is let go.

Three tiles, one inside another, one for each step. Global memory to shared memory. Shared memory to registers. Registers to the arithmetic. That is the structure, and the rest is consequence.

How wide does it get? The CUTLASS documentation prints an example, in its account of a profiler. It names no card, so I take from it only the shape of the kernel: for single precision on the ordinary arithmetic units, which NVIDIA's own documents call CUDA cores, a thread-block tile of a hundred and twenty-eight by a hundred and twenty-eight. By our rule that is an intensity of thirty-two. The tutorial's kernel gave four. The H one hundred wanted twenty. And by my reading of the same example's settings, that tile is computed by eight warps. Eight warps are two hundred and fifty-six threads. The tile is some sixteen thousand accumulators. Sixteen thousand among two hundred and fifty-six is sixty-four apiece, where the tutorial's thread had one.

Now the consequences. They come as a chain, and each link is a sentence of the CUTLASS document.

Recall the division of our third chapter: thirty-two registers to a thread fill a multiprocessor, and sixty-four fill half of it. A thread with sixty-four accumulators has spent its sixty-four before it has kept anything else. "The accumulator elements typically occupy at least half a thread's total register budget." Recall from our third chapter that registers are one of the four budgets of occupancy. So: "Consequently, occupancy — the number of concurrent threads, warps, and threadblocks — is relatively low compared to other classes of GPU workloads." And recall what occupancy was for. The multiprocessor hides a wait for memory by turning to another warp. With few warps resident there is nobody to turn to. "This limits the GPU's ability to hide memory latency and other stalls by context switching to other concurrent threads within an SM."

So the kernel must hide its own waits. "To mitigate the effects of memory latency, CUTLASS uses software pipelining to overlap memory accesses with other computation within a thread." **Software pipelining** means that the fetch for the next round is under way while the arithmetic of this round is done. The bytes in flight need somewhere to land, and so everything is kept twice, which the document calls **double buffering**. Two tiles in shared memory: one being worked from, the other being filled for the next round. And likewise two sets of registers within a warp.

Compare the tutorial. It loads, stops at the barrier, multiplies, stops at the barrier. While it loads, no arithmetic is done. While it multiplies, nothing is fetched. The library overlaps the two.

A third thing. When the multiplying is over, the result is sitting in the registers of the threads, in whatever arrangement suited the multiplying. CUTLASS: "The mapping of logical elements in the output tile to each thread is chosen to maximize performance of the matrix multiply computation but does not result in efficient, coalesced loads and stores to global memory." So there is a closing phase with a name of its own, the **epilogue**: "The epilogue is a separate phase in which threads exchange data through shared memory then cooperatively access global memory using efficient striped access patterns." That is the coalescing of our fifth chapter, arranged for on the way out. The tutorial needed none of it, because each of its threads owned one element and simply wrote it.

And a fourth, which is a warning against what I have been saying. I have talked as though a wider tile were always better. CUTLASS, in the sentence that follows its praise of large tiles: "However, large threadblock tiles may not match the dimensions of the problem well." If the result is small, a few large tiles make a few blocks, and a few blocks cannot fill a device. "For small problems, however, there are too few threadblocks to efficiently occupy the entire GPU."

The remedy, when the result is small and the sum behind each element is long, is to divide the long sum among several blocks, each taking a stretch of it, and to add their partial results afterwards. The name is **split K**, K being the letter the trade gives to that third dimension. You will recognise what the adding afterwards is. It is a reduction, our last chapter's subject, turning up inside the multiplication. And you will recognise the question it raises, about the order of a floating-point sum. cuBLAS answers it in its documentation: "When this type of algorithm is chosen by the cuBLAS heuristics or explicitly by the user, the results of each split is summed deterministically into the resulting matrix to get the final result."

So a library is not one kernel. It is many, and a rule for choosing among them. On older cards cuBLAS let a caller pick among two dozen numbered algorithms. On the newer, its documentation says, that choice has no effect: the library decides.

One more name, for use next time. On the Hopper generation, which is the H one hundred's, CUTLASS goes a step further, and divides the warps of a block into two kinds: some that only fetch, and others that only multiply, the two signalling one another as buffers fill and empty. It calls this *warp specialization*. I shall not walk it today. It returns next time, and will have its beat there.

### Part Five — Tensor Cores

Everything so far could have been said of the ordinary arithmetic units. Now the special ones.

In our second chapter I read you two figures from the H one hundred's sheet: sixty-seven teraflops for ordinary single-precision arithmetic, and one thousand nine hundred and seventy-nine for half precision on the tensor cores. That second figure is marked, you may recall, as counting sparsity; so this course takes half of it, and says each time that the halving is its own reading. Even halved, it is some fifteen times the ordinary figure. Not all of that is the tensor cores: the numbers are half the size as well. NVIDIA's own table for the A one hundred, the card before, puts its tensor cores at eight times the ordinary units on single-precision numbers, and at sixteen times on half precision. What is a tensor core, that it should do that?

NVIDIA introduced them with the V one hundred, in two thousand and seventeen, and described them then as programmable units for matrix multiplication and accumulation. A tensor core does not multiply two numbers. It takes small matrices whole, multiplies two of them, and adds the product to a third, as one operation. On the V one hundred, by that description, the matrices were four by four. The trade's name for the operation is **matrix multiply-accumulate**, shortened to M M A. I give the four by four as NVIDIA gave it for that card. For later generations I have found no such statement, and shall not make one.

What matters to a programmer is how the thing is addressed, and here our third chapter earns its keep again. The tensor cores are not driven by a thread. They are driven by a warp. The programming guide calls the interface the **warp matrix functions**, which you will see abbreviated W M M A, and says of them: "This requires co-operation from all threads in a warp." In the form of the guide's own example the whole warp, thirty-two threads together, presents a tile of sixteen by sixteen from each input, and receives sixteen by sixteen accumulators.

And where is such a tile kept? In the registers of the thirty-two threads, a piece in each. The guide's word for a tile so held is a **fragment**: "An overloaded class containing a section of a matrix distributed across all threads in the warp." Which thread holds which element? You are not told, and may not ask. "The mapping of matrix elements into fragment internal storage is unspecified and subject to change in future architectures." A kernel loads a fragment from memory, multiplies fragments, stores a fragment back, and never asks which element is where.

Set that beside the hierarchy of the last part, and it fits without a seam. The thread tile, the innermost level, is replaced by the warp's fragments, and the multiplying of every number by every other is done by the tensor cores, in one instruction. The outer levels stay as they were. The guide's own example multiplies one tile in one warp. NVIDIA's tutorial of two thousand and seventeen fetches every tile straight from global memory. They are tutorial kernels again, and what turns one into a library's kernel is the same list as before.

Which precisions? The guide's table has half precision, with accumulators in half or in single; an alternate sixteen-bit format, which NVIDIA writes B F sixteen; double precision; and eight-bit integers. And it has one more, which has consequences for anyone who trains or serves in single precision. It is **TensorFloat thirty-two**, written T F thirty-two. The numbers stay in single precision in memory. At the moment of multiplication each input is rounded to ten bits of mantissa, the significant digits of the number, where single precision keeps twenty-three. The products are formed without further loss. And the sum is accumulated in single precision. NVIDIA's account is that it is exposed only as a mode of operation of the tensor cores, and not as a type. Of the formats themselves, and what each costs in accuracy, there is a chapter to come.

How does a program reach all this? Two ways. It may call the warp matrix functions itself. Or it may call a library, which is what nearly everyone does. Of cuBLAS the documentation says: "It should be noted that the library will pick a Tensor Core enabled implementation wherever it determines that it would provide the best performance."

Now put the tensor cores under the roof, for this is where they bear on our thesis. They do not move a byte any faster. They raise the flat part of the roof, some fifteenfold on my reading of the sheet, and they leave the slope where it was. So the ridge point moves to the right: from twenty operations per byte, for the ordinary units, to about three hundred, which is the figure we carried through the second chapter. The faster the arithmetic, the more intensity it demands before it can be used. In half precision our rule gives the width of the tile over two. To reach three hundred, a square tile would have to be some six hundred wide.

No block holds that. Its accumulators alone would want more than five times the registers that the guide allows a block. The tensor-core kernel in the CUTLASS example — again no card is named, and again I take only the shape — has a thread-block tile of two hundred and fifty-six by a hundred and twenty-eight. The rule, extended at the desk to tiles that are not square, gives it some eighty-five operations per byte. That is short of three hundred. So here the tiles alone do not carry the kernel under the flat. If it is to get there, something else must be holding bytes close.

And I remind you of the qualification of the first part. My bill counts requests. The roof counts journeys. Between them is the L two cache, which the blocks share. A block's band of the first matrix is the very band that its neighbour along the row will ask for. CUTLASS arranges for this on purpose, by choosing the order in which blocks take up their tiles, and gives the reason: "To maximize reuse of data held in the last level cache, CUTLASS defines several functions to affect the mapping of threadblocks to logical partitions of the GEMM problem."

How much of the difference the cache makes up, and on which card, no source I have read measures, and I shall not guess. But the shape of the thing is clear, and it is our thesis in small. The arithmetic got an order of magnitude faster, and every part of the kernel that was about bytes had to get better to keep up.

### Part Six — What Is Left to the Caller

So in what sense is this the solved problem?

In this sense: you will not write this kernel. Somebody has written it. CUTLASS says of its own parts: "When used to construct device-wide GEMM kernels, they exhibit nearly optimal utilization of peak theoretical throughput." Of cuBLAS I have no such sentence to read you; I have a division of my own, which I shall come to. You call it. When a training step multiplies a batch of activations by a matrix of weights; when its backward pass does two more multiplications of like size; when prefill does the same with the tokens of a prompt: that is the kernel that runs. It took a chapter to say what it does. It takes one line to use.

But *solved* is not *finished with*. Three things are left to the caller, and they are the same three for training and for serving.

The first is precision, and it is a switch you may not know you hold. In PyTorch, the use of T F thirty-two for matrix multiplication has been off by default since version one point twelve, and for convolutions it is on. PyTorch's documentation times one multiplication both ways: two matrices of ten thousand two hundred and forty square, on an A one hundred. Sixteen thousandths of a second with the mode on; a hundred and ten thousandths with it off. About seven times faster, it says, with a relative error, measured against double precision, about two orders of magnitude larger. And then it adds a caution, which I give you in substance because it is our second chapter in a sentence: the ratio will differ from one generation of hardware to another, since it depends on such things as the ratio of memory bandwidth to compute.

And here is the division I promised. That multiplication is some two million million operations. Done in a hundred and ten thousandths of a second, with the mode off, that is about nineteen and a half teraflops. And nineteen and a half teraflops is the peak that NVIDIA's table prints for the A one hundred's ordinary single-precision arithmetic. The note does not say how its times were taken, and two figures are a thin thing to divide. But on that showing the library's kernel was at the flat of its roof, which is where the tutorial's kernel could not get.

For training, NVIDIA's own study, of two thousand and twenty-one, reported that every one of the dozens of networks it tried matched its single-precision accuracy. That is the maker's study of the maker's feature, and should be weighed as such. For serving, a model held in single precision is subject to the same flag; one held in half precision is not, and by the default of cuBLAS it has had the tensor cores all along. The point for today is narrower than either. The same call, on the same card, with the same matrices, is one of two different kernels, according to a flag set somewhere else in the program.

The second is reproducibility. Will the same multiplication give the same bits twice? cuBLAS promises it, and the promise is worth hearing whole. "By design, all cuBLAS API routines from a given toolkit version, generate the same bit-wise results at every run when executed on GPUs with the same architecture and the same number of SMs." Count the conditions. The same version of the toolkit, which is to say of NVIDIA's software. The same architecture. The same number of multiprocessors. And the documentation adds a fourth: the guarantee is given while a single stream is active, and with several the library may choose differently.

Change the card, or the version of the toolkit, and a different kernel may be chosen; and if it is built as the CUTLASS kernels are, that means a different tile and a different split, and so a different order of addition. Our last chapter said what follows from that. Nothing is wrong. But a result that differs in its last bits between two machines is not evidence of a fault, and it is as well to know so before the day one goes looking.

The third is shape, and it is the largest. Everything in this chapter worked by one device: bring a byte once, and use it many times. The tile of sixteen used each byte sixteen times. That needs a multiplication with many uses in it, which is to say one that is large in all three of its dimensions. Not every multiplication is. The documentation of cuBLAS, advising on many small matrices, concedes that even with millions of them one will not reach the rate of one large one.

And the case that matters most to us we met in the second chapter. In a decoding step for a single request, each weight of the model is read once and used once. There is nothing to reuse. No tile, of any width, held on any shelf, can raise the intensity of a job that uses each byte once. That multiplication is not solved by anything in this chapter, and cannot be. It is helped only by being given more to do with each byte, which is to say more requests in the batch.

So that is what *solved* leaves. The multiplication that is large and square is solved. The one that is thin is at the mercy of the memory. And everything that is not multiplication, which was our last chapter's subject, is not touched at all.

### The Bill

Three kernels, one arithmetic. Two matrices multiplied is a fixed number of multiplications and additions, and none of the kernels we billed did one more or one fewer.

The careless kernel, in single precision, asked memory for eight bytes for every two operations: an intensity of one quarter. The tutorial's tiled kernel, with a tile sixteen wide, used each byte sixteen times: an intensity of four. It needs two barriers a round: the first so that nobody reads a tile half loaded, the second so that nobody loads over a tile still in use. The rule is the width of the tile over four in single precision, and over two in half. With one thread to each element the tile can be no wider than thirty-two, and the intensity no better than eight. The H one hundred, for that arithmetic, wants twenty, by my division. So the tutorial's careful kernel is still memory bound. The library's kernel, on the shape that CUTLASS prints, has a tile of a hundred and twenty-eight, which by the same rule is thirty-two, and would be past that ridge.

It got there by tiling three times over, once for each place where bytes can be held. A thread-block tile, from global memory into shared memory. A warp tile, from shared memory into registers. A thread tile within the registers, where each thread keeps many accumulators, and multiplies every number it holds of one input by every number of the other. And that had consequences, in a chain. Full registers. Low occupancy. Nobody to hide the waits. And so software pipelining: the next fetch under way during this round's arithmetic, with everything kept twice. Then an epilogue, to write the result out in coalesced order. And for results too small to fill the device, the long sum split among blocks and reduced afterwards.

The tensor cores are driven by the warp, on tiles held as fragments across the registers of its thirty-two threads. They raise the flat of the roof and leave the slope alone. So the ridge point moves out, from twenty to about three hundred; the tiles alone no longer suffice; and the L two cache, shared among the blocks, is called on to do part of the holding. The faster the arithmetic, the more of the kernel is about bytes.

And the debt. From one half to the width of the matrix over three, the road is tiling: bring a byte once, and use it many times. Nobody walks it to the end, because nobody needs to. One walks as far as the ridge point of the machine in hand, and stops.

The caller keeps three things. Precision: whether single-precision numbers may be rounded to ten bits of mantissa on their way through the tensor cores is a flag, and it changes which kernel runs. Reproducibility: the same bits are promised for the same toolkit, the same architecture, the same number of multiprocessors and a single stream, and for nothing wider. And shape: tiling pays only where a byte can be used many times, and a decoding step for one request uses each weight once.

The reading. NVIDIA's programming guide: the section on shared memory, for the two kernels, and the section on warp matrix functions, for the tensor cores. The CUTLASS document "Efficient GEMM in CUDA": short, and the best account I know of what a library's kernel is. The cuBLAS documentation, on reproducibility, on the numerical behaviour of its multiplication, and on tensor cores: three short sections, each worth its minute. NVIDIA's two articles, "Programming Tensor Cores in CUDA nine" and "Accelerating AI Training with NVIDIA T F thirty-two Tensor Cores". PyTorch's note on CUDA semantics, the part on TensorFloat thirty-two. And, for the classical theory, Goto and van de Geijn, "Anatomy of High-Performance Matrix Multiplication", whose first half does for the caches of the host what this chapter did for the shelves of the device.

At the desk you will find the two kernels; one block traced through two rounds of its four moves; each of the two hazards shown under a schedule that exposes it, and under one that hides it; the rule for a tile of any shape, proved; and the careless and the tiled bills set under the two roofs of our second chapter. At the bench there are two labs for the device and two for the pencil. One device lab times three multiplications, the careless, the tiled and the library's, against the device's own measured bandwidth. The other takes out a barrier, and counts what goes wrong.

That is the multiplication. Next time, the kernel this course was heading for from the start. Attention is, on paper, two matrix multiplications with a softmax between them, and you now know that each of the three is solved on its own: two by the library, and one by the single pass of our last chapter. Here is the question to take away. If every part is solved, why did it take a new kernel, written by hand, to make attention fast — and what was wrong with calling the library twice?

Mind where the bytes are, sir.

*— End of Chapter Seven.*

## Episode 8 — Chapter Eight, the first part — Attention as a Kernel

*Warp and Weft — An Audio Course in GPU Programming*

### The Library, Called Twice

Good day, sir.

I left you with a question. Attention is, on paper, two matrix multiplications with a softmax between them. Each of the three is solved on its own: two by the library, and one by the single pass of our sixth chapter. If every part is solved, why did it take a new kernel, written by hand, to make attention fast — and what was wrong with calling the library twice?

Let me first show you that the question is a fair one, because the people who invented the thing expected the library to serve. The paper that introduced the transformer, Vaswani and others, of two thousand and seventeen, compares its attention with an older kind, and says of its own: "While the two are similar in theoretical complexity, dot-product attention is much faster and more space-efficient in practice, since it can be implemented using highly optimized matrix multiplication code."

That was the expectation. Highly optimized matrix multiplication code: the solved problem of our last chapter. And for five years that is how attention was commonly computed. Then, in two thousand and twenty-two, a group at Stanford and Buffalo, Tri Dao and four others, published a kernel that computed the same function, exactly, several times faster, in a fraction of the memory. They called it FlashAttention. It has been rewritten three times since, and I shall take you through all four, because each rewriting is a chapter of this course turned into a decision.

This is the centrepiece, sir, and it is long, so I have cut it in two. In this first part: attention as it was computed, and its bill; the one idea that makes the new kernel possible; the first kernel; its backward pass, which is the half of the story that belongs to training; and the second kernel. In the second part, the two generations that followed, on newer devices, where the trouble turns out not to be the bytes in global memory at all.

Four debts fall due. In our second chapter I said that attention would be brought under the flat part of the roof. In our fifth, that the pattern of the tile would return with considerable ingenuity added. In our sixth, that the online normalizer had a larger use, and that fusion would be the chief instrument of this chapter. And in our seventh, that warp specialization would have its beat. The first three are paid today. The fourth waits for the second part.

### Part One — Attention, Billed

You know the arithmetic, and I name it only to fix the words. There are queries, keys and values. Each is a matrix with one row for every token of the sequence and one column for every dimension of the head. Vaswani's paper says what is done with them in a sentence: "The output is computed as a weighted sum of the values, where the weight assigned to each value is computed by a compatibility function of the query with the corresponding key."

In matrices, three steps. Multiply the queries by the keys: that gives a square matrix of scores, one row for each query and one column for each key. Take the softmax of each row: that gives a square matrix of weights, of the same size. Multiply the weights by the values: that gives the output, which is the size of the inputs again.

Now look at the shapes, because the shapes are the whole trouble. Take the example the FlashAttention paper takes: a sequence of one thousand and twenty-four tokens, and a head dimension of sixty-four. Each input is a thousand and twenty-four by sixty-four. In half precision that is about a hundred and thirty kilobytes. But the matrix of scores is a thousand and twenty-four by a thousand and twenty-four: about two megabytes. Sixteen times the size of an input. And the matrix of weights is as large again. The inputs are small. The output is small. Between them the computation swells to sixteen times their size, twice over, and then shrinks back.

And where do those two large matrices live? The paper sets out the standard implementation as three numbered lines, and I shall give them in its own words, for which you need one translation. The authors call global memory H B M, for high-bandwidth memory, which is the kind of chip it is made of. Line one: load the queries and keys from H B M, compute the scores, write the scores to H B M. Line two: read the scores from H B M, compute the softmax, write the weights to H B M. Line three: load the weights and the values from H B M, compute the output, write the output to H B M.

Count the crossings of the square matrix. Written as scores. Read as scores. Written as weights. Read as weights. Four times across global memory, for a matrix whose only purpose was to be consumed by the next step.

That is what calling the library twice means. Each multiplication, inside itself, is everything our last chapter described: tiled three times over, pipelined, on the tensor cores. But a library's kernel must put its answer somewhere, and the only place two separate kernels have in common is global memory. So the first multiplication writes two megabytes that nobody asked to keep. The softmax, a kernel of its own, reads them and writes two more. The second multiplication reads those. Every part is solved. The traffic is in what passes between the parts.

Let me put a figure on it, and it is my own count from the paper's three lines. In our example the square matrix crosses four times and the small matrices once each: nearly nine megabytes of traffic for one head. The arithmetic is some two hundred and seventy million operations. Divide, and the operational intensity is about thirty operations per byte. For long sequences it settles at half the head dimension: thirty-two. And the ridge point of the H one hundred, we said in our second chapter, is about three hundred.

So there is the debt of the second chapter, with a number on it. Attention, computed by the library called twice, stands a tenth of the way to the ridge. And notice why no cleverness inside the multiplications can help. The first multiplication produces an output as large as its own work: for every sixty-four multiply-adds it must write one number. Its intensity cannot much exceed the head dimension however well it is tiled. The fault is not in any kernel. It is in the seams.

There is worse, and the second FlashAttention paper says it of the same standard implementation: "As most of the operations are bounded by memory bandwidth, the large number of memory accesses translates to slow wall-clock time." Most of the operations: for in practice the softmax is not the only thing between the two multiplications. There is a mask, to stop a token attending to tokens that come after it. In training there is dropout. Each, done as an operation of its own, is another reading and another writing of the square matrix. The first paper draws the time of standard attention as a bar in five segments — multiply, mask, softmax, dropout, multiply — and though the drawing prints no figures, to the eye the two multiplications are the smallest of the five.

And one thing more, which belongs to training alone. To run the step backwards one needs the matrix of weights again. So the standard implementation not only writes it: it keeps it, from the forward pass to the backward pass, for every head of every layer. Two megabytes a head in our small example; and it grows as the square of the sequence. That is the memory of our first chapter's debt, in one of its largest items.

### Part Two — The Softmax a Tile at a Time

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

### Part Three — The First Kernel

Now build the kernel round that idea. The first paper names two techniques, tiling and recomputation, and it carries them out by a third thing you know: fusion, which it calls kernel fusion. Recomputation belongs to the step backwards, and I shall come to it. Fusion first: all five operations of that five-segment bar — multiply, mask, softmax, dropout, multiply — done by one kernel, on tiles, on the chip.

And note, for the other workload, that this forward kernel, without the dropout, is exactly what prefill runs: nothing in it is peculiar to training. Its statement of purpose is one sentence: "Our main goal is to avoid reading and writing the attention matrix to and from HBM." And its statement of principle is another, which might stand at the head of this course: "We argue that a missing principle is making attention algorithms IO-aware — accounting for reads and writes between levels of GPU memory."

The procedure. I give the first kernel as its paper gives it, and I ask you to mark the order of the two loops, because it is not the order you would guess and it did not last.

The cast. Shared memory, of a given size. The queries, keys and values in global memory. And, also in global memory, the three carried things for every query: the partial outputs, the sums and the maxima.

The outer loop is over tiles of keys and values. Load a tile of keys and a tile of values into shared memory. Then the inner loop, over tiles of queries. Load a tile of queries, and with it their carried outputs, sums and maxima. Do the four moves, on the chip. Write the carried outputs, sums and maxima back to global memory. Next tile of queries. And when all the queries have met this tile of keys, the next tile of keys.

How large is a tile? As large as shared memory allows. The paper sets the number of keys in a tile by dividing the size of shared memory by four times the head dimension; my reading is that four small tiles must fit at once, though the paper does not say why four.

What has this bought? The paper proves two things about the traffic, and the second is the one to remember. The standard method's accesses to global memory grow as the square of the sequence. The tiled method's grow as the square of the sequence, times the square of the head dimension, divided by the size of shared memory. Which is the smaller? The square of the head dimension is a few thousand; shared memory, the paper says, holds around a hundred thousand bytes. So the second count is many times the smaller. And read its last clause again: *divided by the size of shared memory.* It is our last chapter's rule in another dress. The more you can hold close, the less you fetch.

And it gives figures. Here I must be careful, because this paper has several speed-ups for several arrangements, and they are commonly quoted for one another. I shall give you one table and its arrangement. On an A one hundred; a model of the size called G P T two medium; sequences of a thousand and twenty-four; forward and backward passes together. Standard attention moved forty point three gigabytes through global memory, and FlashAttention four point four. Standard attention took forty-one point seven milliseconds, and FlashAttention seven point three. And the count of operations *rose*: from sixty-six point six billion to seventy-five point two. More arithmetic; by my division a ninth of the traffic, and a sixth of the time. The paper does not say how it counted the first two of those; the time is a measurement. But if you want the thesis of this course in a single row, sir, that is the row. The paper's caption for it: "HBM access is the primary factor affecting runtime."

Two honest qualifications, both from the paper itself. First, from its appendix: the large gains depend on the mask and the dropout being fused in. At a thousand tokens, by my division of the paper's benchmark tables: with neither, the kernel is about one and a half times as fast as the standard method; with both, more than three times. So tiling and fusion each did part of the work, and the evidence lets you tell them apart.

Second, very little of this was new, and the paper says so. Its kernel began from a fused attention kernel of NVIDIA's own, which they call F M H A, and whose writer the authors thank. The softmax a tile at a time it calls a well-established technique. Even declining to keep the matrix had been done, the year before, by Rabe and Staats, whose paper I have not read: by FlashAttention's account they computed attention in pieces to save memory, and gained no speed by it. What was FlashAttention's own was to do all this for the sake of the traffic and not of the footprint: in one kernel, with the output brought up to date in place, and with the backward pass worked out by hand. To that last I now turn.

### Part Four — The Step Backwards

Training runs every step twice: forwards, to get the output, and backwards, to get the gradients. And the backward pass of attention, done in the standard way, is worse than the forward.

It needs the matrix of weights, which is why the forward pass kept it. And it makes two more square matrices of its own on the way: the gradient with respect to the weights, and the gradient with respect to the scores. Each is written to global memory and read back. By my count of the standard procedure as the paper prints it, that is seven further crossings of a square matrix, besides the keeping.

FlashAttention's backward pass declines all of it, and the manner is the lesson. It does not keep the matrix of weights. It computes it again.

Consider what that means. When the backward pass needs a tile of weights, it has the queries and the keys: they are the inputs, and they are still there. So it multiplies a tile of queries by a tile of keys, again, as the forward pass did. To turn those scores into weights it needs each row's maximum and each row's sum — and those it did keep. Two numbers a row from the forward pass, in place of a whole row of weights. The second kernel keeps one number a row: the maximum plus the logarithm of the sum, which the trade calls the **log-sum-exp**. One exponential then gives each weight directly, with no running maximum and no rescaling, because the answer to the row is already known.

The name for this is **recomputation**. The paper relates it to an older practice, **gradient checkpointing**, in which a network keeps only some of its intermediate results and recomputes the rest; and it says what is different here. Checkpointing, in every implementation the authors knew of, trades speed for memory: you save the memory and you pay in time. Here the recomputation is *faster* than the standard method's keeping. To recompute a tile of weights costs a multiplication on the chip. To read it back costs a journey from global memory. And we know which of those the machine has to spare.

There is one more piece of craft in it, and I mention it because it is the kind of thing that decides whether a tiled kernel is possible at all. The gradient through a softmax needs, for each row, one number that looks as though it requires the whole row of weights at once. The paper shows that this number is equal to a dot product of two rows that are *not* square: the row of the output, and the row of the gradient that arrived from above. Both are the size of the head dimension. So it can be had before the tiles are ever visited, and the kernel never needs a whole row of weights in one place.

Now the bill, honestly. The backward pass has five multiplications where the standard one has four: the fifth is the scores, computed again. So the arithmetic goes up; that was the rise from sixty-six billion to seventy-five in the table I read you. And is the recomputing kernel faster than every alternative? No, and the authors say so. Against NVIDIA's fused kernel, the one that keeps the matrix, they report: "Generally FlashAttention is slightly faster than FMHA in the forward pass and slightly slower than FMHA in the backward pass." And why: "This is because we do not store the attention matrix in the forward pass and recompute it in the backward pass." Overall the two came out within eight parts in a hundred of each other, on the short sequences where that comparison was made.

So what was bought was not chiefly speed against the best alternative. It was memory. Kept from forward to backward, for each head: one number a row, where there had been a row of numbers a row. In our example, a thousand and twenty-four numbers where there had been a million. By the paper's measurements the whole of attention's memory fell by a factor of about twenty at a sequence of four thousand; and the factor grows with the sequence, since the one grows as its length and the other as its square. That is what let sequences become long. And it is the first instalment on the debt of our first chapter: the memory a training step holds is in large part the things the forward pass keeps for the backward, and here is one of the largest of them, declined.

### Part Five — The Second Kernel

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

### The Bill, So Far

Attention is two multiplications with a softmax between. Between the steps stands a square matrix sixteen times the size of the inputs, in our example, and computed the standard way that matrix crosses global memory four times in the forward pass, and more with a mask and a dropout. The intensity of the whole, by my count, is about half the head dimension: some thirty operations per byte, against a ridge point of three hundred. Each multiplication is solved. The traffic is in the seams, and no library call can remove a seam.

The remedy is to compute the square matrix a tile at a time and never to set it down. What makes that possible is the online normalizer of our sixth chapter with one thing added: beside the maximum and the sum, each query carries its partial output, and when the maximum rises all that is carried is scaled down by one factor. The result is exact.

The first kernel, of two thousand and twenty-two, tiled and fused, and the row its paper prints is the thesis of this course: more operations, a ninth of the traffic, a sixth of the time.

The backward pass does not keep the matrix of weights. It keeps one number a row and computes the weights again: five multiplications where there were four, and a thousand numbers kept where there were a million. Against a kernel that keeps the matrix it is a little slower backwards, and its authors say so. What it buys is memory, and with memory, length.

The second kernel, of two thousand and twenty-three, turned the loops round, which took what each query carries out of global memory and otherwise left that traffic as it was. The carried things now stay on the chip, and one long sequence fills the device; it divided queries and not keys among the warps, so that nothing need pass between them through shared memory; and it removed a multiplication a tile from the part of the kernel that is not multiplication. Its backward pass adds into the queries' gradient atomically, and so is not bit for bit repeatable unless asked to be. By its author's measure it reaches seven tenths of the peak of an A one hundred's tensor cores.

That was the state of things in two thousand and twenty-three, and it is where this first part stops. Then came a device with faster tensor cores, and the same kernel, run on it unchanged, used a third of what the device could do. Here is the question to carry into the second part. If the bytes are where they should be, and the multiplications are on the tensor cores, what is left to be slow?

*— End of Chapter Eight, the first part.*

## Episode 9 — Chapter Eight, the second part — Attention as a Kernel

*Warp and Weft — An Audio Course in GPU Programming*

### What Is Left to Be Slow

Good day, sir.

We stopped in two thousand and twenty-three, with a question. The square matrix of attention no longer travels to global memory: the first kernel saw to that. Nothing passes between warps through shared memory that need not: the second kernel saw to that. The multiplications are on the tensor cores. By its author's measure the second kernel reached some seven tenths of the peak of an A one hundred. And then that same kernel was run, unchanged, on the next generation of device, the H one hundred, and by the reckoning of the paper that followed it used about a third of what the device could do.

If the bytes are where they should be, and the multiplications are on the tensor cores, what is left to be slow?

Let me set the kernel before you again, since everything today is done to it. Each query carries three things from tile to tile: a maximum, a sum, and a partial output. A tile of keys and values arrives, and there are four moves. The scores: the queries multiplied by the keys. The maximum, which may rise. The rescaling: if it rose, what is carried is scaled down. And the tile's contribution: an exponential for each score, added to the sum, and, times the values, to the partial output. Two multiplications, with a softmax between them, a tile at a time.

Two things are left to be slow, and they are the subject of this second part. The first is waiting: on a device whose arithmetic has grown faster, the time a kernel spends doing one thing while another thing could have been under way is no longer small. The second is everything that is not multiplication. You have heard me say that since our first chapter. By the end of today you will have heard the authors of these kernels say it, in a paper of two thousand and twenty-six, in words very near my own.

Two papers, then. FlashAttention Three, by Shah and five others, of two thousand and twenty-four, written for Hopper, which is the H one hundred's generation. And FlashAttention Four, by Zadouri and five others, of March two thousand and twenty-six, written for Blackwell, the generation after. And one debt, left over from our seventh chapter: warp specialization, which I named there and promised to walk.

### Part Six — A Device with Specialists

Begin with what Hopper has that the A one hundred had not, as the third paper describes it. I take the description from the paper; where it gives figures for the hardware they are its authors' figures and not the maker's, and I shall say so each time.

The device has two specialists. One you know: the tensor cores, which do matrix multiplication and nothing else. The other is new to us. It is called the **Tensor Memory Accelerator**, T M A for short, and it is a unit whose whole business is copying tiles between global memory and shared memory. A thread asks it for a copy, and the unit does the copying. The thread does not.

And both specialists, on this generation, are **asynchronous**. The word is the centre of the paper, so let me fix it. A synchronous operation is one you wait for: the thread issues it and stands still until it is done. An asynchronous operation is one you start. The thread issues it and goes on to something else; later, when it needs the result, it asks whether the result is ready, and waits only if it is not. Until Hopper, the paper says, a multiplication on the tensor cores was of the first kind. On Hopper it is of the second, and so is a copy by the T M A.

One more piece of furniture. On Hopper the tensor cores are driven not by one warp, as in our last chapter, but by four warps together, a hundred and twenty-eight threads. The paper calls that a **warpgroup**, and you will need the word.

Now see what the second kernel was doing on such a device. As the third paper tells it, it was written for a machine on which every thread took its turn at everything: load a tile, wait at the barrier, multiply, do the softmax, load the next. On a device with specialists that can be started and left, a kernel so written leaves the specialists idle for much of the time. The paper's diagnosis is that the second kernel keeps to a simplified, synchronous model, and makes no use of asynchrony in its design. Its figure for the result: thirty-five parts in a hundred of what the H one hundred's tensor cores could do, where an optimized multiplication, it says, reaches eighty or ninety.

So the third kernel changes no byte's journey and saves no operation. What it changes is *when* things happen. That is a new kind of improvement for us, and it needs a new arrangement of the block.

### Part Seven — Warp Specialization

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

### Part Eight — The Exponential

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

### Part Nine — Asymmetric Scaling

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

### Part Ten — Four Generations, One Lesson

Set the four side by side, as four changes to one bill.

The kernel of two thousand and twenty-two changed the bytes: the square matrix stopped travelling to global memory. That is our second chapter and our fifth.

The kernel of two thousand and twenty-three left those bytes alone. It removed traffic through shared memory between warps, it filled the idle multiprocessors, and it took one operation a tile out of the part that is not multiplication. That is our third chapter and our seventh.

The kernel of two thousand and twenty-four moved nothing fewer times and computed nothing less. It changed when: loads under arithmetic, the exponentials of one warpgroup under the multiplications of another. That is our fourth chapter's lesson, that waiting is the cost, carried inside a block.

And the kernel of two thousand and twenty-six found that on a device whose tensor cores had doubled again, the bill was led by shared memory and by the exponential; and it reduced those. That is our sixth chapter.

Now the figures by which each paper judged itself. Seven tenths of the peak, on an A one hundred. Three quarters, on an H one hundred. Seven tenths, on a Blackwell card. Each is its authors' best case against a peak of their own stating, and they are not to be compared too closely. But look at the pattern and not the decimals. The fraction did not rise. Twice the tensor cores were made faster, and twice the kernel had to be rebuilt merely to stay where it was. That, I think, is the true meaning of the word I used in our last chapter. A problem on this machine is not solved once. It is solved again for each device, by attending each time to whatever the faster arithmetic has left behind.

And notice who solves it. The first kernel began from one of NVIDIA's. The third had NVIDIA's closed kernel to beat. Some of the fourth's techniques went into NVIDIA's library with its authors' help. In PyTorch you need not choose among them: one function computes attention, and its documentation lists the second FlashAttention as one of the implementations it will select for you. So attention, too, has become a thing you call. It took four papers.

Where do the two workloads stand in all this? Training has been in every part of it: the backward pass is half of each paper, and it is the half with the memory in it and the half with the atomics. For inference, prefill is the forward kernel exactly as I have walked it: many queries, a square of scores. Decoding is another shape. One new token is one query: a single row of that square, against all the keys the request has gathered. The package's own record of changes has an entry for exactly that case, and another for keys and values kept in pages, as our fifth chapter described them. And the third paper lists, among the things it had not done, optimizing for inference. That shape, and what a kernel must be handed to serve it, is our tenth chapter.

### The Bill

Attention, by the library called twice, writes a square matrix to global memory and reads it back, twice over: four crossings forward, more with a mask and dropout, and more again backward, where the matrix must also be kept. By my count its intensity is some thirty operations per byte, a tenth of the way to the ridge.

The tiled kernel never sets the matrix down. Each query carries a maximum, a sum and a partial output from tile to tile, and scales them down together when the maximum rises. That is the online normalizer with one thing added, and the result is exact. Backward, the kernel keeps one number a row and computes the weights again: five multiplications for four, and a thousand numbers kept for a million.

Then three rebuildings. Turn the loops round, so that what is carried stays in registers and one sequence fills the device; divide the queries among warps, so that nothing need be reduced through shared memory. Divide the warps themselves, into producers that only fetch and consumers that only compute, with a ring of buffers between; and set two parties of consumers out of step, so that one does its exponentials while the other multiplies. And when the tensor cores double again: move the accumulators out of the registers, do part of the exponentials on other units, rescale only when you must; and, backward, cut the traffic through shared memory, which by the authors' reckoning is by then the narrowest place, and halve the atomic additions.

The authors' own measures: seven tenths of the peak, three quarters, seven tenths. The fraction held, and holding it took a new kernel for each device. The faster the arithmetic, the more of the kernel is about everything else.

And the costs, which the papers state and which I have tried not to hide. Recomputing is more arithmetic. Against a kernel that keeps the matrix, the first FlashAttention was a little slower backwards. The queries' gradient is summed atomically, and is repeatable to the bit only at a price. The pipeline of three stages ran slower than that of two: it wanted more registers, and the compiler would not overlap what was meant to overlap, for reasons its authors could not give.

The reading. Dao, Fu, Ermon, Rudra and Re, "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", of two thousand and twenty-two: read the third section and the second appendix, which has the backward pass. Dao, "FlashAttention Two: Faster Attention with Better Parallelism and Work Partitioning": fourteen pages, and the clearest of the four. Shah and others, "FlashAttention Three: Fast and Accurate Attention with Asynchrony and Low-precision", for warp specialization and the two overlaps. Zadouri and others, "FlashAttention Four: Algorithm and Kernel Pipelining Co-Design for Asymmetric Hardware Scaling", for the roof drawn of units and not of memories. And two pages of Vaswani and others, "Attention Is All You Need", for the function itself.

At the desk you will find the bill of the standard method; the recurrence of the tiled softmax, proved exact, in the form each kernel uses, with the misprint in two of the papers pointed out; the backward pass derived, with the step that spares it a whole row of weights; the ring of buffers traced, and the two parties out of step drawn; and each generation's change set down as a change to the bill. At the bench there are three labs for the device and two for the pencil. One device lab computes attention both ways, the library called twice and a tiled kernel of our own, and weighs what each keeps. One runs the step backwards, recomputing, and counts how many different answers the atomic additions give. One times a production kernel through PyTorch. The pencil labs walk the recurrence on eight numbers, and reproduce the later papers' arithmetic from their own figures.

That is attention. Next time we stay with training, and widen the question that the backward pass raised. Attention declined to keep its largest intermediate, and computed it twice. But a training step keeps a great deal else from its forward pass to its backward. Here is the question to take away. What must the forward pass keep, what does the keeping cost, and when is it cheaper to compute a thing twice than to remember it?

Mind where the bytes are, sir.

*— End of Chapter Eight, the second part.*

## Episode 10 — Chapter Nine — The Step Run Backwards

*Warp and Weft — An Audio Course in GPU Programming*

### What the Forward Pass Owes

Good day, sir.

I left you with a question. Attention declined to keep its largest intermediate, and computed it twice. But a training step keeps a great deal else from its forward pass to its backward. What must the forward pass keep, what does the keeping cost, and when is it cheaper to compute a thing twice than to remember it?

This is the chapter that belongs to training outright, and two debts fall due in it, both of long standing. In our first chapter I asked why training holds so much, and promised to account, byte by byte, for what a training step holds. And in our second I billed the optimizer's update, the line of the loop that looks cheapest, at one sixth of an operation per byte, in its plainest form, and promised to price it properly when we took the step apart.

So let us take the step apart. It does, as PyTorch's own tutorial writes it, four things. Run the model forward on a batch. Compute the loss and run it backward. Take the optimizer's step. Clear the gradients. I shall go through them in that order, and ask of each the two questions this course always asks: how many bytes move, and how many are held.

And since this course keeps its two workloads level, I shall stop on the way to say what inference does *not* keep; for the difference between the two is precisely the subject.

### Part One — What Must Be Kept

Begin with why anything is kept at all.

The backward pass computes, for every weight, how the loss would change if that weight changed. It does this by the chain rule, working from the loss back toward the input, one operation at a time, in the reverse of the order in which the forward pass performed them. PyTorch's machinery for this is called **autograd**, and its documentation describes it as a reverse automatic differentiation system; the older literature says the **reverse mode** of automatic differentiation. While the forward pass runs, autograd writes down each operation performed, and the backward pass walks what was written, from the end to the beginning. The documentation calls the thing written a *graph*; it is no relation of the CUDA graph of our fourth chapter, and I shall not lean on the word.

Now here is the difficulty. To pass a gradient back through an operation, you generally need to know something about what that operation did on the way forward. The documentation says so in a sentence: "Some operations need intermediary results to be saved during the forward pass in order to execute the backward pass." And it gives two examples, which between them are the whole pattern. To go backward through a squaring you need the number that was squared: so the squaring saves its *input*. To go backward through an exponential you need the exponential itself: so that operation saves its *output*. PyTorch's name for the things so held is **saved tensors**. The field's commoner name, when the things are the intermediate results of a network's layers, is **activations**.

So each operation keeps what its own backward will need: its input, or its output, as the case may be. Not everything; but, as we shall see, most of what is large.

Take the operation that matters most, the linear layer of our second chapter: the activations of some tokens, multiplied by a matrix of weights. What does its backward pass consist of? NVIDIA's guide to such layers answers in a sentence I could not improve: "Forward propagation, activation gradient computation, and weight gradient computation are directly expressed as matrix-matrix multiplications."

Three multiplications, then, and let me give each its operands. Forward: the layer's input, times the weights, gives the layer's output. Backward, the first: the gradient arriving from above, times the weights, gives the gradient to pass further down. Backward, the second: the layer's *input*, times the gradient arriving from above, gives the gradient of the weights. That last is the one the optimizer wants. And look at its first operand. The layer's input. A thing the forward pass had finished with long ago.

So the input of every linear layer must be kept, from the moment the forward pass uses it until the moment the backward pass returns to that layer. And the layers nearest the input wait longest.

How large is the thing kept? Take the layer of our second chapter. Four thousand wide; a batch of thirty-two sequences of some two thousand tokens, which is sixty-five thousand tokens at once. The weights, in half precision, are thirty-two megabytes. The layer's input is sixty-five thousand tokens, each four thousand numbers: about half a gigabyte. Sixteen times the weights. And the ratio is no accident: it is the number of tokens divided by the width of the layer. When the tokens in the batch equal the layer's width, the thing kept is as large as the weights. With sixteen times as many, sixteen times as large.

That is one layer. A model is a stack of them, and each keeps its own. The authors of the Reformer paper, of two thousand and twenty, set down the consequence for a transformer in a sentence: "Memory in a model with N layers is N-times larger than in a single-layer model due to the fact that activations need to be stored for back-propagation."

And notice what the kept activations depend on, and what they do not. They grow with the batch: twice the tokens, twice the bytes. The weights do not grow with the batch at all. So as the batch is raised, one of these quantities stays where it is and the other climbs, until the device is full. That is why, in training, memory sets the size of the batch, and arithmetic does not. I have looked for a maker's own measurement of the proportions for a transformer — so much activations, so much weights — and found none. What I have given you is the arithmetic, which is mine, and the authors' sentence.

Now the arithmetic's other half, briefly, because our second chapter did it. The backward pass of the layer is two multiplications of the same shape as the forward one. So it is twice the operations; the authors of a paper I shall come to count it as so many operations forward and twice as many backward. And each of the three has the intensity our second chapter found: about two thousand operations per byte, well past the ridge point, under the flat. The heavy part of a training step waits for arithmetic, forward and backward alike. Its trouble is not the bytes that move. It is the bytes that are held.

One more thing about the holding, and it is a matter of timing. When is the memory at its greatest? Not at the end of the step. Through the forward pass each layer adds what it keeps, and the total climbs. The backward pass then walks down again, and as it finishes with each layer it lets that layer's kept things go. PyTorch's own account of a memory trace describes the shape: "When looking at the peaks, it is easy to see the rise of memory in the forward pass and the fall during the backward pass as the gradients are computed." So the peak, I conclude, is at what I shall call *the turn*: the instant the forward pass ends and the backward begins. A step that runs out of memory for what it keeps runs out there.

### Part Two — What Inference Does Not Keep

Now set inference beside that, and the difference is one sentence long. Inference has no backward pass. So nothing need be kept for one.

A layer's input, in inference, is finished with as soon as the layer's output exists. Its memory can be handed straight to the next layer's output. However deep a plain stack of layers, the forward pass needs room, by my count, for about two activations at a time: the one being read and the one being written. Chen and three others, in a paper of two thousand and sixteen to which I shall return, put the two cases side by side in the language of the trade. For prediction, they say, reusing memory in this way can usually bring the cost from one that grows with the number of layers down to nearly a constant. For training, the same reuse helps only by a constant factor. There is the first chapter's debt in its barest form. For its backward pass, training holds in proportion to the depth. Inference, having none, does not.

One thing inference in decoding does keep at every layer, and it must not be confused with any of this: the K V cache of our fifth chapter. That grows with the depth too. But it is kept for the next token, not for a backward pass, and it is our next chapter's business.

But the framework must be told, and here there are three switches, of which the third is commonly taken for the first.

The first is the one that matters. By default PyTorch assumes that a backward pass may follow, and keeps. Its tuning guide: "PyTorch saves intermediate buffers from all operations which involve tensors that require gradients." And then: "Typically gradients aren't needed for validation or inference." To say so, one wraps the forward pass in what the documentation calls **no-grad mode**. Nothing is then recorded, nothing is saved, and the documentation says in so many words that memory consumption is reduced.

The second is **inference mode**, which the documentation calls the extreme version of the first. It does all that no-grad mode does and skips some further bookkeeping besides. What it claims for that is speed, and it names a drawback: what is computed in inference mode cannot afterwards be used in anything autograd is to write down. The claim about memory belongs to the first switch.

The third is not a switch of this kind at all, and its name misleads everybody. A model has an **evaluation mode**, which is what one sets before validating. The documentation is blunt: "Evaluation mode is not a mechanism to locally disable gradient computation." And it adds, with some weariness: "It is included here anyway because it is sometimes confused to be such a mechanism." What evaluation mode does, the same page says, is change how certain layers behave, such as dropout. It disables no keeping. A model in evaluation mode, run without the first switch, saves all that a training step would save, for a backward pass that will never come. And the converse holds: the page on inference mode warns that it does not set evaluation mode for you. You want both. Evaluation mode for right answers; no-grad mode for the memory.

And one case stands between training and inference, and is worth a sentence because it catches people. Suppose most of a model's weights are frozen, and only a few small added matrices are trained: the arrangement called LoRA, for low-rank adaptation. The frozen weights need no gradients, no optimizer state. Has the memory of training gone? NVIDIA's guide to its training framework, NeMo, says not: it describes that arrangement as one which has frozen parameters but, in its words, "significant activation memory demands". The reason, as I read it, is plain enough. The gradient must still travel down through the frozen layers to reach what is being trained, and so the activations must still be kept. Freezing a weight spares you its gradient and its optimizer state. It spares you the activations only where no gradient has to pass.

### Part Three — Compute It Twice

So the activations are large, they grow with the batch and with the depth, and the peak is at the turn. What can be done?

Our last chapter met the answer in one particular case, and gave you its name: recomputation. Attention declined to keep its square matrix, kept one number a row, and computed the matrix again. The general form of that is older than any of this, and PyTorch's documentation states it in a sentence: "Activation checkpointing is a technique that trades compute for memory." The name in PyTorch is **activation checkpointing**; our last chapter gave you the older name, gradient checkpointing; they are one idea.

Chen and his colleagues, who gave it as a general method for deep networks — it had been used, they say themselves, in particular cases before — state it thus: "In order to further reduce the memory, we propose to drop some of the intermediate results, and recover them from an extra forward computation when needed."

Let me walk their procedure, for a plain stack of layers.

The cast. A stack of sixteen layers, one after another. Divide it into four **segments** of four layers each: segments of layers this time, not of bytes. And a *store*, in which activations may be kept.

The forward pass. Run the first segment, all four layers. Of everything computed, keep one thing only: the activation that entered the segment. Run the second segment; keep what entered it. And so on. The activations so kept are called **checkpoints**. At the top, the store holds four checkpoints, one for each segment, where the ordinary method would hold seventeen activations: the input, and what each of the sixteen layers made of it.

Now the turn, and the backward pass, which takes the segments in reverse.

Take the last segment. Fetch from the store the activation that entered it. Run its four layers forward *again*, and this time keep everything. Now this one segment is in the condition the whole network would ordinarily be in: all its activations are to hand. Run the backward pass through its four layers. Then let those four activations go.

Take the third segment, and do the same: its input from the store, forward again keeping everything, backward through it, release. Then the second. Then the first.

Count what was held at the worst moment. Four checkpoints in the store, and four more for the segment in hand. Eight, where there were seventeen.

And what did it cost? Every layer was run forward twice: once on the way up, once again when its segment's turn came. One extra forward pass, and nothing else.

Now the two pieces of arithmetic, and both are short.

How many segments? The store holds as many checkpoints as there are segments. The segment in hand holds as many activations as it has layers. Try it on our sixteen. Two segments of eight: two in the store and eight in hand, ten. Four segments of four: four and four, eight. Eight segments of two: eight in the store and two in hand, ten again. Too few segments, and the segment in hand is long. Too many, and the store is full. The sum is least where the two are equal, and that is where the number of segments is the square root of the number of layers. Sixteen layers: four and four. A thousand and twenty-four layers: thirty-two and thirty-two, sixty-four activations held where there were a thousand. What is kept grows as the square root of the depth, and no longer as the depth.

And what is one extra forward pass, as a fraction of the step? If the backward pass costs twice the forward, as the count of operations says, then the step was three and is now four: a third more. Gomez and others, in a paper I shall name before this part is out, do exactly that sum and get the same third. Then they add what they found in practice: that on a graphics processor the two passes took about equally long, in which case the step was two and is now three, and the price is a half. Chen and his colleagues measured it, for the fuller scheme of their paper, which chooses its checkpoints by search: thirty parts in a hundred more time, for a deep residual network and for a recurrent one, in two thousand and sixteen, on a single card. And NVIDIA's guide to NeMo puts the recomputing of a whole transformer block at about thirty parts in a hundred more computation, without saying on what.

A third more time by count, perhaps a half in practice, for kept activations that grow as the square root. That is the trade in its general form, and it is the answer to *what can be done*.

A word on whose idea it is. Chen and his colleagues did not name it and did not claim to have. They say that the practice of dropping intermediate results was already known, as gradient checkpointing, in the literature of automatic differentiation; they cite Griewank and Walther for it, and thank a colleague for pointing out the connection. And Gomez and others credit the square-root arrangement, in recurrent networks, to Martens and Sutskever, four years before Chen; that paper I have not read. Nor could I reach the paper of Griewank and Walther that Chen cites. But a neighbour of it, by the same two authors, of the year two thousand, contains a sentence that reads strangely well today. They are discussing a computation whose log is too large for main memory and must go to disc, and they observe that keeping within main memory by recomputing "may well speed up the overall calculation, even though the operations count will be formally increased."

In our terms: more operations, and less time, because fewer bytes travel. You heard that in our last chapter, of a graphics processor, with global memory in the place of the disc. It was said of discs a quarter of a century ago.

Which brings me to the last clause of the question I began with. *When* is it cheaper to compute a thing twice than to remember it?

The general trade costs time. But there are things for which recomputing costs almost nothing, and the sources agree on which. PyTorch's tuning guide: "The best is not to store large layer outputs that have small re-computation cost." It names the activation functions: the simple elementwise operations that follow each layer, elementwise meaning that each number of the result is made from the same number of the operand and from nothing else. Chen's paper makes the same choice, keeping the output of the expensive operation and dropping what the cheap ones made of it.

See why, in our own terms. An activation function stands between two layers. What comes out of it is the next layer's input, and that, we have seen, must be kept in any case. The question is whether what went *into* it must be kept as well: two arrays of the same size, side by side. It need not be. Keep one of the two, and when the backward pass arrives, make the other from it: one pass over an array already held, a kernel at the bottom of the slope, and a short one. The thing is large, and it is cheap to make from something kept anyway. Those are the two conditions.

And attention's square matrix met both, by a wide margin. In our example it was sixteen times the size of what it was made from, and remaking it was a multiplication, which is the thing this machine does best. So there the recomputing was not merely cheap: against the standard method it was faster than the remembering.

So here is the rule, and it is this chapter's. *Keep what is small and dear. Compute again what is large and cheap.* Activation checkpointing proper is for when even that is not enough, and its price is a third of the step by count, perhaps a half in practice.

Two cautions from PyTorch's own pages, for anyone who uses the thing. The segment is run twice, and the two runs must do the same; if they differ, the documentation warns, the gradients may be silently wrong. And a segment that contains dropout must be made to draw the same random numbers the second time, which the library arranges by saving and restoring the generator's state, at what it calls a moderate cost in speed.

And one name, for completeness. There is a kind of network built so that each layer's input can be worked out from its output: a **reversible network**. That is the paper of Gomez and others. Then almost nothing need be kept: one layer's worth, and the few layers that cannot be reversed. The backward pass recovers each activation as it goes; exactly on paper, its authors say, and with some accumulated rounding in practice. Its cost in arithmetic, by their count, is the same third. The Reformer I quoted is built so. I name it and pass on.

### Part Four — Gradients, Kept and Added

The backward pass has run. What has it left behind?

For every weight, one number: its gradient. So there is now, standing in memory beside the weights, an array exactly as large as the weights. PyTorch's list of ways to run out of memory puts it in a parenthesis: you will need at least twice the size of the weights, since you also need to store the gradients.

And the gradient has a property that surprises newcomers and is the basis of a useful trick. The backward pass does not *set* the gradient. It *adds* to it. PyTorch's tutorial again: "Gradients by default add up; to prevent double-counting, we explicitly zero them at each iteration." Run two backward passes without clearing between them, and the array holds the sum of both.

That is the fourth thing in the loop explained: clear the gradients, the line PyTorch writes as zero grad. And it is the trick. Suppose the batch you want is too large for the device, because of the activations it would keep. Take it as four smaller batches, one after another. After each, run backward, and do not clear. The gradients of the four add up in place. Then take one optimizer step, and clear. The name is **gradient accumulation**.

Bill it. The activations held at any moment are those of the small batch, a quarter of what the large one would have kept. The array of gradients is the same size whatever the batch: one number a weight. And the optimizer's step is paid once in four passes and not four times. So the memory is that of the small batch, and the gradient is that of the large one; provided each of the four losses is first divided by four, as PyTorch's own example divides it, so that the four sum to the mean. None of PyTorch's pages that I read says this in words; it follows from the construction, and I give it as mine.

Now the clearing itself, which has a small history. To clear an array of gradients, the obvious thing is to write zeros over it: one number a weight, written, at every step. PyTorch's tuning guide advises against that, and recommends that the array be discarded instead. The reasons it gives are ours. To discard writes nothing. And at the next backward pass the framework finds no array to add to. So it *assigns* the new gradient: one write, where there would have been a read of the old gradient, an addition, and a write of the sum. That, the guide says, reduces the number of memory operations. Discarding is now the default, so that the guide's advice has outlived its occasion; and the documentation of the default says: "This will in general have lower memory footprint, and can modestly improve performance."

A modest thing. But notice its kind. A line of the loop that does no arithmetic worth the name was costing a pass over every weight, and the remedy was to move fewer bytes.

### Part Five — The Cheapest-Looking Line

Which leaves the line I promised to price: the optimizer's step.

In our second chapter I took it in its plainest form. Each weight has its gradient multiplied by a small number and subtracted. Two numbers read, one written, at four bytes apiece: twelve bytes. One multiplication and one subtraction. Two operations for twelve bytes: one sixth. That is plain gradient descent — stochastic gradient descent, S G D in PyTorch's list of optimizers — and it is saxpy to the letter. Give it momentum, which keeps one further number for each weight, and by the same count it is twenty bytes and one fifth.

But that is the plainest optimizer there is, and it is not the one I owe you. The one to price is Adam, of Kingma and Ba, or its variant with the weight decay separated, AdamW. So let me bill Adam, as PyTorch's page prints it.

Adam keeps, for every weight, two further numbers of its own, carried from step to step. One is a running average of that weight's gradient; the page calls it the **first moment**. The other is a running average of the gradient's square: the **second moment**. Together they are the **optimizer state**.

The step, for one weight. Read the weight, its gradient, its first moment and its second moment: four numbers. Bring the first moment up to date with the gradient. Bring the second up to date with the gradient's square. Correct each for the early steps. Take the square root of the second. Divide the first by it. Scale, and subtract from the weight. Write back the first moment, the second moment and the weight: three numbers.

Four read, three written: twenty-eight bytes a weight, where plain descent moved twelve. And for arithmetic, by my count of the lines as printed, about fourteen operations, of which one is a square root and three are divisions. So the intensity is about one half. Three times better than one sixth. And set it against the right ridge point. Not the tensor cores' three hundred: a square root and a division are no business of theirs. This is work for the ordinary arithmetic units, whose ridge point on the H one hundred, you recall from our seventh chapter, is twenty. One half against twenty: forty times short. The optimizer's step is memory bound, whichever optimizer. The second chapter's debt is paid with a correction: not one sixth for Adam, but one half; and the conclusion stands.

That is if the step is done well. Is it?

Here I can tell you what PyTorch's own documentation says of its own implementations, and it is our sixth chapter on fusion, in the maker's words. There are three ways the library may run an optimizer's step. The plainest, which the page calls the for-loop, goes through the model's arrays of weights one at a time, doing the update, in the page's phrase, in big chunks of computation. The second, which the page calls **foreach**, gathers all the arrays and performs each operation across all of them at once, which saves many launches. The third, which it calls **fused**, does the entire update for a weight in one kernel. The page's own image: "We can think of foreach implementations as fusing horizontally and fused implementations as fusing vertically on top of that."

You know why the third must win. The tuning guide says it for us: "Typically, pointwise operations are memory-bound; PyTorch eager-mode initiates a separate kernel for each operation, which involves loading data from memory, executing the operation (often not the most time-consuming step), and writing the results back to memory." Pointwise is their word for elementwise. Eager mode is PyTorch run in the ordinary way, an operation at a time. Now take Adam a printed line at a time, each line a kernel of its own, and by my count the same step moves fifty-six bytes a weight and not twenty-eight: every intermediate result written to global memory by one kernel and read back by the next. The same arithmetic, twice the traffic. And for a kernel on the slope, the roof says that twice the traffic is twice the time. That is a model of an unfused step, and mine. What PyTorch's own two unfused forms launch, I have not read.

Now which of the three does PyTorch use, if you say nothing? Not the fused one. On the device it takes the second. The documentation is candid about the reason: "Why not fused? Since the fused implementation is relatively new, we want to give it sufficient bake-in time." So the fastest form of the cheapest-looking line is something you must ask for. And the form you get by default has a price of its own, which the same page states. In running each operation across all the weights at once, it holds intermediate results the size of all the weights. So at its peak it needs about one more copy of the weights in memory than the for-loop does.

Stop on that, sir. The cheapest-looking line of the loop, in its default form, briefly wants another array as large as the model. On a device that is nearly full, that may be the line it dies on.

And how full is the device before any of this? Add up what *stands*, whatever the batch. The weights. And Adam's two moments, as large again twice. Three arrays the size of the model, there from the second step to the last. The gradients make a fourth; but under the default clearing they come and go, discarded after each step and made afresh in the backward pass, as the activations are let go. So count at two moments. At the turn: three arrays, and every kept activation. At the optimizer's step: all four, and by default about one more. A model of a billion weights in single precision is four gigabytes. To train it with Adam, by my count, twelve stand through the forward pass, and sixteen, briefly twenty, are wanted at the step. The model of eight billion weights that our second chapter decoded with, if it were held in single precision and trained with Adam, would want ninety-six gigabytes standing and a hundred and twenty-eight at the step, and would not fit an eighty-gigabyte card either way. Kingma and Ba wrote of their method that it "has little memory requirements", and beside the method they set it against, whose memory grew with the number of batches, that was true. It is two arrays the size of the model, of its own.

A caution on my own sums, since I have counted two ways. In Part One the weights were two bytes a number, as in our second chapter; here they are four. Both occur at once. Under what PyTorch calls automatic mixed precision, the model and the optimizer are kept in single precision, and the multiplications of the forward pass are run in half. So, as I read its pages, the kept activations are two bytes a number, and everything that stands is four. On that footing our layer's kept input is eight times its weights and not sixteen, and the argument is unchanged. The formats, and why one would mix them, are our eleventh chapter's.

And the optimizer's state arrives late, which is a trap of its own. PyTorch's account of a memory trace remarks that the state is allocated after the first step, and stays for the rest of the run. So a run that survives its first step has not yet shown you its full demand. It may fail on its second.

One figure for the time, which is a floor and not a forecast. For a model of a billion weights, Adam's step done in one kernel moves twenty-eight gigabytes. At the H one hundred's printed bandwidth that cannot take less than about eight thousandths of a second. Done a line at a time: about seventeen. Whether that matters depends on how long the rest of the step takes, and here is the second chapter's debt paid in full: the line priced within the step. By my count, and roughly: that model, on our batch of sixty-five thousand tokens, does six operations for every weight and every token, forward and backward together, and under the flat of the H one hundred's roof that cannot take less than about four tenths of a second. Beside that, eight thousandths is two parts in a hundred. But give it a batch of a thousand tokens, and the multiplications' floor falls to six thousandths. The cheapest-looking line is then as long as all the rest of the step.

### The Bill

A training step does four things: forward, backward, the optimizer's step, the clearing of the gradients.

What moves. Forward and backward through a layer are three multiplications of one shape, the backward pass twice the forward's operations, all under the flat part of the roof. The optimizer's step is on the slope: one sixth of an operation per byte for plain descent, about one half for Adam, by my count, against a ridge point of twenty; twenty-eight bytes a weight in one kernel, which PyTorch calls fused and which must be asked for; fifty-six, on my model, if each line is a kernel of its own. The default, foreach, the page ranks between the for-loop and the fused. The clearing, done by discarding, moves nothing.

What is held, through the step. Each operation keeps what its own backward will need: its input or its output. For a linear layer, its input; and the input is larger than the weights by the tokens in the batch over the layer's width. Sixteen times, in our example. It grows with the batch and with the depth, it peaks at the turn from forward to backward, and it is why memory, and not arithmetic, sets the batch. Gradient accumulation is the way round: several small batches, their gradients added in place, one step; the memory of the small batch, and the gradient of the large.

What stands, whatever the batch. The weights; and for Adam two moments, as large again twice. Three times the model through the forward pass. The gradients make it four at the optimizer's step; and there, by default, about one copy more. That is the first chapter's debt, settled: what moves, what is held, what stands.

What inference does not keep: any of it. No backward pass, no saved activations, no gradients, no state. What it does keep, the K V cache, it keeps for the next token, and that is next time's matter. But all this only if the framework is told so, and the switch is no-grad mode, not evaluation mode. Set both.

And the remedies, which are one idea in three sizes. Keep what is small and dear; compute again what is large and cheap. Of the two arrays on either side of an activation function, keep one and compute the other again. Attention's square matrix is large and cheap: compute it again, and gain time by it. And when that is not enough, activation checkpointing: keep one activation in every few layers, a checkpoint, and compute the rest again. Kept activations as the square root of the depth, for a third more time by count, perhaps a half in practice.

The reading. PyTorch's note on autograd mechanics, the parts on saved tensors and on the modes: short, and it disposes of the three switches. The page on checkpointing, and the tuning guide, which says, in a paragraph apiece, half of what this chapter says. Chen, Xu, Zhang and Guestrin, "Training Deep Nets with Sublinear Memory Cost". Griewank and Walther, "Optimal program execution reversal", for the literature the idea came from. Gomez and three others, "The Reversible Residual Network", for the count of what recomputing costs. Kingma and Ba, "Adam: A Method for Stochastic Optimization": read the algorithm, which is seven lines in its loop. And the first page of Kitaev, Kaiser and Levskaya, "Reformer", for a transformer's memory done as arithmetic by its authors.

At the desk you will find one layer's forward and backward with their two bills; the count of what is kept; the checkpointed stack walked, with its square root; and the optimizer's step billed for each optimizer, in one kernel and in several. At the bench there are three labs for the device and two for the pencil. One runs a stack of layers three ways: keeping, checkpointing, and as inference would. One runs the optimizer's step as kernels against the device's own bandwidth. One asks PyTorch itself what it saves. The pencil labs do the bills, and count the checkpoints.

That is the step run backwards: keep what is small and dear, and compute again what is large and cheap. Next time we turn to the other workload, and to the shape of attention that our last chapter left for later. In decoding, each request brings one new query, and a context of its own length, kept in pages that may lie anywhere. Here is the question to take away. Sixty-four requests, sixty-four different lengths, one kernel. What is that kernel handed, so that nobody's context need be padded to the longest?

Mind where the bytes are, sir.

*— End of Chapter Nine.*

## Episode 11 — Chapter Ten — One Query, Many Contexts

*Warp and Weft — An Audio Course in GPU Programming*

### Sixty-Four Lengths

Good day, sir.

I left you with a question. Sixty-four requests are being decoded together. Each brings one new token. Each has a context of its own length, kept in pages that may lie anywhere. One kernel must serve them all. What is that kernel handed, so that nobody's context need be padded to the longest?

It is a short chapter, because the answer is short. But five debts fall due in it, from five earlier chapters, and I shall name each as it is paid. And since the last chapter belonged to training, this one belongs to inference; training will come in as the contrast, for the two workloads answer this question differently, and the difference is instructive.

### Part One — One Query

Begin with the shape of the work, which our eighth chapter gave in a sentence and left for now.

In decoding, each request has exactly one new token at each step. That token is one query. It must be scored against every key the request has stored, the scores passed through a softmax, and the stored values averaged by the result. One row of the square of our eighth chapter, where prefill and training computed the whole square. The documentation of vLLM's own kernel puts it plainly: "Since this kernel is a single query attention kernel, each sequence only has one query token."

Now bill it, as this course bills everything. One query: for each head, a row of numbers. A context of some length. For every token of that context, the kernel reads a key and a value. Each number of the key is multiplied and added once, for the score. Each number of the value is multiplied and added once, for the output. Two operations on a number; and in half precision a number is two bytes. So, by my count, about one operation for every byte. And notice what that figure does not depend on. Not on the length of the context: twice the context is twice the bytes and twice the operations. Not on the size of a head. And not on the batch.

That last is the point. In our second chapter a batch lifted the linear layers up the slope of the roof, because sixty-four requests share one reading of the weights. Attention has no weights to share. Every request reads its own stored context, and nobody else's. The makers of FlashInfer, the attention library that several engines now use, say it in a clause: "the operational intensity of attention kernels is irrelevant to batch size". And the reason is given by the authors of the engine called Orca. Their paper proposed scheduling requests a step at a time, so that a request may join or leave between any two tokens; **iteration-level scheduling** is their name for it, and others say **continuous batching**. Their sentence: "Since the Attention operation is not associated with any model parameters, applying batching to Attention has no benefit of reducing the amount of GPU memory reads by reusing the loaded parameters across multiple requests."

So, to set it under the roof: one operation per byte. And mark that this is not the *one* of our second chapter. That was the linear layer's: one token through the weights, which sixty-four requests make sixty. Attention's one is counted otherwise, and sixty-four requests leave it at one.

Against which ridge point? Not the tensor cores'. A single query is a vector, not a matrix, and FlashInfer's paper says that for a query of one it uses the ordinary arithmetic units, the tensor cores, it says, wanting sixteen rows at the least. The ordinary units' ridge point on the H one hundred is twenty, as our seventh chapter found. One against twenty. Decode attention, in this plain case, is memory bound, twenty times over, and no batch will lift it.

One qualification, and a name you will meet. Most models now let several query heads share one head of keys and values: **grouped-query attention**. By the same count a group of eight stands at about eight, still short of twenty; yet the FlashInfer authors found the ordinary units too slow for that case, and send it to the tensor cores. My figure is the roofline for the plain case. It is not a measurement.

There is the second chapter's debt, and I can now pay it in a figure. I said there that the stored context is traffic which a batch does not share, so that a batched decode step stands further to the left than I had drawn it. Take the model the vLLM authors describe: twenty-six gigabytes of weights, on a card with room for about twelve gigabytes of keys and values. A batch of sixty-four, counting the weights alone, stands by the plain rule at sixty-four operations per byte; I said about sixty. With the cache full and read at every step it stands, by my count, at about forty-three. A third further left. That is the whole step's figure, and the step is mostly linear layers, the tensor cores' work: set it against their three hundred, not against twenty. The context adds bytes in proportion to its length, and almost no arithmetic.

And it is the ninth chapter's debt too. Inference keeps nothing for a backward pass. What it keeps, the K V cache, it holds not through one step but across all of them; it grows by a token at every step; and all of it is moved at every token.

### Part Two — The Obvious Way

Now the difficulty in the question. The contexts are of sixty-four different lengths, and an array on this machine is a rectangle.

The obvious remedy is **padding**. Find the longest. Make every other as long, by filling its tail with tokens that mean nothing. Now there is a rectangle, and with it goes a second array, the **attention mask**, of ones and zeros, to say which positions are real.

Two things can be padded so, and they are billed differently. Pad the stored context, and the padding is memory *held*: our fifth chapter counted that. Pad the tokens passing through the layers, and the padding is *computed on*. Training pads the second kind, and training is where the cost is plainest.

Look at how PyTorch's documentation writes attention out. Every score of the rectangle is computed, real or padding. Then, where the mask forbids, an infinitely negative number is added, so that the softmax gives that position nothing. In the form the documentation writes out, the mask does not shorten the work. It cancels work already done. And the linear layers before and after know nothing of masks at all: every padded token goes through every multiplication.

So in training the padding is computed on, and the remedy there is to have less of it. The Hugging Face library has a setting that groups examples of nearly the same length into the same batch, and its documentation says what for: "to minimize padding and be more efficient". The reasoning, in my words: group by length, and the longest of each batch is close to the rest. In training that pays. Hold on to that, for I shall claim presently that at decode it does not.

Now serving. The vLLM authors state the case against padding in one sentence: "A straightforward batching technique would pad the inputs and outputs of the requests to equalize their lengths, wasting GPU computation and memory." And NVIDIA, of its own engine for language models, TensorRT-LLM, which offers both a padded mode and what it calls a packed one: "As the packed mode is always more memory-efficient and faster than the padded mode, support for padded mode may be removed in the future."

How much is wasted? Take our sixty-four lengths, and suppose them spread in even steps from very short up to the longest. Then by my count the real tokens fill a shade over half the rectangle. A kernel that read its padding would ask memory for nearly twice the bytes it needed; and this is a kernel that does nothing but wait for bytes.

And there is a worse case, which NVIDIA's page gives in a footnote. The modern engines put requests that are decoding in the same step as requests whose prompts are still being read. A decoding request brings one token. A prompt may bring two thousand. NVIDIA: "Padding sequences in the generation phase, that contain a single token, to the length of the maximum input sequence is inefficient use of resources." By my count, sixty-three single tokens and one prompt of two thousand are two thousand and sixty-three tokens of real work. As a rectangle they are a hundred and twenty-eight thousand. Sixty-two times.

I must not overstate it. It is said that nobody pads, and that is not so. Hugging Face's own routine for generation pads a batch of prompts, on the left, and for a reason of correctness: a language model, its documentation says, "is not trained to continue generation from padding tokens". NVIDIA's padded mode was still there in the release I read. What is true is narrower. The serving engines I have read do not pad the *data*: neither the tokens passing through the layers, nor the stored context. How they avoid it is two arrangements, one for each.

### Part Three — The Batch Laid Flat

The first is for what passes through.

The authors of Orca noticed that almost nothing in a transformer cares which request a token belongs to. A linear layer multiplies each token by the weights. A normalization treats each token alone. Only attention needs to know whose token is whose. So for everything else, drop the rectangle. Lay every token of every request end to end, in one array as long as the sum of the lengths, which their paper describes as being "without an explicit batch dimension". Their name for the arrangement is **selective batching**: batch token by token wherever the operation allows, and let attention alone know of requests. Our sixty-three single tokens and one prompt become one array of two thousand and sixty-three rows, and every row is real work.

FlashInfer's name for an array so arranged, which it takes from an older library, is a **ragged tensor**; PyTorch says jagged, and NVIDIA says packed. And attention, which does need to know where each request begins, is handed one small array more: the **offsets**. Take three requests. The first brings two tokens, the second one, the third four. The offsets are zero, two, three and seven. Request by request, where it starts; and at the end, the total. You have met that array, sir. It is the exclusive scan of the lengths, from our sixth chapter, with the sum appended. The observation is mine; the libraries call it offsets, or cumulative lengths, or an index pointer, and none that I read calls it a scan.

So the tokens that pass through are laid flat, and an array of offsets is handed over. *Do not make the data fit the kernel. Tell the kernel the shape of the data.*

But the stored context is not laid flat, and the reason is in how it changes. A flat array of every request's keys, end to end, would have to be moved along every time a request in the middle grew by a token; and every request grows by a token at every step. FlashInfer's documentation gives the reason in a clause: packing is not efficient there, because the length of each request changes over time. What changes at every step wants a different arrangement. You know it already.

### Part Four — The Table Handed Over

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

### Part Five — Unequal Lengths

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

### The Bill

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

*— End of Chapter Ten.*

## Episode 12 — Chapter Eleven — Sixteen, Eight, Four

*Warp and Weft — An Audio Course in GPU Programming*

### A Weight in Eight Bits

Good day, sir.

I left you with a question. A decode step waits for bytes, so the plainest way to hasten it is to make every number smaller. Suppose a weight is stored in eight bits, in a format for which the engine has no kernel of its own. What happens then?

To answer it I must first pay a debt that is four chapters old. From the second chapter onward I have said *half precision* and *single precision* as though they were sizes of box, two bytes and four, and no more. They are more. Each is a bargain about which numbers can be written down at all; and when the box is made smaller, something is given up, and somebody must decide what.

Training and inference make that decision differently, and this chapter gives a part to each. Training goes first, because its difficulty is the plainer to see.

### Part One — What a Format Gives Up

Our seventh chapter spoke of a number's mantissa. It is one of three fields in which a floating-point number is written. A sign. An **exponent**, which says how large the number is: which power of two it lies beside. And the **mantissa**, the significant digits, which say where between one power of two and the next.

So a format has two properties, and they are bought separately. The exponent's bits buy *range*: how large and how small a number may be. The mantissa's bits buy *precision*: how finely the numbers are spaced. And the spacing is relative: between two and four the steps are twice as large as between one and two, and so on up.

Single precision spends eight bits on the exponent and twenty-three on the mantissa. Its range is enormous, and it keeps about seven decimal figures; that count, and the others like it in this chapter, are my count of the bits.

Half precision, which the trade also writes F P sixteen, has sixteen bits to spend, and spends them thus, in NVIDIA's own statement of it: one for the sign, five for the exponent, ten for the mantissa. About three decimal figures. And a narrow range. Its largest number is sixty-five thousand five hundred and four. Its smallest number of the usual kind is about sixty parts in a million. Below that it keeps a few more, called **subnormal** numbers, which lose precision as they go down, as far as about sixty parts in a billion. Below that there is nothing but zero. From the largest to the smallest is forty powers of two. Keep that figure: forty.

There is another way to spend sixteen bits, and it was the alternate format that our seventh chapter named and left. It is written **B F sixteen**, or in full B float sixteen, and the B stands for brain: brain floating point. It keeps single precision's whole exponent, all eight bits, and has seven bits of mantissa left. A B F sixteen number is a single-precision number with its lower half cut off. By the account of the Intel and Facebook authors who studied it, it began as a way of storing weights to be sent between machines. So it has single precision's range, and a coarser spacing than half: between two and three decimal figures.

You see the trade. Half precision bought precision and went short of range. B F sixteen bought range and went short of precision. And our seventh chapter's T F thirty-two has half's precision and single's range, at the price of not being a way of storing anything.

At eight bits the same choice is made again. Three makers of processors, NVIDIA, Arm and Intel, proposed a pair of eight-bit formats together in two thousand and twenty-two. The pair goes by the name F P eight, and the two are named for how their bits are spent. One is written E four M three: four bits of exponent, three of mantissa. The other is E five M two: five of exponent, two of mantissa. The second, they say, can be viewed as half precision with fewer mantissa bits. The first has more precision and less range: its largest number is four hundred and forty-eight.

And at four bits there is hardly a choice left. One for the sign, two for the exponent, one for the mantissa. I can read you the whole format. Zero; a half; one; one and a half; two; three; four; six. Eight magnitudes, and their negatives. That is all the four-bit float can say.

What does each cost, in one multiplication? I took two numbers of no distinction, a little under one and a quarter and a little under seven tenths, rounded each to the format, and multiplied. The figures are mine, and one pair of numbers is an illustration and not a law. In single precision the product is right to about seven figures. In half precision, and in T F thirty-two, to about one part in two and a half thousand. In B F sixteen, one part in a thousand. In E four M three, two or three parts in a hundred. In E five M two, seven. In four bits, bare, forty parts in a hundred.

That is the seventh chapter's debt, paid as far as arithmetic can pay it. What a format costs a *model* is another matter, and every figure I have for that comes from the format's own makers; I shall say so each time.

### Part Two — Half Precision in Training

Begin with training, and with the sixteen-bit formats. The reason to use them is the reason for everything in this course. Half the bytes held; half the bytes moved; and on the tensor cores, more arithmetic in a second. Training so, with some things kept in single precision, is called **mixed precision**; PyTorch's switch for it is called autocast.

The paper that set out how is by Narang, Micikevicius and nine others, of Baidu and NVIDIA, from two thousand and eighteen. It names three things that may have to be done, and each exists because half precision loses something. I shall take the losses in turn.

The first loss is in the update.

Take a weight whose value is one. Its update, this step, is one ten-thousandth. In half precision, the numbers near one are spaced about a thousandth apart. The update is smaller than half that gap. So one, plus a ten-thousandth, rounds back to one. The update was computed correctly, and it vanished at the addition.

Do it ten thousand times. In single precision the weight has moved from one to two. In half precision, by my count, it is still exactly one. The paper states the threshold: an update may be lost when the weight is some two thousand times larger than it, or more.

The remedy is the paper's first technique, and its name for it is the **master copy**. Keep the weights in single precision. Each step, round them to half precision for the forward and backward passes; but apply the update to the single-precision copy, where a ten-thousandth added to one is not lost. In the paper's own trial, a speech model trained without the master copy ended far worse than with it.

The second loss is in the gradient, and it is a loss of range, not of precision.

Gradients are small. Our ninth chapter passed them backward through layer after layer, and at each layer they are multiplied again. Now recall where half precision ends: about sixty parts in a billion. A gradient smaller than half of that is rounded to zero. Not to something small: to zero, and a zero multiplied onward stays zero. PyTorch's documentation says it in a sentence: "These values will flush to zero ("underflow"), so the update for the corresponding parameters will be lost." The word is **underflow**.

Take one case. A gradient arrives at a layer with the value ten parts in a million. The layer multiplies it by a weight of one thousandth. The true product is ten parts in a billion: under the thirty that half precision needs. In half precision, by my count, it is zero.

Here is the curious thing. Half precision's range is forty powers of two, and the gradients do not need more than that. They need it somewhere else. Most of the range above one goes unused, while the gradients crowd against the bottom. NVIDIA's guide to training with mixed precision makes exactly this point: the range is sufficient, it says, but the gradients may have to be moved into it.

So move them. This is the paper's second technique: **loss scaling**. Before the backward pass begins, multiply the loss by a large number. By the chain rule every gradient in the backward pass is then larger by that same number, without one extra operation along the way. The small ones are lifted clear of the bottom. And when the gradients arrive at the weights, divide the number out again, before the optimizer sees them. PyTorch's name for the same thing is **gradient scaling**, and for the object that does it, the gradient scaler.

Take the case again. With a scale of eight, by my count, the gradient that was zero comes back; a quarter wrong, because it landed among the coarse numbers at the bottom, but not zero. With a scale of a hundred and twenty-eight, two parts in a hundred wrong. With sixty-five thousand, right to about three figures, which is all half precision ever gives.

But there is a wall at the other end. Half precision's largest number is sixty-five thousand five hundred and four. Scale a gradient past that and it becomes infinity, and an infinity applied to the weights, the paper says, damages them beyond repair. So the scale wants to be as large as it can be without any gradient overflowing. Too small, and gradients are lost at the bottom. Too large, and they are lost at the top.

Does every network need it? No. The paper is plain that many of its networks needed no scale at all; one object detector diverged without a scale and was rescued by a scale of eight. So half precision *may* need a loss scale. It is a property of the network's gradients.

The third loss is in the sum, and you have its remedy already. A product of two half-precision numbers, added to a running total in half precision, loses figures at every addition. So the tensor cores can accumulate in single precision, and mixed precision has them do so: that is our seventh chapter's accumulator. And the paper says that the large sums, such as those of a softmax, should be done in single precision outright, and adds why it is free: "This did not slow down the training process since these layers are memory-bandwidth limited and not sensitive to arithmetic speed." That is the end of their sentence, and it is the roof, sir, in the authors' own mouths. Where a kernel is memory bound, the precision of its arithmetic costs nothing. Free, mark you, because the paper's layers still read and wrote two bytes a number, and only the arithmetic between was wider.

Three losses, three remedies. The update lost at the addition: a master copy. The gradient lost to zero: a loss scale. The sum that sheds figures: an accumulator in single precision.

### Part Three — The Scale That Finds Itself

How large should the scale be? The paper chose a constant for each network, and left the rest as future work. The frameworks have since done that work, and how PyTorch does it is worth walking, because there is a kernel in it.

The cast. The scale: one number. A counter. And a flag, which says whether any gradient this step was an infinity, or not a number at all, which is what an infinity taken from an infinity leaves.

The scale begins large: two to the sixteenth, sixty-five thousand five hundred and thirty-six.

Each step, the loss is multiplied by the scale, and the backward pass runs. Then every gradient is examined, and divided by the scale; and if any one of them is not finite, the flag is raised.

If the flag is raised, two things follow. The optimizer's step is skipped: the weights are not touched, because the gradients are ruined. And the scale is halved.

If the flag is not raised, the step is taken, and the counter goes up by one. When the counter reaches two thousand steps in a row without a raised flag, the scale is doubled, and the counter begins again.

So the scale does not creep up from one, as you might suppose. It starts high, and in the first few steps it commonly overflows, and halves, and overflows, and halves, until the largest gradient fits. Then, every two thousand quiet steps, it tries doubling, to see whether there is room again. It finds the upper wall by walking into it. NVIDIA's guide to mixed precision gives the same procedure, with the same two thousand, the same doubling and the same halving; it names no starting value.

Now the kernel, and two things about it for this course.

The examining is an elementwise kernel over every gradient: read a number, test it, multiply it, write it back. By my count, eight bytes for every weight, at every step, on top of Adam's own bill; unless the optimizer is the fused one of our ninth chapter, which by a comment in the source may do this examining inside its own kernel. The paper says the scale costs nothing in the backward pass, and that is so. At the end of the backward pass there is this.

And the updating of the scale itself, the halving and the doubling, is a kernel too. A kernel launched with one thread. Its source carries the reason in a comment: "The scale factor is maintained and updated on the GPU to avoid synchronization." Think what the alternative would be. The host would have to ask the device, at every step, whether the flag was raised: and to ask is to wait, and our fourth chapter was about what waiting costs. So the scale lives on the device, and a kernel of one thread looks after it, and to keep the scale the host need not ask. I must be exact, though. To decide whether to skip the optimizer's step, PyTorch's ordinary path does bring the flag to the host, once a step: a wait of our fourth chapter's kind, in disguise. Only the fused optimizer is handed the flag on the device. The host must stay ahead of the device; and here it very nearly does.

Now the ninth chapter's debt. I said there, as my reading, that under mixed precision the kept activations are two bytes a number and everything that stands is four. I can now say on what that rests, and I must narrow it.

What stands is four bytes: that part is firm. PyTorch's documentation tells you not to convert the model itself to half precision; the conversion is done for each operation as it runs. And the scale's own source refuses, with an error, a weight whose gradient is in half precision. So the weights, their gradients and the optimizer's state are single precision. In PyTorch the master copy is simply the model.

The other part needs narrowing. Not everything in the forward pass runs in half. PyTorch lists which operations do: the matrix multiplications, the linear layers, the convolutions. And it lists those that are done in single precision whatever they are handed: the softmax, the layer normalization, the loss, exponentials, logarithms, sums. And an operation on neither list runs in whatever it is handed. So it is the kept activations of the *multiplications* that are two bytes, and of whatever unlisted operation is fed by one of them. Those of a softmax or a normalization, run as operations of their own, are four. My sentence in the ninth chapter was too wide, and that is its correction.

And one consequence for the paper's own claim. It says that mixed precision nearly halves the memory of training, and it gives its reason: activations dominate. Where they do, it is so. But our ninth chapter counted what stands, and under Adam that is three arrays the size of the model, all in single precision, and mixed precision halves none of them. Both are true. It depends which is larger, what is held or what stands.

A last word on the other sixteen-bit format. B F sixteen has single precision's range, so its gradients do not crowd against a bottom. The Intel and Facebook authors say in so many words that with it the need for loss scaling can be avoided. PyTorch's pages do not say that of a graphics processor, and I give it as theirs. But notice what B F sixteen does *not* avoid. It has three fewer bits of precision than half. By my count, an update a thousandth the size of its weight survives in half precision and is lost in B F sixteen. It needs the master copy more than half does. No scale, and a master copy all the more: each format gives up one thing and keeps the remedy for it.

### Part Four — Eight Bits

Now go below sixteen, where inference lives, and where the opening question is waiting.

A number in eight bits is so coarse that it is seldom trusted bare. The remedy is the loss scale's idea again, applied to every array. With each array goes a **scaling factor**, a scale for short: one number of full precision, by which the whole array is multiplied before it is rounded to eight bits, so that its values land where the eight-bit format has numbers to give them. The proposal of the three makers likens this to loss scaling itself, and says how the scale is chosen: so that the largest value in the array comes close to the largest the format can hold. To go into eight bits with a scale is **quantization**; to come back out, **dequantization**.

Walk one number through it, with an eight-bit integer, since integers are easiest to hear. Take a weight of three hundredths, in an array whose largest is a tenth. Choose the scale that puts a tenth on a hundred and twenty-seven, the integer's largest. The weight becomes thirty-eight, and is stored as that: one byte. To use it, divide by the same scale, and it comes back as three hundredths, near enough. That is the whole procedure, and the sum is mine.

And a value too large for the format, the proposal says, is not turned into infinity: "Values that overflow are then saturated to the maximum representable value." The word is **saturation**. And I add, from the proposal's own table, that its format E four M three has no infinity at all.

There are two families at eight bits, and the word quantization covers both. One is the eight-bit *floats* I have described, of which E four M three is the one most of the engines store. The other is older: an eight-bit *integer* with a scale, written int eight, whose steps are all equal. The floats put their steps closer together near zero, which their proposers count an advantage.

How good is eight bits? The makers' paper reports models trained with eight-bit numbers matching sixteen-bit training. And, for inference, it reports models trained in sixteen bits and then quantized afterward, which the trade calls **post-training quantization**: there its eight-bit floats held their accuracy where its own eight-bit integers lost some. I owe you the arrangement of both. No hardware multiplied in eight bits in that paper. The values were rounded to eight bits and then multiplied in sixteen: a simulation, of the inputs to the multiplications only. It is evidence about the format, and none about a kernel.

And there is the eighth chapter's debt. The third attention kernel used the eight-bit floats on Hopper's tensor cores, which NVIDIA says multiply in that format at twice the rate; and it gave two techniques to keep the error down. I can now name them.

The first is **block quantization**. One scale for a whole array is a poor fit when one corner of the array holds large values and another small. So keep a scale for each block, a block here being only a run of neighbouring values; and since that kernel works in tiles already, a scale a tile costs nothing extra.

The second is **incoherent processing**, and it is the cleverer. A few entries far larger than the rest ruin a scale: the scale must reach them, and everything else is squeezed into a few steps. So before quantizing, multiply the queries and the keys by one and the same random rotation: an orthogonal matrix, in the paper's words. A rotation mixes every entry into every other, and the large ones are spread thin. And the answer does not change, because attention needs only the products of queries with keys, and a rotation applied to both leaves those products as they were.

By that paper's own table, nearly all the gain is from the second. And by my division of the same table, even with both techniques the eight-bit kernel's error is some fifty times the sixteen-bit kernel's. That was measured on random numbers with large values planted among them, not on a model.

### Part Five — Stored In, Multiplied In

Now the question. A weight is stored in eight bits. The engine has no kernel that multiplies in that format. What happens?

The answer is in a distinction this chapter has been walking toward. A format does two jobs. It is the form in which a number is *stored*: held in memory, and moved. And it is the form in which a number is *multiplied*. Nothing obliges the two to be the same. *Stored in is one question. Multiplied in is another.*

Hear how the makers put it. PyTorch's own table of number formats lists the eight-bit floats, and a four-bit one; and beside them a note. They are what it calls shell types. You may create them, join them, reshape them: everything that treats the bytes as bytes. But the operations that look inside, multiplication among them, are supported case by case, in its words "depending on maturity and presence of hardware accelerated kernels and established use cases". In my words: a format you can hold, and a format you can multiply, are separate facts.

And NVIDIA's engine for language models gives the answer to our question outright. It has a mode in which the weights alone are quantized, to eight bits or to four, which it calls **weight-only quantization**; and its page describes that mode as, in its words, "dequantizing those weights on-the-fly in linear layers", the activations remaining in sixteen bits. The trade writes this W eight A sixteen: weights in eight, activations in sixteen. As I picture it, for the page does not say where: the weight is fetched from memory as one byte; inside the kernel, in a register, it is turned back into a sixteen-bit number; and the multiplication is a sixteen-bit multiplication. There is no eight-bit arithmetic anywhere in it. The same engine has another mode, W eight A eight, in which the activations are quantized too.

So that is what happens. Where there is no kernel for the format, the format is a way of holding numbers and of moving them, and the arithmetic is done in the nearest format that has a kernel, after a conversion. I have read the accounts that some half a dozen makers give of their own engines and libraries, and that is the common answer. The sentence is mine; each account says its own part.

Bill it, with this course's three words. *Held*: saved; the weights take half the room. *Moved*: saved, provided the conversion is done inside the kernel, on the way to the multiplication. The kernel asks memory for one byte a weight where it asked for two. *Computed*: not saved. The multiplication is no faster than it was, and there is a conversion besides.

Now recall which step waits for what. A decode step for a few requests is memory bound: it waits for bytes. To such a step, a weight stored in eight bits and multiplied in sixteen is very nearly as good as a kernel that multiplied in eight: by my count on our second chapter's model, the ceiling of about two hundred and ten tokens a second becomes about four hundred and twenty, on bandwidth alone. But a step that is compute bound, prefill, or a large batch, or a training step, gains nothing from the smaller format. For that, the tensor cores themselves must take the format.

I owe you the one measurement I found, because it does not flatter that sum. The FlashInfer authors print a table of one engine, with its K V cache kept in sixteen bits and in eight. With the eight-bit cache the engine's default backend showed a longer time between tokens, not a shorter: about twelve and a half thousandths of a second against about ten and a half. Their own kernel, they say, did better than that default by about thirteen parts in a hundred; and it was still no faster than sixteen bits. The table is of latency under a fixed load, of a cache and not of weights; the model and the card are not stated; and the authors do not say why. I give it as a warning and not as a finding. Halving the bytes raises a ceiling. It does not promise that the kernel will reach it.

There is a careless way to convert, and one library documents its own. It is called bitsandbytes, and its four-bit format is its own, not the float I read you. Its source for a four-bit weight has two numbered steps: dequantize; then multiply. The whole matrix of weights is first written out again in sixteen or thirty-two bits, a full-size copy, and the ordinary multiplication is run on the copy. Count the bytes moved. The four-bit weights are read; the copy is written; the copy is read. By my count that is more traffic than if the weights had been kept in sixteen bits all along. The format saved the bytes held and spent more bytes moved. Stored in is one question. Multiplied in is another; and how you get from one to the other is a third.

So what is a kernel that is *native* to a format? No maker defines the phrase, and I offer my own. A kernel is native to a format when its multiplications take the numbers as they are stored, and apply the scale once to a sum, not once to every number. Why may it? Because every number in the array was multiplied by the same scale. A sum of products in which every weight carries one common factor is that factor times the sum of the bare products. So the kernel multiplies and adds the eight-bit numbers as they stand, and divides the scale out once, at the end. And a kernel is native to the hardware too when the tensor cores accept the format. Hopper's tensor cores accept the eight-bit floats. The engine vLLM, by its own page, has one kernel that computes attention in eight bits; its older kernel converted every vector as it read it.

And when you ask for a format and there is no kernel? Sometimes you are told. bitsandbytes, when the shape of the work does not suit its fast kernel, prints a line: "efficient inference kernels are not supported for these (slow)". And sometimes you may not be. NVIDIA's older documentation for its engine builder says of the precisions one may permit: "TensorRT will still choose a higher-precision kernel if it results in a lower runtime or if no low-precision implementation exists." That is the end of the quotation. The sentence mentions no warning; for a request made layer by layer, the same page says that one is issued. The page is archived now, and the current one says that this mode has been removed; what the builder does today I have not read. The trade calls such a thing a **fallback**; and the case to fear is the quiet one: you asked for eight bits, and the arithmetic went elsewhere. The remedy is the habit this course has been teaching all along. Do not ask what the model is stored in. Ask what each kernel multiplied in, and look.

### Part Six — Four

Last, four bits; and briefly, because everything in it you now have.

Eight magnitudes, you recall. Zero, a half, one, one and a half, two, three, four, six. Nothing can be done with that alone. So four bits is never used alone. It is used with a scale; and one scale for a whole array, which was already a strain at eight bits, will not do at all at four.

The remedy is block quantization, carried to its end. Cut every array into small blocks, and give each block a scale of its own, stored beside it. The standard that several makers have agreed calls this **microscaling**: blocks of thirty-two values, each with a scale that is a bare power of two. NVIDIA's own four-bit format is for Blackwell, the generation after Hopper, and it writes it N V F P four. That format uses blocks of sixteen. Each block's scale is itself an eight-bit float, the E four M three of Part Four. And there is one further scale for the whole array. So the price is not four bits a weight. It is four and a half, by my count: four for the weight, and its share of the block's eight-bit scale, which is half a bit.

And here is what a native kernel means for such a format, in the standard's own words: "By factoring out the shared scales, the dot product reduction only computes on the elements." That is the standard. In my words: multiply and add the bare four-bit numbers, a whole block of them, and apply the scales once to the block's sum. That is the scale applied once to a sum, done in hardware: NVIDIA says Blackwell's tensor cores do the grouping and the scaling themselves. Of any earlier card I have read no such statement; there, as far as I know, a four-bit weight is storage, and what happens to it is Part Five.

I can give you no roofline for Blackwell. I have read their maker's rates only for a board of eight together, and no bandwidth at all; and this course does not divide what it has not read.

### The Bill

A format is a bargain between range and precision, and a smaller format gives up one or both.

What each gives up. Half precision gives up range: it has forty powers of two, and three decimal figures. B F sixteen gives up precision, and keeps single precision's range. The eight-bit floats give up nearly everything, and they want a scale. The four-bit float keeps eight magnitudes, and wants a scale for every small block.

What training does about it. Mixed precision: the multiplications in half, and three remedies. A master copy in single precision, for updates lost at the addition. A loss scale, for gradients lost to zero; it finds its own level by overflowing and halving, and it lives on the device, in a kernel of one thread, so that to keep the scale the host need not wait. An accumulator in single precision, for the sums. And the bill: the kept activations of the multiplications at two bytes; all that stands still at four; eight bytes a weight more at every step, to examine the gradients, unless a fused optimizer does that itself.

What inference does about it. Quantization: a scale with every array, or every block. And then the question of this chapter. Stored in is one question; multiplied in is another. Without a native kernel, a smaller format saves bytes held, and bytes moved if the conversion is done in the kernel, and no arithmetic. That is nearly everything to a step that is memory bound, and nothing to a step that is compute bound. And where a format is asked for and has no kernel, there is a fallback, which may or may not be announced.

And the debts. The seventh chapter's, the formats and what each costs. The eighth's, the two techniques. The ninth's, what is two bytes and what is four, with a correction. The tenth's, the weight in eight bits. Paid.

The reading. Narang, Micikevicius and others, "Mixed Precision Training": short, and the three techniques are its third section. NVIDIA's guide, "Train With Mixed Precision", for the format and the scale. PyTorch's page on automatic mixed precision, for the two lists of operations. The three makers' proposal, "F P Eight Formats for Deep Learning", remembering that its results are simulated. And the Open Compute Project's specification of microscaling formats, which is sixteen pages and exact.

At the desk you will find the formats side by side; one multiplication done in each, with its error; a gradient that becomes zero, and is rescued; the scale's kernel as its source prints it; and what each engine does with a format it cannot multiply in. At the bench there are two labs for the device and two for the pencil. One trains a small model in half precision with the scale and without it. One stores a layer's weights in eight bits and multiplies three ways, and looks for a fallback that nobody announced. The pencil labs build every format from its bits, and lose a gradient two ways.

That is sixteen, eight and four. Next time we ask who writes these kernels now. Every kernel in this course so far was written by hand, by somebody who knew the machine. Here is the question to take away. A training step is slower than it should be, and it launches some thousands of kernels. Before you write or rewrite a single one, how do you find out which of them the time went to?

Mind where the bytes are, sir.

*— End of Chapter Eleven.*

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

## Chapter 3. Threads, Blocks and Warps

*Companion to Chapter Three. The execution model: the programmer's two levels, the thread block and the grid, and the bargain between them — cooperation within a block, independence between blocks; the four built-in variables by which a thread finds its work; the streaming multiprocessor, how blocks are dealt to it, and why switching between its threads costs nothing; the warp, thirty-two threads executing one common instruction at a time; divergence, modelled and priced; and occupancy, with its four budgets worked through the maker's own examples, one of which a simple model fails to reproduce.*

### 3.1 Part One — The Grid and the Block

**A million threads.** "When an application launches a kernel, it does so with many threads, often millions of threads" (*CUDA Programming Guide*). On the host a thread is a heavy thing: "Threads on a CPU are generally heavyweight entities. The operating system must swap threads on and off CPU execution channels to provide multithreading capability. Context switches (when two threads are swapped) are therefore slow and expensive. By comparison, threads on GPUs are extremely lightweight" (*CUDA C++ Best Practices Guide*, §5.1). The lightness has two sources, which Part Two supplies. First comes the organization that makes it possible, three levels deep: two chosen by the programmer, one imposed by the hardware.

> **Definition 3.1 (Thread block; grid; execution configuration).** The threads of a launch are organized into equal *thread blocks*, and the blocks into a *grid*. The *execution configuration* of a launch is what it states of its own shape: first the dimensions of the grid, in blocks, and the dimensions of a block, in threads (two further, optional parts are met in later chapters). A block or a grid may have one, two or three dimensions.

There are two levels because of a bargain. Threads that are to work together need a memory all of them can reach quickly and a way of making all of them wait at an agreed point; neither can be provided across a whole device. So the model provides them within a block, and forbids them between blocks:

- *Within a block, cooperation.* "Threads within a block can cooperate by sharing data through some shared memory and by synchronizing their execution to coordinate memory accesses." Hence a limit of size: "There is a limit to the number of threads per block, since all threads of a block are expected to reside on the same streaming multiprocessor core and must share the limited memory resources of that core. On current GPUs, a thread block may contain up to 1024 threads."
- *Between blocks, independence.* "Thread blocks are required to execute independently. It must be possible to execute blocks in any order, in parallel or in series. This independence requirement allows thread blocks to be scheduled in any order and across any number of cores […] enabling programmers to write code that scales with the number of cores."

(Both from the *CUDA C++ Programming Guide* 12.9, §5.2.) Shared memory and the barrier are used from Chapter 5 on; this chapter needs only the line they draw.

**How a thread finds its work.** Four built-in variables locate a thread; a fifth, `warpSize`, holds the size of a warp. "Built-in variables specify the grid and block dimensions and the block and thread indices. They are only valid within functions that are executed on the device" (§10.4). Each has three components, `x`, `y` and `z`; a dimension left unspecified at the launch is 1, and the indices count from zero.

| On the page | As spoken | What it holds |
| --- | --- | --- |
| `threadIdx` | thread index | the index of this thread within its block; differs from thread to thread |
| `blockIdx` | block index | the index of this thread's block within the grid; differs from block to block |
| `blockDim` | block dimensions | the dimensions of a block, in threads; the same for every thread |
| `gridDim` | grid dimensions | the dimensions of the grid, in blocks; the same for every thread |

**Exhibit 3.1.** The four built-in variables. The two indices are of type `uint3`, the two dimensions of type `dim3` (the *CUDA C++ Programming Guide* 12.9, §10.4).

> **Definition 3.2 (Global index).** Along each axis, a thread's *global index* is its block's index times the block's dimension plus its own index within the block: along $x$, $\texttt{blockIdx.x} \times \texttt{blockDim.x} + \texttt{threadIdx.x}$, and likewise along $y$ and $z$.

This is the one line of arithmetic that opens nearly every kernel; the guides give it only as code. Thread 188 of block 2, with blocks of 256, has global index $2 \times 256 + 188 = 700$. In two dimensions the line is written twice, and the two results are then folded into one position in memory: with rows of $w$ elements, the element at column $x$ and row $y$ lies at position $y\,w + x$. More than one dimension "is for convenience only and does not affect performance"; within a block the threads are simply numbered, "the first index x moves the fastest, followed by y and then z", so that in a block of dimensions $(D_x, D_y)$ "the thread ID of a thread of index (x, y) is (x + y Dx)". The *thread ID* is that single number, and is not the thread index.

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
% a grid of 3 by 2 blocks, each of 4 by 4 threads
\foreach \gx in {0,1,2} {
  \foreach \gy in {0,1} {
    \draw[thick] (\gx*22,-\gy*22) rectangle (\gx*22+20,-\gy*22-20);
    \foreach \tx in {0,1,2,3} {
      \foreach \ty in {0,1,2,3} {
        \draw[black!45] (\gx*22+\tx*5,-\gy*22-\ty*5) rectangle (\gx*22+\tx*5+5,-\gy*22-\ty*5-5);
      }
    }
  }
}
% the highlighted thread: block (2,1), thread (1,2)
\fill[black!55] (44+5,-22-10) rectangle (44+10,-22-15);
\node[lbl,anchor=south] at (10,1) {block index (0, 0)};
\node[lbl,anchor=south] at (54,1) {block index (2, 0)};
\node[lbl,anchor=north] at (54,-43) {block index (2, 1)};
\node[lbl,anchor=west] at (70,-12) {a grid of $3 \times 2$ blocks,};
\node[lbl,anchor=west] at (70,-17) {each of $4 \times 4$ threads};
\node[lbl,anchor=west] at (70,-29) {the shaded thread: block index $(2,1)$,};
\node[lbl,anchor=west] at (70,-34) {thread index $(1,2)$;};
\node[lbl,anchor=west] at (70,-39) {$x = 2 \times 4 + 1 = 9$, $y = 1 \times 4 + 2 = 6$};
\end{tikzpicture}
```

**Exhibit 3.2.** A grid of blocks in two dimensions, and one thread finding its global index along each axis.

> **Kernel — Box 3.1: an outer product, one thread to an element**
> ```cuda
> extern "C" __global__
> void outer(const float* a, const float* b, float* z, const int width, const int height)
> {
>     // z[y][x] = a[y] * b[x]: one thread to an element of the result.
>     int x = blockIdx.x * blockDim.x + threadIdx.x;
>     int y = blockIdx.y * blockDim.y + threadIdx.y;
>     if (x < width && y < height) {
>         z[y * width + x] = a[y] * b[x];
>     }
> }
> ```
>
> The launch, from C++ on the host: a grid of blocks of 16 by 16 threads, enough along each axis to cover the result.
>
> ```cuda
> dim3 block(16, 16);
> dim3 grid((width + 15) / 16, (height + 15) / 16);
> outer<<<grid, block>>>(a, b, z, width, height);
> ```
>
> At the Bench, from Python, the execution configuration is the first two arguments:
>
> ```python
> outer(((width + 15) // 16, (height + 15) // 16), (16, 16),
>       (a, b, z, numpy.int32(width), numpy.int32(height)))
> ```

For a result 1000 wide and 777 high the launch of Box 3.1 is a grid of $63 \times 49 = 3087$ blocks and $790{,}272$ threads, of which $13{,}272$ find no element and are stopped by the guard. "Launching extra threads in a block that do no work does not incur a large overhead cost, however launching thread blocks in which no threads do work should be avoided."

| Limit | Value |
| --- | --- |
| Maximum number of threads per block | 1024 |
| Maximum x- or y-dimension of a block | 1024 |
| Maximum z-dimension of a block | 64 |
| Maximum x-dimension of a grid of thread blocks | $2^{31}-1$ |
| Maximum y- or z-dimension of a grid of thread blocks | 65535 |
| Warp size | 32 |
| Number of 32-bit registers per multiprocessor | 64 K |
| Maximum number of 32-bit registers per thread | 255 |

**Exhibit 3.3.** Limits that are the same for every compute capability the table lists, from 5.0 to 12.0 (the *CUDA C++ Programming Guide* 12.9, Table 28; "K" there is 1024). Limits that vary with the device — resident blocks, warps and threads per multiprocessor, shared memory — are taken up in Part Five.

### 3.2 Part Two — The Streaming Multiprocessor

> **Definition 3.3 (Streaming multiprocessor).** "The NVIDIA GPU architecture is built around a scalable array of multithreaded Streaming Multiprocessors (SMs)" (*CUDA C++ Programming Guide* 12.9, Chapter 7). A *streaming multiprocessor* is the unit of which a device is an array: arithmetic units, a file of registers (the *register file*), a data cache from which the small fast memory shared by the threads of a block is carved, and schedulers.

| One multiprocessor consists of | Capability 7.0 | Capability 9.0 |
| --- | --- | --- |
| cores for single-precision arithmetic | 64 | 128 |
| cores for double-precision arithmetic | 32 | 64 |
| cores for integer arithmetic | 64 | 64 |
| tensor cores | 8 | 4 |
| special function units | 16 | 16 |
| warp schedulers | 4 | 4 |

**Exhibit 3.4.** What a streaming multiprocessor consists of, for two compute capabilities (the *CUDA C++ Programming Guide* 12.9, §20.6.1 and §20.8.1). The guide gives capability 9.0 as the "NVIDIA H100 Tensor Core GPU architecture" and 7 as Volta (capability 7.5 has 2 cores for double precision); the tensor cores of 9.0 are "fourth-generation", and the guide does not compare a core of one generation with another's.

A *compute capability* is the version number by which the maker identifies a generation of device; "Devices with the same major revision number share the same fundamental architecture." What Exhibit 3.4 shows is the second machine of Chapter 1 in a single cell: arithmetic, registers, a modest cache, and little else. The guide confirms the rest of that picture: "Unlike CPU cores, they [instructions] are issued in order and there is no branch prediction or speculative execution."

**How blocks reach multiprocessors.** "When a CUDA program on the host CPU invokes a kernel grid, the blocks of the grid are enumerated and distributed to multiprocessors with available execution capacity. The threads of a thread block execute concurrently on one multiprocessor, and multiple thread blocks can execute concurrently on one multiprocessor. As thread blocks terminate, new blocks are launched on the vacated multiprocessors."

> **Trace — Box 3.2: a grid dealt to the multiprocessors**
> The cast: a launch of 3907 blocks of 256 threads; a device of some number of streaming multiprocessors; the scheduler.
>
> 1. The scheduler assigns a block to a multiprocessor. All the block's threads will run there, and, in all but unusual cases, run to completion there.
> 1. It assigns further blocks, to other multiprocessors or to the same one: a multiprocessor may hold several blocks.
> 1. It continues "as long as SMs have sufficient hardware resources unoccupied by other thread blocks". A multiprocessor holds at most so many threads at a time: "Modern NVIDIA GPUs can support up to 2048 active threads concurrently per multiprocessor".
> 1. "If at some point no SM has the capacity to accept another thread block, the scheduler will wait until the SMs complete previously assigned thread blocks." The blocks not yet assigned are not running.
> 1. A block finishes; its multiprocessor has room; the scheduler assigns it another. "This process continues until all thread blocks have been scheduled and executed."
> 1. Which block goes where, and in what order, "cannot be controlled or queried by the application".

So the threads of a launch are never all alive at once. On a device with 80 multiprocessors — the best-practices guide's example — at most $80 \times 2048 = 163{,}840$ threads are resident, "more than 160,000 concurrently active threads"; of the $1{,}000{,}192$ threads of the launch in Box 3.2 that is at most $16.4\%$ at any moment. That, on this volume's reading, is the first source of a device thread's lightness: most of the threads of a launch, at any instant, have not begun.

> **Definition 3.4 (Hardware multithreading).** A multiprocessor keeps the state of every resident thread in hardware for the whole of the thread's life, and at each instruction chooses among those that are ready. "The execution context (program counters, registers, and so on) for each warp processed by a multiprocessor is maintained on-chip during the entire lifetime of the warp. Therefore, switching from one execution context to another has no cost, and at every instruction issue time, a warp scheduler selects a warp that has threads ready to execute its next instruction (the active threads of the warp) and issues the instruction to those threads" (§7.2).

That is the second source, and the mechanism behind the stratagem of Chapter 1: "Because separate registers are allocated to all active threads, no swapping of registers or other state need occur when switching among GPU threads." The guide gives the two waits that are thereby filled. After an arithmetic instruction, on devices of capability 7.x, a result is ready in "typically 4 clock cycles". But "If some input operand resides in off-chip memory, the latency is much higher: typically hundreds of clock cycles." A wait is *hidden* when the schedulers have another warp's instruction to issue at every cycle of it. It is hidden only if other warps are resident, which is the subject of Part Five.

### 3.3 Part Three — The Warp

> **Definition 3.5 (Warp; warp lane).** "The multiprocessor creates, manages, schedules, and executes threads in groups of 32 parallel threads called *warps*" (§7.1). A thread's place within its warp, numbered 0 to 31, is its *warp lane*.

> **Proposition 3.6 (How a block is cut into warps).** A block of $T$ threads is partitioned into $\lceil T/32 \rceil$ warps; the thread whose thread ID is $t$ lies in warp $\lfloor t/32 \rfloor$, lane $t \bmod 32$. If $T$ is not a multiple of 32, the last warp has $32\lceil T/32 \rceil - T$ lanes that hold no thread.

*Proof.* "The way a block is partitioned into warps is always the same; each warp contains threads of consecutive, increasing thread IDs with the first warp containing thread 0" (§7.1). Threads $0$ to $31$ therefore form warp 0, threads $32$ to $63$ warp 1, and in general thread $t$ lies in warp $\lfloor t/32 \rfloor$; that its lane is $t \bmod 32$ is the natural reading of "consecutive, increasing", the guide saying only that lanes are assigned "in a predictable fashion". The last thread, $T-1$, lies in warp $\lfloor (T-1)/32 \rfloor$, so there are $\lfloor (T-1)/32 \rfloor + 1 = \lceil T/32 \rceil$ warps, with $32\lceil T/32\rceil$ lanes among them. ∎

A block of 256 threads is 8 warps; a block of 100 is 4 warps, the last holding 4 threads and 28 empty lanes (lab 3c). In a block of 16 by 16, the thread of index $(5, 3)$ has thread ID $5 + 3 \times 16 = 53$, and lies in warp 1 at lane 21. Hence the first rule for the size of a block: "The number of threads per block should be a multiple of 32 threads, because this provides optimal computing efficiency and facilitates coalescing" (*Best Practices Guide*, §13.3); the current guide adds that a size of 256 "is quite often a good value to start with".

> **Definition 3.7 (Single-instruction, multiple-thread).** "A warp executes one common instruction at a time" (§7.1): one instruction is issued, and every participating thread of the warp performs it, each on its own data. This is *single-instruction, multiple-thread* execution, SIMT. The threads of a warp that take part in the current instruction are *active*; the others are *inactive*.

Yet each thread remains, to the programmer, an independent program: "Individual threads composing a warp start together at the same program address, but they have their own instruction address counter and register state and are therefore free to branch and execute independently." The two facts are reconciled in Part Four, at a price. The guide's comparison with the vector instructions of a host is exact about the difference: "SIMD vector organizations expose the SIMD width to the software, whereas SIMT instructions specify the execution and branching behavior of a single thread." The kernel is written for one thread and never mentions the number 32. And from that:

"For the purposes of correctness, the programmer can essentially ignore the SIMT behavior; however, substantial performance improvements can be realized by taking care that the code seldom requires threads in a warp to diverge. In practice, this is analogous to the role of cache lines in traditional code: Cache line size can be safely ignored when designing for correctness but must be considered in the code structure when designing for peak performance."

Why a warp at all, the guides do not argue. The reading offered here is this volume's: the costly part of a processor is not its arithmetic but what directs it — fetching an instruction, decoding it, keeping the program's place — and in a warp that is provided once for thirty-two lanes. It is the bargain of Chapter 1 carried through: spend on arithmetic, and share the rest.

### 3.4 Part Four — When Threads Disagree

> **Definition 3.8 (Divergence).** The threads of a warp *diverge* when, at a branch that depends on data, they do not all take the same path. "If threads of a warp diverge via a data-dependent conditional branch, the warp executes each branch path taken, disabling threads that are not on that path. Branch divergence occurs only within a warp; different warps execute independently regardless of whether they are executing common or disjoint code paths" (§7.1). A thread not on the path being executed is *masked off*.

> **Kernel — Box 3.3: a kernel with a branch**
> ```cuda
> extern "C" __global__
> void two_paths(const float* x, const int* path, float* y, const int n, const int k)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) {
>         const float v = x[i];
>         float acc = 1.0f;
>         if (path[i] == 0) {
>             // path A: multiply and add, k times
>             for (int j = 0; j < k; ++j) {
>                 acc = acc * v + 1.0f;
>             }
>         } else {
>             // path B: add and take a square root, k times
>             for (int j = 0; j < k; ++j) {
>                 acc = sqrtf(acc + v);
>             }
>         }
>         y[i] = acc;
>     }
> }
> ```
>
> Each thread reads a flag and takes one of two paths, each a loop of $k$ turns: work enough down either path that the compiler cannot make the branch disappear. This is the kernel of lab 3b, and the trace that follows is of one of its warps.

> **Trace — Box 3.4: one warp through a branch**
> The cast: one warp, its 32 threads in lanes 0 to 31; a kernel with a branch, a first path and a second, which rejoin. Each thread attends to one position of a batch of sequences; lanes 0 to 19 hold real tokens and take the first path, lanes 20 to 31 hold padding and take the second.
>
> 1. All 32 threads perform the test: one common instruction. Twenty want the first path, twelve the second.
> 1. The warp cannot issue two instructions. It takes the first path, and issues its instructions in turn. Lanes 0 to 19 perform them; lanes 20 to 31 are masked off, and their arithmetic is idle.
> 1. The first path ends. The warp takes the second path. Lanes 20 to 31 perform its instructions; lanes 0 to 19 are masked off.
> 1. The paths rejoin. All 32 threads are at the same instruction, and the warp proceeds as one — in the model; on devices with independent thread scheduling it need not do so at once (below).
>
> The warp has spent the time of the first path *and* the time of the second.

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
\node[lbl,anchor=east] at (-2,6) {lanes 0 to 19};
\node[lbl,anchor=east] at (-2,0) {lanes 20 to 31};
\node[act,minimum width=12mm] at (6,6) {test};
\node[act,minimum width=12mm] at (6,0) {test};
\node[act,minimum width=40mm] at (33,6) {first path};
\node[wait,minimum width=40mm] at (33,0) {masked off};
\node[wait,minimum width=40mm] at (74,6) {masked off};
\node[act,minimum width=40mm] at (74,0) {second path};
\node[act,minimum width=14mm] at (102,6) {on};
\node[act,minimum width=14mm] at (102,0) {on};
\draw[flow] (0,-6) -- (110,-6);
\node[lbl,anchor=north] at (55,-7) {time};
\end{tikzpicture}
```

**Exhibit 3.5.** The warp of Box 3.4. Shaded: lanes at work. Dashed: lanes masked off. With paths of equal cost, half of the warp's arithmetic is used between the test and the rejoining (lab 3c).

> **Model — Box 3.5: the cost of a branch**
> A kernel has a branch with paths $1, \dots, m$; path $j$ takes time $c_j$ when a warp executes it. *Counted*: for each warp, the time of every path that at least one of its threads takes. *Ignored*: the test itself; any saving the hardware makes by regrouping the threads of a warp, and any further cost when a warp stays diverged after the paths rejoin; predication, by which a short branch is not a branch at all; that a path which waits on memory is not slowed in proportion by idle lanes, masked lanes asking for no bytes; the cost of arranging the data; and everything outside the branch. It is a model of instructions issued. The model is the guide's sentence made arithmetic: "the different executions paths have to be serialized, increasing the total number of instructions executed for this warp" (§8.4.2).

> **Proposition 3.9 (A warp pays for every path any of its threads takes).** Under the model of Box 3.5, a warp whose threads take the set $S$ of paths spends $\sum_{j \in S} c_j$ at the branch. In particular, for two paths of costs $a$ and $b$: a warp of one mind spends $a$ or $b$, and a warp with threads on both spends $a + b$, whatever the numbers on each.

*Proof.* The warp issues one common instruction at a time, so the instructions of two paths cannot be issued together; each path with a thread on it is executed once, in turn, the other threads masked off. The time is the sum over the paths taken, and does not depend on how many threads take each. ∎

> **Corollary 3.10 (Arrangement).** Let half the threads of a launch take each of two paths. Arranged so that every warp is of one mind, the warps spend on average $(a+b)/2$; arranged so that every warp holds both, each spends $a + b$: exactly twice as long, whatever $a$ and $b$. Let instead a fraction $p$ of the threads take the second path. Arranged by path, each path's threads filling whole warps, the average is $(1-p)\,a + p\,b$; scattered so that every warp holds threads on both paths, it is $a + b$.

*Proof.* In the first arrangement half the warps spend $a$ and half $b$; in the second each spends $a+b$ by Proposition 3.9; the ratio is $2$. The general case is the same count with weights $1-p$ and $p$. ∎

Divergence is therefore a property not of the data but of its arrangement among the warps. With one thread in thirty-two on a second path of equal cost, scattering the dissenters doubles the time spent at the branch; if the second path costs four times the first, the factor is $4.57$ (lab 3c). The guide's own remedy is arrangement: "the controlling condition should be written so as to minimize the number of divergent warps", and "A trivial example is when the controlling condition only depends on (threadIdx / warpSize) […] In this case, no warp diverges since the controlling condition is perfectly aligned with the warps" (§8.4.2).

Three qualifications.

*Predication.* A short branch may not be a branch. "For branches including just a few instructions, warp divergence generally results in marginal performance losses. For example, the compiler may use predication to avoid an actual branch. Instead, all instructions are scheduled, but a per-thread condition code or predicate controls which threads execute the instructions" (*Best Practices Guide*, §15.1). The model of Box 3.5 is for branches with real work down each path.

*Loops.* A loop is a branch too: the guide's list of what can make the threads of a warp diverge is "(if, switch, do, for, while)". If the threads of a warp need different numbers of turns of a loop, the warp runs for as long as its longest-running thread, the others masked off. One long sequence among thirty-one short ones, one thread to a sequence, holds the warp for the long one's time, in a training batch and at inference alike (Chapter 10).

*Independent thread scheduling.* On later devices the picture is looser. "Starting with the NVIDIA Volta architecture, Independent Thread Scheduling allows full concurrency between threads, regardless of warp. With Independent Thread Scheduling, the GPU maintains execution state per thread, including a program counter and call stack […] A schedule optimizer determines how to group active threads from the same warp together into SIMT units. This retains the high throughput of SIMT execution as in prior NVIDIA GPUs, but with much more flexibility: threads can now diverge and reconverge at sub-warp granularity" (§7.1). The elided clause is that the device "can yield execution at a per-thread granularity, either to make better use of execution resources or to allow one thread to wait for data to be produced by another". For correctness the consequence is plain: code that assumed the threads of a warp to keep step at every instruction is no longer valid. For cost, this volume's reading is that the branch is not made free — an instruction is still issued to a group of threads that agree — and that the model of Box 3.5 becomes a floor: "Starting with the Volta architecture, Independent Thread Scheduling allows a warp to remain diverged outside of the data-dependent conditional block" (*Best Practices Guide*, §15.1). And the current guide advises against leaning on the hardware's particulars at all: "Exploiting knowledge of how warp execution is actually mapped to real hardware is discouraged."

**Exhibit 3.6.** *Awaiting the device run.* Lab 3b times one kernel with a two-way branch under two sets of flags: half the threads on each path, arranged three ways (sorted, alternating by warp, alternating by thread); and one thread in thirty-two on the second path, arranged two ways (grouped, scattered). Within each set the work is the same. Two further runs, every thread on the first path and every thread on the second, measure what each path costs alone, so that the model of Box 3.5 gives a figure to set beside every timing; and a run at half the turns checks that the kernel is bound by its arithmetic and not by memory. The lab is authored, its kernel compiles and computes correctly on the host (which runs threads one after another, and so cannot show divergence), and it has not yet been run on a device; no figure from it is quoted here until it has.

### 3.5 Part Five — Occupancy

> **Definition 3.11 (Occupancy).** "Occupancy is the ratio of the number of active warps per multiprocessor to the maximum number of possible active warps" (*Best Practices Guide*, §13.1).

It matters because of Part Two: "executing other warps when one warp is paused or stalled is the only way to hide latencies and keep the hardware busy." A block is admitted to a multiprocessor only while four budgets all have room, and their sizes are not the same on every device: "These limits as well the amount of registers and shared memory available on the multiprocessor are a function of the compute capability of the device" (§7.2).

> **Model — Box 3.6: a simple model of occupancy**
> A multiprocessor has a maximum number of resident threads, a maximum number of resident blocks, a file of registers and an amount of shared memory. A block of $T$ threads, whose kernel uses $r$ registers a thread and $s$ bytes of shared memory a block, takes $\lceil T/32\rceil$ warps; registers are charged per warp, $32r$ rounded up to a multiple of 256 ("register allocations are rounded up to the nearest 256 registers per warp", which the guide says of capability 7.0, adding that the granularity varies). The number of blocks admitted is the least of the four quotients, each rounded down, and the occupancy is the warps so admitted over the maximum number of warps. *Ignored*: every other rule of allocation the hardware may have (Remark 3.12 finds one). The guide's warning is part of the model: "the exact relationship between register usage and occupancy can be difficult to determine."

| Device of the example | Threads a block | Registers a thread | The model | The guide |
| --- | --- | --- | --- | --- |
| capability 10.0 | 768 | — | 2 blocks, 75.0%, by threads | 2 blocks, 75% |
| capability 10.0 | 32 | — | 32 blocks, 50.0%, by blocks | 32 blocks, 50% |
| capability 7.0 | 128 | 37 | 12 blocks, 75.0%, by registers | 12 blocks, 75% |
| capability 7.0 | 320 | 37 | 5 blocks, 78.1%, by registers | "only four", 63% |
| capability 6.x | 512 | 64 | 2 blocks, 32 warps | 2 blocks, 32 warps |
| capability 6.x | 512 | 65 | 1 block, 16 warps | 1 block, 16 warps |

**Exhibit 3.7.** The maker's own worked examples, by the model of Box 3.6 (lab 3c), taking 2048 resident threads, 32 resident blocks and 65,536 registers to a multiprocessor throughout. The guides state the first two for capability 10.0 and 2048 threads for 7.0; for the rest they are assumed here, and they do not bind in those rows. Sources: the current guide, §2.3.7; the *Best Practices Guide*, §13.1.1; the 12.9 guide, §8.2.3.

The first two rows are the budgets of threads and of blocks. Blocks of 768 threads: two fit under 2048 and a third does not, so $1536/2048 = 75\%$ — capacity lost because blocks come whole. Blocks of 32 threads: the allowance of 32 blocks is exhausted at 1024 threads, $50\%$. The rule of thumb of the *Best Practices Guide* lies between: "Between 128 and 256 threads per block is a good initial range for experimentation".

The remaining rows are the budget of registers, which the programmer does not directly control: the compiler decides how many registers a thread needs. $65{,}536$ registers among $2048$ threads is 32 apiece, so "for a multiprocessor to have 100% occupancy, each thread can use at most 32 registers"; a kernel needing 64 fills half. The trade is real: a kernel that keeps more values in hand admits fewer threads. The sharpest instance is the last pair of rows: at 64 registers a thread two blocks of 512 need $2 \times 512 \times 64$ registers, "which exactly matches the number of registers available on the multiprocessor. But as soon as the kernel uses one more register, only one block (i.e., 16 warps) can be resident".

> **Remark 3.12 (The row the model gets wrong, and the rule that mends it).** For blocks of 320 threads at 37 registers the model of Box 3.6 admits five blocks, 12,800 registers each, and the guide says "only four 320-thread blocks can reside on a multiprocessor". The model is this volume's reading of two sentences of the guide, and it lacks a rule that the maker's own occupancy calculator states: "Registers are allocated in each sub-partition. The max number of warps that can fit on an SM is equal to the max number of warps per sub-partition x number of sub-partitions" (NVIDIA, *cuda_occupancy.h*), with four sub-partitions on the devices of these examples. So the 65,536 registers are four files of 16,384; at 1280 registers a warp each holds 12 warps, 48 in all; and blocks of 10 warps come whole, so four are admitted: 40 warps of 64, $62.5\%$, the guide's $63\%$. With that rule the model reproduces all seven of the guides' figures and changes none of the other six (lab 3c). The lesson is the guide's own — "the exact relationship between register usage and occupancy can be difficult to determine" — and for a kernel that matters the runtime will say: the function
>
> ```cuda
> cudaOccupancyMaxActiveBlocksPerMultiprocessor
> ```
>
> returns "the maximum number of active blocks per streaming multiprocessor for the device function".

The fourth budget is shared memory, charged per block; the current guide's example is a kernel using 100 KB a block, of which a multiprocessor with 233,472 bytes admits two. It is priced when shared memory is used (Chapter 5).

**Which kernels care.** The *Best Practices Guide* warns that "Higher occupancy does not always equate to higher performance", there being "a point above which additional occupancy does not improve performance. However, low occupancy always interferes with the ability to hide memory latency, resulting in performance degradation." The two waits of Part Two say where the point lies. On devices of capability 7.x, to cover an arithmetic wait of 4 cycles with 4 warp schedulers, "16 active warps per multiprocessor […] are required": a compute-bound kernel, its operands at hand, needs few. A wait for device memory is "hundreds of clock cycles", and a memory-bound kernel is by definition one that waits for memory: under the slope of the roof of Chapter 2, resident warps are what keep the memory busy.

**Exhibit 3.8.** *Awaiting the device run.* Lab 3a has every thread of a launch record its block index and thread index, in one dimension and in two, and checks the bookkeeping against Definition 3.2; it then reports such limits as the device itself states — threads to a block, the dimensions of a block and of a grid, the warp size, resident threads to a multiprocessor — the number of its streaming multiprocessors, and the registers per thread that the compiler reports for each of the lab's kernels. Authored, rehearsed on the host, not yet run on a device.

**A second way of writing kernels.** The current guide describes, beside SIMT, a *tile programming model*: "In tile programming, the programmer writes code at the level of an entire thread block, describing operations on multidimensional collections of data called tiles." The programmer gives only the grid; "the number of threads per block is determined by the compiler". And "because the block follows a single control flow, there is no concept of warp divergence." It does not replace what this chapter describes; it rests on it. Chapter 12 takes it up.

### 3.6 The Bill

A launch is organized three levels deep. The execution configuration names a grid of equal thread blocks of at most 1024 threads; within a block threads may cooperate, so a block lives on one streaming multiprocessor; between blocks they may not, so blocks run in any order. A thread finds its global index from its block index, the block dimensions and its thread index (Definition 3.2). The device is an array of streaming multiprocessors, to which blocks are dealt as room allows; resident threads keep their registers for life, so switching among them costs nothing, and the wait for memory is hidden behind other warps' instructions. A block is cut into warps of 32 (Proposition 3.6), and a warp executes one common instruction at a time. When its threads disagree it pays for every path any of them takes (Proposition 3.9); the same data arranged so that warps agree takes half the time of the same data arranged so that they do not (Corollary 3.10). Occupancy is the fraction of a multiprocessor's warps that are resident, limited by four budgets, and it matters most where the wait is longest. Nothing in this chapter moved a byte more or did an operation more. What it priced is idleness: lanes masked off, lanes never filled, a multiprocessor with nobody to turn to.

**The register.** *Debts issued*: shared memory and the barrier by which the threads of a block cooperate (payable in Chapter 5); coalescing, the second reason for blocks that are multiples of 32 (Chapter 5); the tile programming model (Chapter 12); a batch of sequences of unequal length, one thread to a sequence (Chapter 10). *Debts paid*: Chapter 1's, that warps and what happens when their threads differ would be treated properly. *The audio chapter*: 6,671 spoken words. *The Bench*: lab 3a (who am I?; device, authored and unverified — Exhibit 3.8 awaits it), lab 3b (divergence, in a timing; device, authored and unverified — Exhibit 3.6), lab 3c (warps and occupancy, by hand; pencil, run), lab 3d (the transposed index; pencil, run).

### 3.7 Problems

#### Tier I

> **Problem 3.1 (Finding one's place).** A result 1000 elements wide is computed by a launch with blocks of 16 by 16 threads. For the thread of thread index $(9, 2)$ in the block of block index $(3, 1)$: (a) what are its global indices $x$ and $y$; (b) at what position in memory, counting rows of 1000, does its element lie; (c) what is its thread ID within its block, and in which warp and lane does it run?

> **Problem 3.2 (Warps and lanes).** How many warps are there in a block of (a) 96, (b) 100, (c) 320 and (d) 1024 threads, and how many lanes hold no thread? Which of these sizes does the rule that a block be a multiple of the warp size advise against, and why?

> **Problem 3.3 (Four budgets).** On the device of Exhibit 3.7 (2048 resident threads, 32 resident blocks, 65,536 registers to a multiprocessor), and by the model of Box 3.6, find the blocks admitted, the budget that binds and the occupancy for a kernel launched with (a) blocks of 256 threads at 32 registers a thread; (b) blocks of 256 at 64 registers; (c) blocks of 512 at 40 registers.

#### Tier II

> **Problem 3.4 (One dissenter).** A kernel has a branch whose first path costs $a$ and whose second costs $b$. One thread in every 32 takes the second path. (a) By the model of Box 3.5, find the average time a warp spends at the branch when the dissenting threads are gathered into warps of their own, and when there is exactly one in every warp. (b) Show that scattering is the slower by the factor $32(a+b)/(31a+b)$, and evaluate it for $b = a$, $b = 4a$ and $b = a/4$. (c) For what kind of branch is gathering the dissenters most worth its trouble?

> **Problem 3.5 (Sabotage: the transposed index).** The kernel of Box 3.1 is rewritten with one line changed:
>
> ```cuda
> z[x * width + y] = a[y] * b[x];
> ```
>
> Its author tests it on a result 64 wide and 64 high, with the two input vectors equal, compares every element with the right answer, and finds no difference. (a) Why does that test pass? (b) The kernel is then used on a result 70 wide and 45 high. Which threads write within the result, and which beyond it? How many elements of the result are never written? What is the furthest position written? (c) State a test that would have exposed the fault.

#### Tier III

> **Problem 3.6 (A condition aligned with the warps ($\ast$)).** In a one-dimensional launch with blocks of 256 threads, a kernel branches on a condition computed from the thread index alone. For each condition say which warps diverge: (a) the thread index is odd; (b) the thread index is at least 128; (c) the thread index divided by 32, rounded down, is odd; (d) the thread index is at least 100. Then state, and prove, a condition on a function $f$ of the thread index under which no warp diverges at a branch on $f$, and relate it to the guide's "trivial example".

### 3.8 Hints

> **Hint (Problem 3.1).** Definition 3.2 along each axis; then Proposition 3.6, with the thread ID from the guide's formula for a block of two dimensions.

> **Hint (Problem 3.2).** Round up to whole warps.

> **Hint (Problem 3.3).** Charge registers by the warp, and round each warp's charge up before multiplying.

> **Hint (Problem 3.4).** Count the warps of each kind in each arrangement; a warp with a dissenter pays for both paths.

> **Hint (Problem 3.5).** What does the changed line compute when the result is square? And when it is wider than it is high, how large can $x \times \mathit{width} + y$ become?

> **Hint (Problem 3.6).** Consider the thread indices that make up one warp.

### 3.9 Solutions

> **Solution (Problem 3.1).** (a) $x = 3 \times 16 + 9 = 57$ and $y = 1 \times 16 + 2 = 18$. (b) Position $y \times 1000 + x = 18{,}057$. (c) In a block of dimensions $(16, 16)$ the thread ID of index $(9, 2)$ is $9 + 2 \times 16 = 41$; by Proposition 3.6 it runs in warp $\lfloor 41/32 \rfloor = 1$ at lane $41 \bmod 32 = 9$.

> **Solution (Problem 3.2).** (a) 3 warps, none empty. (b) 4 warps, 28 lanes empty. (c) 10 warps, none empty. (d) 32 warps, none empty. The rule that a block be a multiple of the warp size advises against 100: 28 of its fourth warp's 32 lanes carry nothing for the whole kernel, arithmetic paid for and unused.

> **Solution (Problem 3.3).** A block of 256 threads is 8 warps; one of 512 is 16. (a) $32 \times 32 = 1024$ registers a warp, already a multiple of 256; 8192 a block; registers would admit 8 blocks, threads admit $2048/256 = 8$, blocks 32: 8 blocks, 64 warps, occupancy $100\%$, threads and registers binding together. (b) 2048 registers a warp, 16,384 a block: registers admit 4 blocks; 32 warps, $50\%$, registers binding. (c) $40 \times 32 = 1280$ registers a warp, 20,480 a block: registers admit 3 blocks where threads would admit 4; 48 warps, $75\%$, registers binding.

> **Solution (Problem 3.4).** (a) Gathered: of every 32 warps, 31 hold only threads of the first path and spend $a$, and one holds only dissenters and spends $b$; the average is $(31a + b)/32$. Scattered: every warp has threads on both paths and by Proposition 3.9 spends $a + b$. (b) The ratio is $(a+b)\big/\bigl((31a+b)/32\bigr) = 32(a+b)/(31a+b)$: for $b = a$ it is $2$; for $b = 4a$, $160/35 = 4.57$; for $b = a/4$, $40/31.25 = 1.28$. (c) When the rare path is the expensive one. A cheap rare path costs every warp little; an expensive rare path, scattered, is paid for by every warp in full, though one thread in thirty-two needs it.

> **Solution (Problem 3.5).** (a) With $\mathit{width} = \mathit{height}$ the changed line writes the product $a_y b_x$ at the position of row $x$, column $y$: the transpose of the right result. Every position is still written exactly once; and when the two vectors are equal the right result is symmetric, $a_y a_x = a_x a_y$, so its transpose is itself. The test compares a symmetric matrix with its transpose. (b) A thread at column $x$, row $y$ writes position $70x + y$, with $0 \le x \le 69$ and $0 \le y \le 44$. The result has $70 \times 45 = 3150$ positions, and $70x + y < 3150$ exactly when $x \le 44$. So the $45 \times 45 = 2025$ threads with $x \le 44$ write within the result (all but the 45 with $x = y$ to wrong places), and the $25 \times 45 = 1125$ threads with $x \ge 45$ write beyond it, as far as position $70 \times 69 + 44 = 4874$. No two threads write the same position, since $y < 70$; so of the 3150 elements of the result, $3150 - 2025 = 1125$ are never written. (c) Any test on a result that is not square, or on a square result with two different vectors; and a check, with a sentinel, that nothing was written beyond the end. *Demonstrated* (lab 3d, on the host): on 70 by 45, 1125 elements never written and 1125 written past the end, the furthest at position 4874; on 64 by 64 with equal vectors, no element differing from the right answer.

### 3.10 The Reading

Each entry was read at the page; the entry says in what.

- NVIDIA, [*CUDA Programming Guide*](https://docs.nvidia.com/cuda/cuda-programming-guide/) (the current edition; v13.5 was read): §1.2.2 for thread blocks, grids, warps and the hardware model; §2.3 for the built-in variables and for occupancy by example; §3.2.2 for the hardware's own account. It also introduces the tile programming model, §1.2.2.3 and §2.4. Read as web pages, relayed in short fragments.
- NVIDIA, [*CUDA C++ Programming Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Programming_Guide.pdf) (9 June 2025): Chapter 7, "Hardware Implementation", three pages and the best short statement of the warp; §5.2 for the thread hierarchy; §8.2.3 and §8.4.2 on resident warps and on control flow; Table 28 for the limits. Read directly, page by page.
- NVIDIA, [*CUDA C++ Best Practices Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Best_Practices_Guide.pdf) (31 May 2025): Chapter 13, on execution configurations, for occupancy and the rules of thumb; §15.1 on branching; §5.1 for the comparison of host and device threads. Read directly.
- NVIDIA, [*CUDA Runtime API Reference Manual*](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__OCCUPANCY.html), the section on occupancy, for the calculator named in Remark 3.12; and the header *cuda_occupancy.h*, in NVIDIA's repository of CUDA headers, for the rule the remark quotes. Read as web pages.

## Chapter 4. The Launch

*Companion to Chapter Four. The host's side of a kernel: the context; the asynchronous launch and the stream it is written into; the points at which the host waits, written and unwritten; a model in which the slower of host and device sets the pace, fitted to a published experiment; the CUDA graph, which captures a step's launches and replays them with one call, and what it requires; and the data loader that feeds a training loop. A training step and a decoding step are each drawn as launches.*

### 4.1 Part One — The Host Does Not Wait

**Two point nine microseconds.** In 2019 Alan Gray published, on NVIDIA's developer pages, a kernel that the device ran in 2.9 microseconds, launched twenty to a step for a thousand steps, three ways, and the time each way per kernel, "including overheads": with a synchronization after every launch, 9.6 microseconds, "much higher that the kernel execution time"; with the synchronization moved "out of the innermost loop, such that it only occurs after every timestep", 3.8; with the twenty launches captured as a graph, launched once a step and still synchronized once a step, 3.4 (a Tesla V100, CUDA 10.1). The chapter accounts for the three differences, on a model that it owns and Gray does not.

> **Definition 4.1 (Context).** "A CUDA context is analogous to a CPU process. All resources and actions performed within the driver API are encapsulated inside a CUDA context" (*CUDA C++ Programming Guide* 12.9, §21.1). The runtime creates one for each device, "initialized at the first runtime function which requires an active context on this device", and "shared among all the host threads of the application" (§6.2.1).

The first use of a device is therefore slow — "It may take several seconds when calling a CuPy function for the first time in a process" — and a kernel's first launch also pays for its compilation; every lab of the Bench runs a kernel once before timing it.

> **Definition 4.2 (Asynchronous launch; stream).** A kernel launch is *asynchronous*: it is one of the functions that, in the guide's words, "return control to the host thread before the device completes the requested task. Using asynchronous calls, many device operations can be queued up together to be executed by the CUDA driver when appropriate device resources are available" (§6.2.8.1). The queue is a *stream*: "a sequence of commands (possibly issued by different host threads) that execute in order" (§6.2.8.5). To put work into a stream is to *enqueue* it. Launches that name no stream go to the *default stream*. (Not every call is asynchronous: "The cudaMemcpy API is synchronous.")

The current guide adds that an asynchronous call "may return before the asynchronous operation has started", and gives the image: "A stream operates like a work-queue into which programs can add operations"; within one, "An operation in a stream cannot leap-frog other operations." Among the operations that are asynchronous with respect to the host the older guide lists kernel launches, copies within the device's memory, and copies "performed by functions that are suffixed with Async".

So the host does not run a kernel; it enqueues it — writes it down — and goes on. While the device works through the kernels of one layer the host is writing down the next. If the device needs 10 ms for a step's kernels and the host 1 ms to write them down, the host's slowness is hidden entirely: *that is why a loop in an interpreted language can drive the device*. The rule of the chapter: *the host must stay ahead of the device*. PyTorch's tuning guide states the aim in those terms: "to let the CPU run ahead of the accelerator as much as possible to make sure that the accelerator work queue contains many operations."

### 4.2 Part Two — Where the Host Must Wait

> **Definition 4.3 (Synchronization).** To *synchronize* is for the host to wait until work it has queued is complete. "`cudaDeviceSynchronize()` waits until all preceding commands in all streams of all host threads have completed"; a stream may be waited for alone, or merely asked whether it has finished (§6.2.8.5.3).

The guide has two rules for the host, which it gives for the sake of concurrency between streams: "All independent operations should be issued before dependent operations", and "Synchronization of any kind should be delayed as long as possible." The second serves this chapter for a plainer reason, which is ours: a wait throws away the host's head start. While the host waits it enqueues nothing, and when the device finishes the queue is empty, so the device in turn waits for the host to return from its wait and write. (To wait is not, by default, to sleep: the host's thread may spin until the device is done.)

Most waits are not written as waits. A value computed on the device is in device memory; any line of the host's program that needs the value must wait for every kernel ahead of it. PyTorch's list of "operations which require synchronizations":

- printing a tensor that is on the device;
- taking its value as a host number (`item`);
- "memory copies" between host and device;
- "python control flow which depends on results of operations performed on CUDA tensors".

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
% ---- top: with a print after the loss
\node[lbl,anchor=west] at (-2,27) {\textbf{the loss printed every step}};
\node[lbl,anchor=east] at (-2,20) {host};
\node[lbl,anchor=east] at (-2,13) {device};
\node[act,minimum width=16mm] at (8,20) {queue fwd};
\node[wait,minimum width=28mm] at (31,20) {waits for the value};
\node[act,minimum width=8mm] at (50,20) {print};
\node[act,minimum width=20mm] at (65,20) {queue bwd, upd};
\node[act,minimum width=40mm] at (24,13) {forward, loss};
\node[wait,minimum width=14mm] at (53,13) {idle};
\node[act,minimum width=44mm] at (84,13) {backward, update};
\node[act,minimum width=16mm] at (84,20) {queue fwd};
\node[act,minimum width=8mm] at (111,13) {\dots};
% ---- bottom: without
\node[lbl,anchor=west] at (-2,1) {\textbf{no value asked for}};
\node[lbl,anchor=east] at (-2,-6) {host};
\node[lbl,anchor=east] at (-2,-13) {device};
\node[act,minimum width=16mm] at (8,-6) {queue fwd};
\node[act,minimum width=20mm] at (27,-6) {queue bwd, upd};
\node[act,minimum width=16mm] at (46,-6) {queue fwd};
\node[act,minimum width=20mm] at (65,-6) {queue bwd, upd};
\node[act,minimum width=40mm] at (24,-13) {forward, loss};
\node[act,minimum width=44mm] at (67,-13) {backward, update};
\node[act,minimum width=22mm] at (101,-13) {forward \dots};
\draw[flow] (0,-20) -- (114,-20);
\node[lbl,anchor=north] at (57,-21) {time};
\end{tikzpicture}
```

**Exhibit 4.1.** A training step as launches. Above, a line that prints the loss makes the host wait for the forward pass and leaves the device idle while the host returns from its wait, prints, and queues the rest. Below, the host queues the whole step and the next, and the device's queue is never empty. Schematic: the widths are not measurements.

**Inference.** Generating text has a wait in its structure: after every token the host must learn which requests have finished and decide the next batch, and for that it needs the tokens. At decode a step is short, so the wait, and the host's work that follows it while the device has nothing queued, are a large part of it. The builders of one serving engine published a profile in which "29% of the total execution time is spent on scheduling, including gathering the LLM results from the last step, scheduling the requests to run for the next step, and preparing these requests as inputs", and gave two remedies. For the scheduling: "multi-step scheduling, which performs scheduling and input preparation once and runs the model for n consecutive steps." And, separately, for the examining of each token, where the engine, "after generating each token […] moved the model output from GPU to CPU, checked the stopping criteria to determine if the request had finished, and then executed the next step": "asynchronous output processing, which overlaps the output processing with model execution. Instead of processing the output immediately, vLLM now delays it, performing the processing of the n-th step output while executing the n+1-th step. This approach assumes that no request from the n-th step has met the stopping criteria, incurring a slight overhead of executing one additional step per request" (vLLM, September 2024; the statements are of that version). Another engine's builders describe the same from the scheduler's side: "we can overlap the CPU scheduling with the GPU computation. The scheduler runs one batch ahead and prepares all the metadata required for the next batch" (SGLang, 2024). *That is why a serving engine overlaps its scheduling with the previous step*: the host, brought level by a wait it cannot remove, contrives to get ahead again.

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
\node[lbl,anchor=west] at (-2,27) {\textbf{each token examined before the next step}};
\node[lbl,anchor=east] at (-2,20) {host};
\node[lbl,anchor=east] at (-2,13) {device};
\node[wait,minimum width=18mm] at (9,20) {waits};
\node[act,minimum width=16mm] at (27,20) {examine 1};
\node[wait,minimum width=18mm] at (45,20) {waits};
\node[act,minimum width=16mm] at (63,20) {examine 2};
\node[wait,minimum width=18mm] at (81,20) {waits};
\node[act,minimum width=18mm] at (9,13) {step 1};
\node[wait,minimum width=16mm] at (27,13) {idle};
\node[act,minimum width=18mm] at (45,13) {step 2};
\node[wait,minimum width=16mm] at (63,13) {idle};
\node[act,minimum width=18mm] at (81,13) {step 3};
\node[lbl,anchor=west] at (-2,1) {\textbf{step $n$ examined while step $n+1$ runs}};
\node[lbl,anchor=east] at (-2,-6) {host};
\node[lbl,anchor=east] at (-2,-13) {device};
\node[act,minimum width=16mm] at (26,-6) {examine 1};
\node[act,minimum width=16mm] at (44,-6) {examine 2};
\node[act,minimum width=16mm] at (62,-6) {examine 3};
\node[act,minimum width=18mm] at (9,-13) {step 1};
\node[act,minimum width=18mm] at (27,-13) {step 2};
\node[act,minimum width=18mm] at (45,-13) {step 3};
\node[act,minimum width=18mm] at (63,-13) {step 4};
\node[act,minimum width=18mm] at (81,-13) {step 5};
\draw[flow] (0,-20) -- (96,-20);
\node[lbl,anchor=north] at (48,-21) {time};
\end{tikzpicture}
```

**Exhibit 4.2.** A decoding loop as launches. Above, the host examines each step's tokens before queueing the next step. Below, it examines step $n$ while the device runs step $n+1$; a request that had finished at step $n$ is run for one step more than it needed. Schematic.

**Timing.** "A consequence of the asynchronous computation is that time measurements without synchronizations are not accurate" (PyTorch); "a common pitfall in GPU programming is to mistakenly measure the elapsed time using CPU timing utilities" (CuPy). A clock stopped when a launch returns has timed the writing down, not the kernel. Every lab of the Bench synchronizes before it reads the clock; Problem 4.5 prices a report that did not. The runtime's finer instrument is the *event*, recorded into a stream like any other work: "An event has completed when all tasks — or optionally, all commands in a given stream — preceding the event have completed", and the time elapsed between two may be asked for (§6.2.8.8). PyTorch offers events as the alternative to synchronizing.

### 4.3 Part Three — What a Launch Costs

Writing a kernel down is not free: "The CPU has to launch every CUDA kernel that an inference fans out, and each launch costs on the order of microseconds of host time. For models with many small kernels, that launch overhead can exceed the actual GPU work and become the bottleneck" (NVIDIA, the TensorRT documentation).

> **Model — Box 4.1: host and device as two workers in line**
> The host needs time $h$ to enqueue one launch; the device needs time $k$ to run one kernel; the host needs time $w$ to resume after a wait. *Counted*: those three times. *Ignored*: any cost of a launch that falls on the device, any limit on the length of the queue, and everything that makes $h$, $k$ or $w$ vary from launch to launch. Like the roofline, the model is a floor under the time, and is fitted, not tested, where it has as many unknowns as there are figures.

> **Proposition 4.4 (The slower sets the pace).** Under the model of Box 4.1, for a long run of launches: (i) if the host waits for each kernel before enqueuing the next, each takes $h + k + w$; (ii) if it never waits, each takes $\max(h, k)$, and the device is busy for the fraction $k / \max(h, k)$ of the time; (iii) if it waits once after every step of $m$ launches, a step takes $mh + k + w$ when $h \ge k$ and $h + mk + w$ when $h < k$.

*Proof.* (i) If the host waits, the enqueuing of a launch, the running of its kernel and the host's resuming cannot overlap with each other or with their neighbours, so their times add. (ii) If it does not wait, the host finishes enqueuing the $n$th launch at time $nh$, and the device, which runs kernels in order and can start one only when it is enqueued and the last is done, finishes the $n$th at time $f_n = \max(f_{n-1}, nh) + k$. If $h \ge k$ then $f_n = nh + k$: one kernel every $h$, the device idle $h - k$ between them. If $h < k$ then $f_n = h + nk$: one kernel every $k$, the device never idle after the first. In both cases the time per kernel tends to $\max(h, k)$. (iii) Within a step the host does not wait, so the device finishes the step's last kernel at $f_m$; the host then resumes, taking $w$, and the next step begins from an empty queue. ∎

| Gray's arrangement | per kernel | device busy | device idle |
| --- | --- | --- | --- |
| a wait after every launch | 9.6 | 30.2% | 6.7 |
| a wait after every step of twenty | 3.8 | 76.3% | 0.9 |
| a graph of twenty, a wait a step | 3.4 | 85.3% | 0.5 |

**Exhibit 4.3.** Gray's three timings, in microseconds, against 2.9 of work on the device (his figures; the shares computed by lab 4d). Of the fall from 9.6 to 3.4, $93.5\%$ came from ceasing to wait after each kernel and $6.5\%$ from the graph.

Gray's words for the changes are exact. With a wait after each launch "any overheads associated with each launch will be fully exposed"; with the wait moved out, a kernel can be launched before the last completes, "allowing launch overhead to be hidden behind kernel execution", and yet "there still exists overhead associated with multiple launches"; with the graph, "The remaining overheads are due to the necessary steps required to launch each graph on the GPU".

*The course's reading*, which is a fit of Box 4.1 and no more (lab 4d). The three arrangements are cases (i) and (iii) of Proposition 4.4, and a graph launched by one call of cost $g$, with $m = 20$ and $k = 2.9$:

$$h + k + w = 9.6, \qquad 20h + k + w = 20 \times 3.8 = 76, \qquad g + 20k + w = 20 \times 3.4 = 68 .$$

Subtracting the first from the second, $19h = 66.4$ and $h = 3.49$; then $w = 3.21$ and $g = 6.79$. The fit is consistent with itself: $h$ exceeds $k$, as the second equation assumed, and had the device been the slower a step would have taken $h + 20k + w = 64.7$, or 3.24 a kernel, not the 3.8 measured. So on this reading the host needed about three and a half microseconds to enqueue a launch, a little over three to resume after a wait, and about seven to launch a graph of twenty kernels — two launches' worth for the work of twenty. With the wait moved out the device was still idle a quarter of the time *because the host could not enqueue as fast as the device could run*; the graph removed that, and what was left was a twentieth of one graph launch and one wait. The third equation takes a kernel to run no faster inside a graph; PyTorch reports that kernels in a replay "execute slightly faster", and if so $g$ is somewhat more than 6.79. Three unknowns from three figures test nothing; Gray puts the gaps down to "a combination of CPU and GPU launch overheads", which the model lumps into $h$; and his 2.9 is a profiler's figure where the others are a wall clock's, of which he warns that "the profiler adds some additional launch overhead".

| Kernel, $k$ | Waited, $h + k + w$ | Queued, $\max(h,k)$ | Device busy |
| --- | --- | --- | --- |
| 1 | 8 | 4 | 25% |
| 3 | 10 | 4 | 75% |
| 10 | 17 | 10 | 100% |
| 100 | 107 | 100 | 100% |
| 10,000 | 10,007 | 10,000 | 100% |

**Exhibit 4.4.** The model of Box 4.1 for an illustrative $h$ of 4 microseconds and $w$ of 3 (lab 4d); the device's share is of the queued arrangement. A program whose kernels are longer than $h$ does not see the host at all; one whose kernels are shorter is paced by it.

So a program, like a kernel, is bound by one of two things. The TensorRT documentation has the name: a workload is *enqueue-bound* when the "Enqueue Time" — "the host latency to enqueue an inference, including calling H2D/D2H CUDA APIs, running host-side heuristics, and launching CUDA kernels" — exceeds the device's: "If this is longer than the GPU Compute Time, the GPU can be underutilized, and the throughput can be dominated by host-side overhead." The condition is small kernels, and many of them, and it arises in both workloads:

- *Inference, a model of many small kernels*: the TensorRT sentence that opens this Part. Decoding for a small batch is the nearest case: apart from the multiplications that must read the weights (Chapter 2), each kernel of a step works on a few tokens and is soon over.
- *Training, spread across many devices.* "When DL workloads are strong-scaled to many GPUs for performance, the time taken by each GPU operation diminishes to just a few microseconds and, in these cases, the high work submission latencies of frameworks often lead to low utilization of the GPU" (an article on PyTorch's pages, written of training).

The same article has the general statement: "Processing meta-data is a fixed cost while the cost of the computational work done by the GPUs is positively correlated with batch size. For large batch sizes, CPU overhead is a negligible percentage of total run time cost, but at small batch sizes CPU overhead can become larger than GPU run time. When that happens, GPUs go idle between kernel calls."

**Exhibit 4.5.** *Awaiting the device run.* Lab 4a times one kernel at two sizes, with a wait after every launch and with one wait at the end, sets the ratios beside Proposition 4.4, reports the host's cost of a launch through CuPy — the clock read when a train of launches has been enqueued and before any wait — and shows a clock stopped when the launch returns against one stopped after a synchronization.

In a framework $h$ is more than the driver's share: "CPU cores process meta-data like tensor shapes in order to prepare arguments needed to launch GPU kernels" — for every kernel, every step, though the answer does not change.

### 4.4 Part Four — The Captured Graph

> **Definition 4.5 (CUDA graph).** "A graph is a series of operations, such as kernel launches, connected by dependencies, which is defined separately from its execution. This allows a graph to be defined once and then launched repeatedly" (§6.2.8.7). Its use has three stages: *definition*; *instantiation*, which "performs much of the setup and initialization of work with the aim of minimizing what needs to be done at launch"; and *execution*, "any number of times without repeating the instantiation."

The guide gives the reason in the terms of Part Three: the host's preparation for each kernel is "an overhead cost which must be paid for each kernel that is issued. For a GPU kernel with a short execution time, this overhead cost can be a significant fraction of the overall end-to-end execution time."

> **Definition 4.6 (Stream capture).** A graph may be defined by *stream capture*. A stream is placed in capture mode, and "When a stream is being captured, work launched into the stream is not enqueued for execution. It is instead appended to an internal graph that is progressively being built up" (§6.2.8.7.3); ending the capture returns the graph. Capture is not permitted on the legacy default stream — the NULL stream, which is the one CuPy uses when no other has been made current, so that lab 4b makes a stream of its own. It makes it non-blocking because, while a stream not so created is being captured, "any attempted use of the legacy stream is invalid" (§6.2.8.7.3.2).

> **Kernel — Box 4.2: a step captured and replayed**
> In C++, on the host, in the forms the current runtime reference prints (the guide of Release 12.9 and Gray's listing show earlier forms of the first call and of the instantiation): any code that launches into the stream may stand between the first call and the second.
>
> ```cuda
> cudaStreamBeginCapture(stream, cudaStreamCaptureModeGlobal);
> kernel_A<<<grid, block, 0, stream>>>(a, b);     // captured, not run
> kernel_B<<<grid, block, 0, stream>>>(b, c);     // captured, not run
> cudaStreamEndCapture(stream, &graph);
>
> cudaGraphInstantiate(&graphExec, graph, 0);     // prepared once
> for (int step = 0; step < steps; ++step)
>     cudaGraphLaunch(graphExec, stream);         // the whole step: one call
> cudaStreamSynchronize(stream);
> ```
>
> At the Bench, from Python (lab 4b): the stream is one made for the purpose, and the arrays exist before capture begins.
>
> ```python
> stream = cupy.cuda.Stream(non_blocking=True)
> with stream:
>     stream.begin_capture()
>     for _ in range(16):
>         saxpy(grid, block, args)                # captured, not run
>     graph = stream.end_capture()
> for _ in range(steps):
>     graph.launch(stream)                        # sixteen launches: one call
> stream.synchronize()
> ```

What a replay skips, in PyTorch's words: "a graph replay skips all layers of argument setup and kernel dispatch, including Python, C++, and CUDA driver overheads. Under the hood, a replay submits the entire graph's work to the GPU with a single call to `cudaGraphLaunch`." In the model of Box 4.1 a step of $m$ kernels costs the host $mh$ launch by launch and one call's cost $g$ as a graph, so that a step takes $\max(mh, mk)$ or $\max(g, mk)$: the graph helps exactly when $h > k$ and $g < mh$ (Problem 4.4), that is, when the program is bound by the host and one call costs less than the launches it replaces. For sixteen kernels of 1 microsecond, with $h = 4$ and $g = 10$, the step falls from 64 to 16; for two hundred kernels of 100 microseconds it does not change at all (lab 4d). And the saving is host time and little else: "Kernels in a replay also execute slightly faster on the GPU, but eliding CPU overhead is the main benefit." Exhibit 4.3 is the measure of it in one experiment: the graph took 3.8 to 3.4, the host's twenty launches of 3.5 becoming one of about 7. (The guide claims a second benefit, not priced here: a graph presented whole "enables optimizations which might not be possible with the piecewise work submission mechanism of streams.")

**Exhibit 4.6.** *Awaiting the device run.* Lab 4b captures a step of sixteen small launches, checks that nothing ran during the capture and that a replay does what the launches do, and times a step launch by launch against a step replayed.

**What a captured graph requires.** A graph replays the same kernels with the same arguments. "For pointer arguments this means the same memory addresses are used. By filling input memory with new data (e.g., from a new batch) before each replay, you can rerun the same work on new data." Three consequences:

- *New data goes to the old place*: copy it there, replay, read the result from where it was written before.
- *Shapes are fixed.* "Dynamic shapes are prohibited. The graph assumes every tensor in the captured op sequence has the same size and layout in every replay." An engine that uses a graph at decode captures one for each of a list of batch sizes: SGLang's server has an argument for the "Explicit list of batch sizes to capture for the decode CUDA graph".
- *No wait in the middle.* "Ops that synchronize the CPU with the GPU (e.g., `.item()` calls) are prohibited"; "Dynamic control flow (based on CPU or GPU data) is prohibited, unless it is based on GPU data and implemented via higher order operator torch.cond()". During the capture nothing ran, so there was nothing for the host to decide upon.

A graph and a wait are opposites: a wait is the host insisting on a say in what happens next, and a graph is the host agreeing beforehand to have none until the recording has played. Both workloads use graphs where a step can be written down complete: at decode and at prefill, by default, in the engine just named (its page gives the defaults and no reason for them), while NVIDIA's inference runtime supports capturing one for a whole inference; in training, where PyTorch offers to graph a model's forward pass and, separately, its backward pass.

### 4.5 Part Five — Feeding the Loop

The device must also be given something to compute on. In training that is data, prepared on the host, and PyTorch's *data loader* prepares it by default in the loop itself: "The default setting for DataLoader is num_workers=0, which means that the data loading is synchronous and done in the main process. As a result the main training process has to wait for the data to be available to continue the execution." While the host prepares a batch it enqueues nothing. What that costs depends on whether the loop also waits for the device. If it does — if it reads its loss every step — nothing overlaps, and this is the first row of Exhibit 4.3 at a thousand times the scale. If it does not, the device runs one step while the host prepares the next batch, and the loop is a single worker: the slower of the two sets the pace. (The page says that the main process waits; that the device then idles is this chapter's inference, from Proposition 4.4.) The remedy is the same: "Setting num_workers > 0 enables asynchronous data loading and overlap between the training and data loading". The workers are separate processes, because "Within a Python process, the Global Interpreter Lock (GIL) prevents true fully parallelizing Python code across threads."

> **Proposition 4.7 (Workers enough).** Let a batch take time $l$ to prepare and a step take the device time $d$. Prepared in the loop when asked for, by a loop that waits for each step's result before it asks for the next batch, a step takes $l + d$ and the device is busy $d/(l+d)$ of the time. Prepared in the loop by a loop that never waits, a step takes $\max(l, d)$. Prepared ahead by $p$ workers, a step takes $\max(d,\ l/p)$, and the device is busy throughout when $p \ge l/d$.

*Proof.* If the loop waits, preparation and step alternate and their times add. If it does not, the launch returns at once and the device runs step $n$ while the host prepares batch $n+1$: this is Proposition 4.4 with $h = l$ and $k = d$. With $p$ workers each producing a batch every $l$, batches arrive every $l/p$: the same, with $h = l/p$. ∎

| Loader, $l = 40$ ms; device, $d = 10$ ms | A step takes | Device busy |
| --- | --- | --- |
| in the loop, which waits for each step | 50 ms | 20% |
| in the loop, which never waits | 40 ms | 25% |
| 1 worker preparing ahead | 40 ms | 25% |
| 2 workers | 20 ms | 50% |
| 3 workers | 13.3 ms | 75% |
| 4 workers | 10 ms | 100% |
| 8 workers | 10 ms | 100% |

**Exhibit 4.7.** Proposition 4.7 for an illustrative loader and device (lab 4d). Below $l/d = 4$ workers the loader sets the pace of training, whatever the card.

The last link is the copy from host memory to device memory, which can be made without the host waiting only from *pinned*, or page-locked, host memory: "Host to GPU copies are much faster when they originate from pinned (page-locked) memory"; from ordinary memory "a pageable tensor must be copied to pinned memory before being sent to GPU" (PyTorch). It is not free — "Page-locking excessive amounts of memory […] may degrade system performance, since it reduces the amount of memory available to the system for paging" (the CUDA runtime manual) — and it belongs with transfers, in Chapter 5.

The host must supply three things ahead of time: the kernels, written into the queue before the device is ready for them; the decisions, made a step in advance or once for all in a recording; and the data, prepared by workers while the device is busy.

**Exhibit 4.8.** *Awaiting the device run.* Lab 4c runs a training loop in miniature against a loader that takes twice as long to produce a batch as the device takes to consume one, three ways — each batch prepared when asked for by a loop that waits for every step, the same by a loop that never waits, and batches prepared ahead by two loader threads — and sets the three beside Proposition 4.7, which gives $3d$, $2d$ and $d$. The three device labs of this chapter are authored, their kernels compile and compute correctly on the host, and none has yet been run on a device; no figure from them is quoted here until they have been.

### 4.6 The Bill

A launch is asynchronous: the host writes a kernel into a stream and returns, and the device works through the stream in order. The host must stay ahead of the device, and falls behind in three ways. It waits: to synchronize throws away its head start, and most waits are unwritten — printing a result, taking its value, copying it back, branching on it. It enqueues too slowly: each launch costs the host some microseconds, the slower of host and device sets the pace (Proposition 4.4), and a program of many small kernels is bound by the host; the CUDA graph captures a step's launches and replays them with one call, saving host time and little else, and requires fixed shapes, fixed places in memory and no waits. And it fails to feed the loop: a loader that prepares batches when asked supplies them no faster than one process can, and a quicker device idles; $l/d$ workers preparing ahead keep it fed (Proposition 4.7). The chapter's bill is paid on the wrong machine: not one operation in it was arithmetic on the device. Every cost was host time during which the device stood unused — 2.9 microseconds of work in 9.6 of time.

**The register.** *Debts issued*: pinned memory and the two copies a transfer from pageable memory makes (payable in Chapter 5). *Debts paid*: none. *The audio chapter*: 5,989 spoken words. *The Bench*: lab 4a (what a launch costs), lab 4b (a graph captured and replayed) and lab 4c (the starved device) are device labs, authored and unverified — Exhibits 4.5, 4.6 and 4.8 await them; lab 4d (ahead of the device, by hand) is a pencil lab, run.

### 4.7 Problems

#### Tier I

> **Problem 4.1 (Three figures).** From Gray's four figures — 2.9, 9.6, 3.8 and 3.4 microseconds — find, for each of the three arrangements, the fraction of the time for which the device was working. Of the whole improvement from the first arrangement to the third, what share was got by ceasing to wait, and what share by the graph?

> **Problem 4.2 (Find the waits).** Each line is in a training loop, after the loss has been computed on the device. Which of them make the host wait for the device, and why? (a) The loss is added to a running total kept on the device. (b) The loss is printed. (c) The loop stops if the loss is not a number. (d) The backward pass is launched. (e) Every hundredth step, the loss is copied to the host and written to a log.

> **Problem 4.3 (Workers enough).** A batch takes 40 ms to prepare and the device 10 ms to train on it. What does a step take, and for what fraction of it is the device busy, with the batch prepared in the loop, by a loop that waits for each step's result; by a loop that never waits; with one worker preparing ahead; with three; with four? How many workers are needed if a faster card halves the device's time?

#### Tier II

> **Problem 4.4 (When a graph helps).** In the model of Box 4.1, a step consists of $m$ kernels of time $k$ each; launch by launch the host needs $h$ for each, and as a graph a single call of cost $g$ for all. (a) Find the time of a step each way when the host never waits. (b) Show that the graph shortens the step if and only if $h > k$ and $g < mh$, and that the most it can save is the factor $h/k$. (c) Evaluate both ways for $m = 16$, $k = 1$ and for $m = 200$, $k = 100$, with $h = 4$ and $g = 10$ microseconds.

> **Problem 4.5 (Sabotage: the benchmark).** A report claims: "Our saxpy kernel processes $2^{26}$ single-precision elements in 12 microseconds on an H100." The timing code starts a clock, launches the kernel, and stops the clock. (a) Without running anything, show from Chapter 2 that the claim cannot be true, and find the least time the kernel can take on that card. (b) What did the code measure? (c) Correct it in one line, and say why the corrected code is itself not a measurement of the kernel alone.

#### Tier III

> **Problem 4.6 (The price of looking late ($\ast$)).** A decoding loop examines each step's output while the next step runs, so that a request which finishes at step $n$ is run for one step more. Let a request produce $L$ tokens, let a step take the device time $d$ whether or not a finished request is in the batch, and let examining a step's output take the host time $e \le d$. Compare the time for a request to complete, and the device's work wasted, under the two arrangements of Exhibit 4.2. For what lengths $L$ is looking late the better bargain, and what does a batch in which requests finish at different steps change?

### 4.8 Hints

> **Hint (Problem 4.1).** A fraction of what? Each arrangement gives a time per kernel.

> **Hint (Problem 4.2).** Ask of each line whether the host needs a value that exists only on the device.

> **Hint (Problem 4.3).** Proposition 4.7; the number of workers needed is a ratio.

> **Hint (Problem 4.4).** Proposition 4.4, applied to a whole step.

> **Hint (Problem 4.5).** Chapter 2 bounds a kernel's time from below by two quotients; one of them settles it.

> **Hint (Problem 4.6).** Count steps of the device and examinations by the host along each timeline.

### 4.9 Solutions

> **Solution (Problem 4.1).** $2.9/9.6 = 30.2\%$, $2.9/3.8 = 76.3\%$ and $2.9/3.4 = 85.3\%$. The improvement is $9.6 - 3.4 = 6.2$ microseconds a kernel, of which $9.6 - 3.8 = 5.8$, or $93.5\%$, came from ceasing to wait and $3.8 - 3.4 = 0.4$, or $6.5\%$, from the graph.

> **Solution (Problem 4.2).** (a) No wait: the addition is another kernel, queued behind the loss; no value comes to the host. (b) A wait: to print the value the host must have it, and it does not exist until the forward pass has run. (c) A wait, and the one most easily missed: a branch in the host's program on a value computed by the device. (d) No wait: a launch. (e) A wait, once in a hundred steps: the copy to the host needs the value; done rarely, its cost is spread over a hundred steps.

> **Solution (Problem 4.3).** In a loop that waits: $40 + 10 = 50$ ms a step, the device busy $20\%$. In a loop that never waits: $\max(40, 10) = 40$ ms, $25\%$, the loop being a single worker. One worker ahead: $\max(10, 40) = 40$ ms, $25\%$. Three: $\max(10, 13.3) = 13.3$ ms, $75\%$. Four: $10$ ms, $100\%$. With a card twice as fast, $d = 5$ ms and $l/d = 8$ workers are needed: a faster device needs a faster loader, or its speed is not seen.

> **Solution (Problem 4.4).** (a) Launch by launch the host needs $mh$ and the device $mk$ for a step; never waiting, a step takes $\max(mh, mk) = m\max(h, k)$ by Proposition 4.4. As a graph the host needs $g$ and the device $mk$: a step takes $\max(g, mk)$. (b) If $h \le k$ the first is $mk$ and the second is at least $mk$: no gain. If $h > k$ the first is $mh$, and the second is less than $mh$ exactly when $g < mh$ (since $mk < mh$ already). The second is never below $mk$, so the factor saved is at most $mh/mk = h/k$. (c) $m = 16$, $k = 1$: $\max(64, 16) = 64$ against $\max(10, 16) = 16$, four times, which is $h/k$. $m = 200$, $k = 100$: $20{,}000$ either way; the program is bound by the device and the graph buys nothing.

> **Solution (Problem 4.5).** (a) Saxpy moves 12 bytes an element (Box 1.4): $12 \times 2^{26} = 805{,}306{,}368$ bytes. In 12 microseconds that is $67.1$ TB/s, twenty times the 3.35 TB/s the maker prints for the card's memory. By Proposition 2.4 the kernel cannot take less than $(805 \times 10^{6}) / (3.35 \times 10^{12})$ seconds, which is 240 microseconds. (b) The launch. The call returned when the kernel had been written into the stream; the clock was stopped before the kernel had run, perhaps before it had begun. Twelve microseconds is of the right order for enqueuing one launch from Python. (c) Synchronize before stopping the clock. The corrected figure includes the launch and the host's return from the wait; for a kernel of hundreds of microseconds those are a few parts in a hundred, and for a small kernel they are most of what is measured — which is why the Bench times trains of launches under one synchronization. *Demonstrated* by arithmetic (lab 4d): 805 MB; 67.1 TB/s; 20.0 times the printed bandwidth; a least time of 240 microseconds.

### 4.10 The Reading

Each entry was read at the page; the entry says in what. The guide of Release 12.9 was read in its PDF, page by page; the rest were read at their makers' own web pages.

- A. Gray, ["Getting Started with CUDA Graphs"](https://developer.nvidia.com/blog/cuda-graphs/), NVIDIA developer blog, 5 September 2019. Short; the experiment of Exhibit 4.3, with its code. Read twice: the second time for where each arrangement waits.
- NVIDIA, [*CUDA C++ Programming Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Programming_Guide.pdf): §6.2.8, "Asynchronous Concurrent Execution", for streams, synchronization and graphs; §21.1 for contexts. The [current guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) treats the same in its §2.5 and §4.2.
- PyTorch, ["CUDA semantics"](https://docs.pytorch.org/docs/stable/notes/cuda.html), the sections on asynchronous execution and on CUDA graphs; and the [*Performance Tuning Guide*](https://docs.pytorch.org/tutorials/recipes/recipes/tuning_guide.html) for the list of operations that synchronize and for the data loader.
- PyTorch, ["Accelerating PyTorch with CUDA Graphs"](https://pytorch.org/blog/accelerating-pytorch-with-cuda-graphs/): the host's overhead at small batches and in training on many devices.
- The vLLM team, ["vLLM v0.6.0: 2.7x Throughput Improvement and 5x Latency Reduction"](https://vllm.ai/blog/2024-09-05-perf-update), 5 September 2024; and the SGLang team, ["SGLang v0.4: Zero-Overhead Batch Scheduler, Cache-Aware Load Balancer, Faster Structured Outputs"](https://lmsys.org/blog/2024-12-04-sglang-v0-4/), 4 December 2024. Two engines' own accounts of a host that could not keep ahead, and what was done.
- NVIDIA, [*CUDA Runtime API Reference Manual*](https://docs.nvidia.com/cuda/cuda-runtime-api/), 13.5: stream management and graph management, for the calls of Box 4.2; and the entries on page-locked allocation, for the warning quoted in Part Five.
- NVIDIA, [the TensorRT documentation](https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/optimization.html), "Inference with CUDA Graphs", and its chapter on benchmarking for enqueue-bound workloads.

## Chapter 5. Where the Bytes Live

*Companion to Chapter Five. The device's memory, shelf by shelf; the 32-byte transaction, and the coalescing of a warp's accesses into as few transactions as their addresses allow; shared memory, the barrier and the banks; a framework's caching allocator and the fragmentation that kills a run with memory reserved and unallocated; a KV cache kept in pages, and the price of the indirection; and the bus to the host, with the two copies a transfer from pageable memory makes. An allocator's pool and a block table are each followed to memory.*

### 5.1 Part One — The Shelves

**Twelve point eight.** NVIDIA's *CUDA C++ Best Practices Guide* measures one kernel, the product of a matrix and its own transpose, three times on a Tesla V100, by its *effective bandwidth*: "$((B_r + B_w) \div 10^9) \div \text{time}$", the bytes the program read and wrote, in GB/s. Written innocently: 12.8 GB/s, on a card whose memory has a "peak theoretical bandwidth" of 898 GB/s. With its reads rearranged through shared memory: 140.2. With one column of padding added to an array: 199.4. The arithmetic was the same in all three. The chapter accounts for both changes.

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
% the chip
\draw[thick] (0,0) rectangle (78,44);
\node[lbl,anchor=south west] at (0,44) {the chip};
\foreach \i in {0,1,2} {
  \draw (3+\i*18,20) rectangle (19+\i*18,41);
  \node[unit,minimum width=13mm] at (11+\i*18,36) {registers};
  \node[mem,minimum width=13mm,align=center] at (11+\i*18,26.5) {shared\\ $+$ L1};
}
\node[lbl] at (64,30) {\dots\ one per};
\node[lbl] at (64,26) {multiprocessor};
\node[mem,minimum width=70mm] at (39,9) {L2 cache, shared by all multiprocessors};
% global memory
\node[mem,minimum width=34mm,minimum height=20mm,align=center] (gm) at (106,22) {global memory\\ (the device's DRAM)};
\draw[flow,very thick] (78,22) -- (gm.west);
\node[lbl,anchor=south] at (83.5,23) {roof};
% host
\node[unit,minimum width=30mm,minimum height=12mm,align=center] (host) at (106,-10) {host memory};
\draw[flow] (gm.south) -- (host.north);
\node[lbl,anchor=west] at (107,2) {the bus (PCI Express)};
\end{tikzpicture}
```

**Exhibit 5.1.** The shelves. Registers and shared memory belong to a multiprocessor; shared memory and the first-level cache are one physical memory, the *unified data cache*; the second-level cache serves the whole chip; global memory is reached at the rate that Chapter 2 called the roof; the host lies beyond a bus. Schematic, after Figure 2 of the best-practices guide.

> **Definition 5.1 (The memory spaces of a kernel).** "Each thread has private local memory. Each thread block has shared memory visible to all threads of the block and with the same lifetime as the block. All threads have access to the same global memory" (*CUDA C++ Programming Guide* 12.9, §5.3; section numbers in this chapter are that edition's unless the current guide is named). *Global memory* is "the DRAM attached to the GPU", so called "because it is accessible to all SMs in the GPU" (the current guide, §1.2.3.1). *Shared memory* "is physically located on each SM and uses the same physical resource as the L1 cache, the unified data cache" (§2.3.3.2). *Local memory* holds a thread's automatic variables that are not in registers — arrays, large structures, and "any variable if the kernel uses more registers than available (this is also known as register spilling)".

| Memory | On chip | Scope | Lifetime | On compute capability 9.0 |
| --- | --- | --- | --- | --- |
| Register | yes | 1 thread | thread | 64 K of 32 bits per multiprocessor; at most 255 a thread |
| Shared | yes | the block | block | at most 227 KB a block, of a unified data cache of 256 KB |
| Local | no | 1 thread | thread | at most 512 KB a thread |
| Global | no | all threads, and the host | until freed | 80 GB on an H100; an L2 cache of 50 MB |

**Exhibit 5.2.** The spaces a kernel reads and writes: the first four columns from the best-practices guide's Table 1 (constant and texture memory omitted), the last from the programming guide's table of specifications and, for the card, from NVIDIA's article on the Hopper architecture, whose figures were given as preliminary. $64\,\text{K} \times 4$ bytes is 256 KB of registers; the shared memory may be set as high as 228 KB, of which 1 KB is kept for the system, and $256 - 228 = 28$ KB then remain as first-level cache (lab 5c).

Three remarks on the table. *Local is not near*: "Local memory is so named because its scope is local to the thread, not because of its physical location. In fact, local memory is off-chip. Hence, access to local memory is as expensive as access to global memory." *The cache you run yourself is carved from the one that runs itself*: "using shared memory reduces the size of the usable L1 cache for a kernel", and the division is set for each kernel, by the driver or by a hint from the program. *No price list*: the guides give an order — "Global, local, and texture memory have the greatest access latency, followed by constant memory, shared memory, and the register file" — and for registers "zero extra clock cycles per instruction"; this volume found no latency for any level at the maker's pages and prints none.

Beyond the device is the host, across a bus: for the H100, "64 GB/sec in each direction" on PCI Express, preliminary like the rest of that article's figures. Against Chapter 2's 3.35 TB/s for the card's memory, from the card's own page, that is a ratio of 52; against the article's own 3000 GB/sec, 47; and for the V100 of the opening, 898 against 16 GB/s, 56. The quotients are this volume's (lab 5c). Registers and shared memory hold kilobytes and a model holds gigabytes, so nearly every byte begins and ends in global memory, and there are two crafts: to fetch from it in the cheapest pattern (Part Two), and to fetch each byte as few times as possible (Part Three).

### 5.2 Part Two — Thirty-Two Bytes at a Time

> **Definition 5.2 (Memory transaction; coalescing).** "Global memory is accessed via 32-byte memory transactions" (the current guide, §2.3.4.1): a *memory transaction* fetches one 32-byte segment, aligned to 32 bytes. "Global memory loads and stores by threads of a warp are coalesced by the device into as few as possible transactions" (best practices, §12.2.1): the accesses "will coalesce into a number of transactions equal to the number of 32-byte transactions necessary to service all of the threads of the warp." An access is *coalesced* to the degree that the bytes transferred are bytes used.

> **Model — Box 5.1: a warp's access, counted in transactions**
> One warp executes one instruction that reads or writes a 4-byte word in each of its 32 threads. *Counted*: the number $T$ of distinct 32-byte segments that the 32 addresses touch; the bytes moved, $32T$; the bytes used, 4 for each distinct word. The *utilization* is $u = \text{used}/\text{moved}$. *Ignored*: the caches, which may hold a segment that a neighbouring warp fetched; the memory's own behaviour; address translation. The model counts and does not predict: a kernel may do somewhat better than its count.

> **Trace — Box 5.2: one warp, one read, three patterns**
> The cast: a warp of 32 threads, numbered 0 to 31; an array of 4-byte words in global memory beginning on a segment boundary, eight words to a segment.
>
> 1. *Thread $k$ reads word $k$.* The words are 0 to 31: 128 bytes, segments 0 to 3. Four transactions; 128 bytes moved, 128 used; $u = 100\%$.
> 1. *Thread $k$ reads word $2k$* (a *stride* of 2). The words run from 0 to 62, segments 0 to 7. Eight transactions; 256 bytes moved, 128 used; $u = 50\%$: "half the elements in the transaction are not used and represent wasted bandwidth".
> 1. *Thread $k$ reads word $8k$*, or any stride of 8 or more. Every word is in a segment of its own. Thirty-two transactions; 1024 bytes moved, 128 used; $u = 12.5\%$: "the warp will be forced to issue a 32-byte memory transaction for each thread".

> **Proposition 5.3 (Strides).** Under the model of Box 5.1, a warp reading words $0, s, 2s, \dots, 31s$ of an aligned array, for a whole number $s \ge 1$, makes
>
> $$T(s) = \min(32,\ 4s)$$
>
> transactions, and its utilization is $4/T(s)$: $1/s$ for $s \le 8$, and $1/8$ for every $s \ge 8$.

*Proof.* Word $ks$ lies in segment $\lfloor ks/8 \rfloor$. For $s \le 8$ this sequence rises by 0 or 1 at each step, so it takes every value from 0 to $\lfloor 31s/8 \rfloor = 4s - 1$: $4s$ segments. For $s \ge 8$ it rises by at least 1 at each step, so the 32 values are distinct. The bytes used are 128 and the bytes moved $32\,T(s)$. ∎

| One warp reads 32 words of 4 bytes | Transactions | Bytes moved | Used |
| --- | --- | --- | --- |
| side by side, aligned | 4 | 128 | 100% |
| side by side, in any permuted order | 4 | 128 | 100% |
| side by side, begun 1 word past a boundary | 5 | 160 | 80% |
| stride 2 | 8 | 256 | 50% |
| stride 3 | 12 | 384 | 33.3% |
| stride 4 | 16 | 512 | 25% |
| stride 8, 16, 32 | 32 | 1024 | 12.5% |
| one field of 32 records of 32 bytes | 32 | 1024 | 12.5% |

**Exhibit 5.3.** Box 5.1 for the patterns of this chapter, the first, fourth and seventh rows being the three cases of Box 5.2 (lab 5c). The device moves 32 bytes for every segment touched, wanted or not.

> **Proposition 5.4 (The roof counts bytes moved).** Let a kernel need $Q$ bytes of global memory and reach them with utilization $u$. On a device of memory bandwidth $B$ it takes at least $Q/(uB)$: the bound of Proposition 2.4 with the bytes moved, $Q/u$, in place of the bytes needed.

*Proof.* The device transfers $Q/u$ bytes to deliver $Q$, and it transfers at most $B$ in a second. ∎

Chapter 2 counted the bytes a kernel needed and divided by the bandwidth, which assumed $u = 1$. *You are billed for the bytes you move, not for the bytes you use.* Three consequences follow.

*Blocks in multiples of 32* (the second of the guide's two reasons, deferred from Chapter 3). Memory from the device's allocator "is guaranteed to be aligned to at least 256 bytes. Therefore, choosing sensible thread block sizes, such as multiples of the warp size (i.e., 32 on current GPUs), facilitates memory accesses by warps that are properly aligned." A warp begun off a boundary makes five transactions for four.

*A structure of arrays.* Records of eight 4-byte fields are 32 bytes; a kernel that wants one field of each record reads at a stride of 8, and uses one byte in eight. With each field in an array of its own the same read is side by side (Problem 5.4).

*Along the row.* A matrix is stored row after row; threads that run along a row read neighbouring memory, and threads that run down a column are a row's width apart.

| NVIDIA's `offsetCopy` on a Tesla V100 | Effective bandwidth |
| --- | --- |
| begun on a boundary: 4 transactions a warp | "approximately 790 GB/s" |
| begun off it: 5 a warp; by the count, $4/5$ of that | 632 GB/s expected |
| as measured, "approximately 9/10th" | 711 GB/s |

**Exhibit 5.4.** A published measurement beside the count (best practices, §12.2.1.3; the two products by lab 5c). The kernel copies one array to another, both begun `offset` words past a boundary. The measured loss is half the counted one "because adjacent warps reuse the cache lines their neighbors fetched": the model ignores the caches, and errs on the cautious side. For strided reads the guide prints a curve and no figure, and says that "non-unit-stride global memory accesses should be avoided whenever possible". Its array sizes, timer and repetitions are not stated.

> **Kernel — Box 5.3: a read at a stride, and a gather**
> The two kernels of lab 5a. The first reads one word in each thread at a chosen stride and offset and writes its results side by side; the second reads at addresses that are themselves read from memory.
>
> ```cuda
> extern "C" __global__
> void read_field(const float* in, float* out, const int n,
>                 const int stride, const int offset)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) {
>         out[i] = in[(long long)i * stride + offset];
>     }
> }
>
> extern "C" __global__
> void gather(const float* in, const int* idx, float* out, const int n)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) {
>         out[i] = in[idx[i]];
>     }
> }
> ```
>
> By the count, an element of `read_field` moves $T(s)$ bytes read — $4s$ for $s \le 8$, and 32 beyond — and 4 written: its rate against the unit stride is $8/(T(s) + 4)$, which is $0.67$, $0.40$ and $0.22$ at strides 2, 4 and 8, and $0.22$ thereafter. An element of `gather` moves 4 for its index, 4 written, and 4 or 32 for its datum as the indices are in order or scattered: $12$ against $40$, a ratio of $0.30$.

**Exhibit 5.5.** *Awaiting the device run.* Lab 5a times `read_field` at strides from 1 to 32, at an offset of one word, and as one field of an array of structures; and `gather` with its indices in order, with the same indices in a random order, and with indices drawn at random over a larger array; asserts that each computes what the host computes; and sets each rate beside the count of Box 5.3. Its offset differs from NVIDIA's in Exhibit 5.4: `read_field` misplaces its read alone, so the count gives $8/9$ where `offsetCopy`, which misplaces its write as well, gives $4/5$.

### 5.3 Part Three — A Cache You Run Yourself

> **Definition 5.5 (Shared memory; the barrier).** A variable declared `__shared__` "resides in the shared memory space of a thread block", "has the lifetime of the block", "has a distinct object per block", and "is only accessible from all the threads within the block" (§10.2.3). The *barrier* is the call `__syncthreads()`, which "waits until all threads in the thread block have reached this point and all global and shared memory accesses made by these threads prior to `__syncthreads()` are visible to all threads in the block" (§10.6). It "is allowed in conditional code but only if the conditional evaluates identically across the entire thread block, otherwise the code execution is likely to hang or produce unintended side effects."

Shared memory "is equivalent to a user-managed cache: The application explicitly allocates and accesses it", and the guide gives its use as five steps for each thread of a block: "Load data from device memory to shared memory"; "Synchronize with all the other threads of the block so that each thread can safely read shared memory locations that were populated by different threads"; "Process the data in shared memory"; "Synchronize again if necessary to make sure that shared memory has been updated with the results"; "Write the results back to device memory." The barrier is needed because the threads of a block lie in different warps, which the multiprocessor runs in any order: a thread that uses a word another thread loaded has no other assurance that the word is there. The hazards have names: "read-after-write, write-after-read, or write-after-write".

Shared memory serves both crafts (Box 5.4 is the maker's example of each). It saves fetching a byte twice — the hardware's cache may not, since "when many warps execute on the same multiprocessor simultaneously, as is generally the case, the cache line may easily be evicted". And it is the place to reorder: "Aside from memory bank conflicts, there is no penalty for non-sequential or unaligned accesses by a warp in shared memory", so a kernel fetches from global memory in the order that coalesces and takes its operands from shared memory in the order the arithmetic wants.

> **Definition 5.6 (Banks).** "Shared memory has 32 banks that are organized such that successive 32-bit words map to successive banks" (§20.4.3). "If two addresses of a memory request fall in the same memory bank, there is a bank conflict and the access has to be serialized. The hardware splits a memory request with bank conflicts into as many separate conflict-free requests as necessary, decreasing throughput by a factor equal to the number of separate memory requests" (§8.3.2). Threads that address the same word do not conflict.

> **Proposition 5.7 (Down a column of a tile).** Let the 32 threads of a warp access elements $[t][c]$ of a shared array of 4-byte words declared with rows of width $W$, thread $t$ taking row $t$ of one column $c$. They address $32/\gcd(W, 32)$ distinct banks, and the request is split into $\gcd(W, 32)$ parts. For $W = 32$ every thread addresses the same bank; for any odd $W$, such as 33, every thread addresses a different one.

*Proof.* Element $[t][c]$ is word $tW + c$, in bank $(tW + c) \bmod 32$. As $t$ runs from 0 to 31, $tW \bmod 32$ takes each multiple of $\gcd(W, 32)$ below 32 equally often: $32/\gcd(W,32)$ values, each $\gcd(W,32)$ times. ∎

> **Kernel — Box 5.4: NVIDIA's kernel for a matrix times its transpose**
> From the best-practices guide (§12.2.3.3), as printed there; `TILE_DIM` and both dimensions of the block are 32. The innocent kernel computed `sum += a[row*TILE_DIM+i] * a[col*TILE_DIM+i]` from global memory, the second factor "a strided access of global memory with a stride of w". This one loads both tiles side by side and reorders in shared memory:
>
> ```cuda
> __global__ void coalescedMultiply(float *a, float *c, int M)
> {
>     __shared__ float aTile[TILE_DIM][TILE_DIM],
>                      transposedTile[TILE_DIM][TILE_DIM];
>     int row = blockIdx.y * blockDim.y + threadIdx.y;
>     int col = blockIdx.x * blockDim.x + threadIdx.x;
>     float sum = 0.0f;
>     aTile[threadIdx.y][threadIdx.x] = a[row*TILE_DIM+threadIdx.x];
>     transposedTile[threadIdx.x][threadIdx.y] =
>         a[(blockIdx.x*blockDim.x + threadIdx.y)*TILE_DIM +
>         threadIdx.x];
>     __syncthreads();
>     for (int i = 0; i < TILE_DIM; i++) {
>         sum += aTile[threadIdx.y][i]* transposedTile[i][threadIdx.x];
>     }
>     c[row*M+col] = sum;
> }
> ```
>
> Both loads read along a row of `a`, and coalesce. But the second *writes* down a column of `transposedTile`, 32 wide: by Proposition 5.7, "every thread of the warp hits the same bank". The repair is one declaration:
>
> ```cuda
>     __shared__ float transposedTile[TILE_DIM][TILE_DIM+1];
> ```
>
> The listing is the maker's and has not been run by this course; a kernel of this pattern is written and run at the Bench in Chapter 7.

| On a Tesla V100 (NVIDIA's Table 2) | Effective bandwidth | To the first |
| --- | --- | --- |
| $C = AB$: no optimization | 119.9 GB/s | 1 |
| a tile of $A$ in shared memory | 144.4 GB/s | 1.20 |
| and a tile of $B$, ending redundant reads | 195.5 GB/s | 1.63 |

| On a Tesla V100 (NVIDIA's Table 3) | Effective bandwidth | To the first |
| --- | --- | --- |
| $C = AA^{T}$: no optimization | 12.8 GB/s | 1 |
| shared memory, to coalesce the global reads | 140.2 GB/s | 10.95 |
| and one column of padding, ending bank conflicts | 199.4 GB/s | 15.58 |

**Exhibit 5.6.** NVIDIA's measurements of two kernels (best practices, §12.2.3; the ratios by lab 5c and not the guide's). Of the first pair of repairs the guide says that "the performance improvement is not due to improved coalescing in either case, but to avoiding redundant transfers from global memory"; of the second, that the first repair cured a stride and the padding cured the conflicts. The matrices' sizes and the timing are not stated; the figures are that card's and transfer to no other.

Shared memory is paid for: it is small; it is taken from the first-level cache; and it is the fourth budget of occupancy (Chapter 3), so that a block which takes much of it leaves room for fewer blocks. Both faults of Exhibit 5.6 were one fault — 32 threads whose addresses were wrongly spaced: too far apart for global memory, and exactly 32 words apart for shared.

### 5.4 Part Four — Memory Apparently Free

"Device memory allocation and de-allocation via `cudaMalloc()` and `cudaFree()` are expensive operations" (best practices, §12.3), and a training step makes and discards tensors by the hundred.

> **Definition 5.8 (Caching allocator; allocated and reserved).** "PyTorch uses a caching memory allocator to speed up memory allocations. This allows fast memory deallocation without device synchronizations. However, the unused memory managed by the allocator will still show as if used in `nvidia-smi`." The memory *allocated* is that "occupied by tensors"; the memory *reserved* is "the total amount of memory managed by the caching allocator". Reserved is never less than allocated.

The allocator's rules stand at the head of its source (PyTorch 2.15), and Exhibit 5.7 gives the sizes it works in:

- "The allocator attempts to find the smallest cached block that will fit the requested size. If the block is larger than the requested size, it may be split. If no block is found, the allocator will delegate to cudaMalloc."
- "If the cudaMalloc fails, the allocator will attempt to free one cached block of sufficient size that is not split and retry the allocation. If this also fails, the allocator will attempt to free all cached blocks that are not split and retry the allocation."
- A block given back is joined to a free neighbour that was split from the same block (the source's `try_merge_blocks`: "combine previously split blocks").

| A request of | is served from |
| --- | --- |
| any size | its size rounded up to a multiple of 512 bytes |
| at most 1 MiB | a buffer of 2 MiB, shared with other small requests |
| over 1 MiB and under 10 MiB | a segment of 20 MB (the default) |
| 10 MiB or more | a segment of its own size, rounded up to 2 MiB |

**Exhibit 5.7.** Where PyTorch's allocator gets a new block when no cached one fits, from the constants of its source (lab 5d). A cached large block bigger than the request is split only if what remains exceeds 1 MiB.

> **Trace — Box 5.5: a pool followed to its death**
> The cast: a pool run by the rules above; a device of 1000 MiB; a model of eight layers, each needing at every step a smaller tensor and a larger, all held until the step ends. The sizes are invented; the mechanism is the one PyTorch's notes describe. Computed by lab 5d.
>
> 1. *A step at batch size $N$.* Each layer asks for 40 MiB and then 64 MiB. The pool is empty: sixteen blocks are obtained from the device, 832 MiB. The step ends; all sixteen are given back to the pool and kept. Reserved 832, allocated 0.
> 1. *The next step, at batch size $N+1$: layer one.* The smaller tensor is now 48 MiB. The cached 40s are too small; the smallest block that fits is a 64, which is split: 48 in use, a sliver of 16 free. The larger tensor is now 72 MiB. Nothing cached fits; a new block is obtained. Reserved 904.
> 1. *Layer two* likewise: a second sliver; reserved 976.
> 1. *Layer three.* A third 64 is split. The larger tensor needs a new block of 72, which would make 1048: the device refuses. The pool gives back every block that is whole and free — eight 40s and five 64s, 640 MiB — and tries again: reserved 408. The three slivers stay: each is part of a block whose other part is in use.
> 1. *Layers four to seven* find nothing cached that fits and obtain exact blocks: reserved 888 after layer seven.
> 1. *Layer eight.* 48 MiB: obtained; reserved 936. Then 72 MiB: the device has 64 left. The pool has nothing whole to give back. The request fails.
> 1. *At the death*: allocated 888 MiB; reserved 936; reserved and unallocated 48, in three slivers of 16; free on the device 64. There are 112 MiB free and a request for 72 cannot be met.
> 1. *The same step from an empty pool* needs $8 \times (48 + 72) = 960$ MiB and fits in the device's 1000. What killed the run was not the step's size but the pool's history.

> **Definition 5.9 (Fragmentation).** Memory is *fragmented* when what is free is in pieces that cannot serve a request their total could. *External* fragmentation is free memory between allocations, in pieces of the wrong sizes; *internal* fragmentation is memory inside an allocation that its holder is not using.

The message such a run prints is assembled in the allocator's source from fixed pieces, and reads, with the figures of Box 5.5 put in (the assembly is this volume's and is abridged, a sentence on the process's memory and a pointer to the documentation being left out; the pieces are PyTorch's, and the form of the sizes is assumed): *CUDA out of memory. Tried to allocate 72.00 MiB. GPU 0 has a total capacity of 1000.00 MiB of which 64.00 MiB is free. Of the allocated memory 888.00 MiB is allocated by PyTorch, and 48.00 MiB is reserved by PyTorch but unallocated. If reserved but unallocated memory is large try setting PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.* A comment in the source explains the last figure: "at this point `free_cached_blocks` has already returned all possible 'cached' memory to the driver. The only remaining 'cached' memory is split from a larger block that is partially in-use." *That is why a training run dies with memory apparently free*: you are billed for the bytes you hold, not for the bytes you use.

PyTorch's notes tell the same story of a batch that goes from $N$ to $N + 1$: the new tensors "will actually fit in the already existing" segments, "though not perfectly", "leaving unusable free slices of memory at the end of these segments"; "With models 50+ layers deep, this pattern might repeat 50+ times creating many slivers." The remedies, in order:

- *Fixed shapes.* The allocator "works well when the program makes many requests of exactly the same size". With the shapes of batch $N$ repeated, the pool of Box 5.5 stays at 832 MiB for ever.
- *Expandable segments* (`expandable_segments`, "experimental"): "Instead of making one segment per allocation, it tries to make one segment (per stream) that grows as necessary", so that what is freed lies together.
- *A limit on splitting* (`max_split_size_mb`): "a last resort for a workload that is aborting due to 'out of memory' and showing a large amount of inactive split blocks."

The statistic for the slivers is `inactive_split_bytes`, "amount of inactive, non-releasable memory". `empty_cache()` gives back only whole blocks: "`empty_cache()` doesn't increase the amount of GPU memory available for PyTorch. However, it may help reduce fragmentation of GPU memory in certain cases." In the middle of the step of Box 5.5 it would recover nothing, the slivers being held by their neighbours; between the two steps, when all sixteen blocks were whole, it would have returned them all, and by item 8 of the box the run would have lived. Most deaths are not fragmentation: the first cause in PyTorch's own list is history kept alive ("total_loss is accumulating history across your training loop"). The message gives both figures: allocated near the device's capacity is a device that is full; reserved far above allocated is a pool that is fragmented.

**Exhibit 5.8.** *Awaiting the device run.* Lab 5b makes a fragmentation in CuPy's own pool, under a limit: a block of 192 MiB obtained and returned, twelve pieces of 16 MiB carved from it, alternate pieces given back; it asserts that 96 MiB are then free, that releasing free blocks returns nothing, that a request for 64 MiB is refused, and that the same request succeeds once the other six pieces are given back. Lab 5d computes the same on a model of the pool. CuPy's pool is taken from its documentation and source: "A split block is not released until all its parts are merged back into one even if `free_all_blocks()` is called."

### 5.5 Part Five — Pages

> **Definition 5.10 (KV cache; block table; gather).** The *KV cache* of a request is the keys and values that each layer of a model has computed for every token so far, stored so that they need not be computed again. In the arrangement of Kwon et al. it is divided "into blocks, each of which can contain the attention keys and values of a fixed number of tokens", which "are not necessarily stored in contiguous space"; a *block table* records "the mapping between logical and physical KV blocks of each request." A *gather* is a read at an address that was itself read from memory.

The figures are theirs, for a model of 13 billion parameters: "the KV cache of a single token demands 800 KB of space", and since the model runs to 2048 tokens one request's may reach 1.6 GB. Engines that reserved for each request one contiguous region of its greatest possible length used, by their measurement, "only 20.4% - 38.2% of the KV cache memory […] to store the actual token states". The paper names what was lost: internal fragmentation, from "over-provisioning for potential maximum sequence lengths", external fragmentation, and slots reserved for tokens not yet produced. With blocks of one size "it eliminates external fragmentation as all blocks have the same size", and a request wastes less than one block: "one can think of blocks as pages, tokens as bytes, and requests as processes." The arrangement is *PagedAttention*; Box 5.6 follows one request through it.

> **Trace — Box 5.6: a block table followed to memory**
> The cast: one request, 40 tokens long; blocks of 16 tokens, each of $16 \times 800$ KB $= 12.8$ MB (lab 5c); the request's block table; a warp of the attention kernel.
>
> 1. The request holds three logical blocks: tokens 0 to 15, 16 to 31, and 32 to 39, the last half full. Its table says where each is: perhaps physical blocks 7, 1 and 3. They are not adjacent and not in order.
> 1. The kernel wants the keys of tokens 0 to 15. It reads entry 0 of the table: one read, of a few bytes. The entry is 7.
> 1. It goes to physical block 7 and reads along it. Inside the block the bytes are side by side: with the threads of a warp reading neighbouring words, every access is four transactions for 128 bytes, $u = 100\%$. "To ensure coalesced memory access, we assign a GPU warp to read each block."
> 1. At the end of the block it reads entry 1 of the table, and jumps to physical block 1. The jump is the indirection's whole cost in memory traffic: one scattered start in 12.8 MB.
> 1. Had the kernel instead given each thread a token of its own, each reading the same field of its token, neighbouring threads would be 800 KB apart: 32 transactions for 128 bytes, $u = 12.5\%$.
> 1. The last block holds 8 tokens of its 16: 6.4 MB reserved and not yet used, which is all this request wastes.

> **Proposition 5.11 (What a gather costs in traffic).** Under the model of Box 5.1, let items of $L$ bytes each lie anywhere in global memory, each beginning on a segment boundary, and let each be read whole by warps whose threads read neighbouring words, every warp beginning on a segment boundary. Then the utilization is at least $L/(L + 32)$. If instead each thread reads one 4-byte word of an item of its own, and the items are 32 bytes apart or more, the utilization is $1/8$.

*Proof.* Every warp but the item's last reads 128 bytes in four transactions, and wastes nothing. The last warp touches the segments up to the item's end, and of the final segment at most 32 bytes lie beyond the item; so fewer than $L + 32$ bytes are moved for $L$ used. In the second case no two threads share a segment. (Without the hypothesis the bound fails: warps that begin off a boundary make five transactions for four throughout, and the utilization is 80% whatever $L$, as in Exhibit 5.3. Blocks carved in multiples of 32 bytes from an allocation that is itself aligned satisfy it.) ∎

So a gather of aligned items, read along, pays at most one segment for each item, and what that comes to depends on the item's size beside 32 bytes: for a block of 12.8 MB, nothing; for a row of an embedding table of 4096 words, 16 KB, a fifth of a part in a hundred; for single words, a factor of 8. The reckoning is this volume's: no source read prices a gather as such.

| Kwon et al., 2023 |  |
| --- | --- |
| KV cache of one token (a 13-billion-parameter model) | 800 KB |
| of a request at the model's limit of 2048 tokens | 1.6 GB |
| block size, tokens (the engine's default) | 16 |
| KV memory holding token states, three earlier schemes | 20.4%, 26.8%, 38.2% |
| the same, with the cache in pages | 96.3% |
| attention kernel latency, against FasterTransformer's | 20–26% higher |
| throughput, "with the same level of latency" | "2-4$\times$" |

**Exhibit 5.9.** The published figures of a paged KV cache (arXiv:2309.06180; NVIDIA A100 cards). The cost is of the attention kernel alone, which the authors put down to "accessing the block table, executing extra branches, and handling variable sequence lengths". The engine's documentation now says of its account of that kernel that "It no longer describes the code used in vLLM today": the figures are those of the 2023 system.

*That is what a paged KV cache costs*: a fifth to a quarter more time in one kernel, for $96.3/38.2 = 2.5$ times, at the least, as much of the memory in use (lab 5c). An indirection trades bytes moved, and branches, for bytes held. The authors mark where the trade reverses: "in DNN training, the tensor shapes are typically static, and thus memory allocation can be optimized ahead of time", and there their techniques "may rather degrade the performance due to the extra overhead of memory indirection and non-contiguous block memory."

### 5.6 Part Six — Across the Bus

The guides' first rule is marked of high priority: "Minimize data transfer between the host and the device, even if it means running some kernels on the device that do not show performance gains when compared with running them on the host CPU." The second: "because of the overhead associated with each transfer, batching many small transfers into a single large transfer always performs better than making each transfer separately."

> **Definition 5.12 (Page-locked memory).** Host memory from the ordinary allocators is *pageable*: such allocations "are not page-locked, which means they may be swapped to disk or physically relocated by the operating system." *Page-locked*, or *pinned*, memory may not be. "Page-locked host memory is required for asynchronous copies between the CPU and GPU" (the current guide, §2.6.3).

*The two copies* (the debt of Chapter 4). "The GPU cannot access data directly from pageable host memory, so when a data transfer from pageable host memory to device memory is invoked, the CUDA driver must first allocate a temporary page-locked, or 'pinned', host array, copy the host data to the pinned array, and then transfer the data from the pinned array to device memory" (M. Harris, NVIDIA developer blog, 2012). One copy is made by the host's processor, from host memory to host memory; the other crosses the bus. From pinned memory there is one. And an asynchronous copy from pageable memory "will function correctly" but "will revert to a synchronous behavior which will not overlap with other work."

| Host to device, 16 MB (Harris, 2012) | Pageable | Pinned |
| --- | --- | --- |
| a laptop (NVS 4200M; Core i7-2620M) | 2.31 GB/s | 5.77 GB/s |
| a desktop (GeForce GTX 680; Core i7-3930K) | 5.37 GB/s | 6.19 GB/s |

**Exhibit 5.10.** One published measurement of the two copies, on hardware of its day. Pinned transfers were "more than twice as fast" on the first machine and, by this volume's division, faster by 15% on the second, "presumably because the faster CPU (and chipset) reduces the host-side memory copy cost." What pinning saves is the host's copy, and no one ratio holds across hosts.

Pinning is paid for: "Pinned memory should not be overused. Excessive use can reduce overall system performance because pinned memory is a scarce resource"; and "the pinning of system memory is a heavyweight operation compared to most normal system memory allocations". So one pins the buffers that travel. A data loader asked to pin does it in a thread of its own; to pin a tensor oneself just before sending it gains nothing, "since we're actually asking Python to execute an operation that CUDA will perform anyway" (PyTorch).

> **Definition 5.13 (Unified memory).** "A single unified memory pool, that is, a single pointer value enables all processors in the system (all CPUs, all GPUs, etc.) to access this memory with all of their native memory operations" (§24.1). "If a kernel running on the GPU accesses a page that is not resident in its memory, it faults, allowing the page to be automatically migrated to the GPU memory on-demand." An application may "allocate and share arrays larger than the memory capacity of any individual processor".

"With CUDA Unified Memory, data movement still takes place". A migrated page "must be moved/migrated to the processor requesting access: this can be an expensive operation, and the amount of work is proportional to the page size"; the device prefers "2MiB physical pages or larger"; and "TLB misses are generally significantly more expensive on the GPU compared to the CPU." No cost of a fault is printed in the pages read, and none is given here. Unified memory does not abolish the bus; it conceals it.

### 5.7 The Bill

> **The Bill — Box 5.7: a byte used, and what it cost**
> For each byte a kernel uses, the device moves 1 byte when a warp reads side by side; $s$ bytes at a stride of $s \le 8$ words; and 8 bytes at any greater stride, or when one field is taken from each of many 32-byte records. A gather of aligned items of $L$ bytes, read along, moves at most $1 + 32/L$. For each byte a tensor occupies, the pool of Box 5.5 held $936/888 = 1.05$ at its death, and had no block of 72 MiB to give. For each byte of token state, a KV cache reserved ahead of need, by the three policies measured, held 2.6 to 4.9 bytes, and one kept in pages 1.04, at 20–26% more time in attention (Kwon et al.; the quotients by lab 5c). And a byte sent from pageable host memory is copied twice: once on the host, once across the bus.

The device keeps its bytes on five shelves, and nearly all of them on the fourth. Global memory is fetched 32 bytes at a time, and a warp's accesses coalesce into as few fetches as their addresses allow: side by side, four; eight words apart or more, thirty-two. Hence blocks in multiples of 32, a structure of arrays, and warps that run along a row. Shared memory is the cache one runs oneself: fetch into it in the order that coalesces, wait at the barrier, compute from it in any order, minding the banks. Those repairs took one kernel from 12.8 to 199.4 GB/s. Memory is held as well as reached: a pool that splits its blocks fills with slivers when shapes vary, and a run dies with memory reserved and unallocated; a KV cache reserved ahead of need is mostly empty, and one kept in pages is nearly full, at the price of an indirection. Across the bus one moves little, in large pieces, from pinned memory. Not one operation in the chapter was arithmetic: every price was in bytes moved that nobody wanted, bytes held that nobody was using, or bytes copied twice.

**The register.** *Debts paid*: shared memory and the barrier (Chapter 3); coalescing, the second reason for blocks in multiples of 32 (Chapter 3); pinned memory and the two copies (Chapter 4); and, in part, the stored context that a decoding request reads (Chapter 2), whose reading at every token is Chapter 10's. *Debts issued or renewed*: the gather's price at decode (payable in Chapter 10); the memory a training step must hold (issued in Chapter 1, payable in Chapter 9). *The audio chapter*: 8,246 spoken words. *The Bench*: lab 5a (reads against the roof) and lab 5b (a fragmentation made and diagnosed) are device labs, authored and unverified — Exhibits 5.5 and 5.8 await them; lab 5c (transactions by hand) and lab 5d (the pool on paper) are pencil labs, run.

### 5.8 Problems

#### Tier I

> **Problem 5.1 (Count the transactions).** One warp reads 32 words of 4 bytes from an array that begins on a segment boundary. Find the transactions, the bytes moved and the utilization when thread $k$ reads (a) word $k + 4$; (b) word $3k$; (c) word $5k$; (d) word $31 - k$; (e) word 17, whatever $k$.

> **Problem 5.2 (Read the message).** Two runs on a device of 80 GB die with the message of Part Four. The first reports 78.9 GB allocated by PyTorch and 0.4 GB reserved but unallocated; the second, 61.2 GB allocated and 17.6 GB reserved but unallocated. Each had tried to allocate 2 GB. Say what is the matter with each, and what to try.

> **Problem 5.3 (Pages).** With the figures of Exhibit 5.9: (a) how large is a block of 16 tokens, and how many blocks does a request of 200 tokens hold? (b) How much memory does that request waste in pages, and how much if 2048 tokens had been reserved for it? (c) What is the most a request can ever waste in pages?

#### Tier II

> **Problem 5.4 (Sabotage: the array of structures).** A kernel keeps, for each of a million particles, a record of eight single-precision numbers — position, velocity, mass and charge — stored one record after another, and its first line reads the mass of particle $i$ in thread $i$. It is correct, and it is slow. (a) Count the transactions of one warp's read and the utilization. (b) By Proposition 5.4, with the masses written out side by side, at what fraction of the rate of a properly laid-out kernel does it run? (c) Repair the layout, and say what the repair costs a kernel that wants all eight numbers of a record.

> **Problem 5.5 (Banks).** A warp fills one column of a shared tile whose rows are $W$ words wide, thread $t$ writing row $t$. (a) Into how many separate requests is the write split for $W = 32$, 33, 16, 24 and 48? (b) Show that no conflict occurs exactly when $W$ is odd. (c) Why does a warp that reads along a row of the tile never conflict, whatever $W$?

> **Problem 5.6 (The pool's history).** In Box 5.5: (a) why were the 40s not used for the 48s, and the slivers not used for anything? (b) How much does the step at batch size $N+1$ need, and how much had the run obtained from the device when it died? (c) The run is restarted with every batch padded to size $N+1$ from the first step. Follow the pool for two steps. (d) What would a pool that never split a block have done at step 2 of the trace, and what would that have cost?

#### Tier III

> **Problem 5.7 (The size of a page ($\ast$)).** A paged KV cache uses blocks of $b$ tokens. Requests are of many lengths. (a) How much does a request waste on average, and how does the waste of a batch of $r$ requests grow with $b$? (b) What grows as $b$ shrinks? Consider the table, the branches, and Proposition 5.11. (c) Kwon et al. found block sizes from 16 to 128 best on one trace of requests, and 16 and 32 on another whose requests were shorter; reconcile that with (a) and (b), and say what you would measure before choosing $b$ for a model whose tokens cost 100 KB each.

### 5.9 Hints

> **Hint (Problem 5.1).** List the least and greatest word read, and ask which segments lie between them and which of those are touched.

> **Hint (Problem 5.2).** The message gives two amounts. Their sum, beside the device's capacity, says how much the device has left; their difference in size says where the trouble is.

> **Hint (Problem 5.3).** A request holds whole blocks.

> **Hint (Problem 5.4).** How far apart, in words, are the masses of neighbouring particles?

> **Hint (Problem 5.5).** In which bank does row $t$ of the column lie?

> **Hint (Problem 5.6).** The rules of the pool are three sentences; apply them to each request in turn.

> **Hint (Problem 5.7).** Only one block of a request can be less than full.

### 5.10 Solutions

> **Solution (Problem 5.1).** (a) Words 4 to 35, segments 0 to 4: 5 transactions, 160 bytes, 80%. (b) Proposition 5.3: $4 \times 3 = 12$ transactions, 384 bytes, 33.3%. (c) $4 \times 5 = 20$ transactions, 640 bytes, 20%. (d) The same 32 words as $k \mapsto k$, in reverse: 4 transactions, 128 bytes, 100%; order within the segments does not matter. (e) One word, in one segment: 1 transaction, 32 bytes moved for 4 used, 12.5% — the access is "coalesced" in the sense of making one transaction, and still wastes seven bytes in eight.

> **Solution (Problem 5.2).** The first run holds 79.3 GB, nearly all of it in tensors: the device is full, and no setting of the allocator will help. Look for what is held that need not be (history kept alive across steps, tensors referred to after their use), or reduce the batch. The second holds 78.8 GB of which 17.6 GB is in no tensor, and yet 2 GB could not be found: the pool is fragmented. Fix the shapes of the batches; failing that, try expandable segments; as a last resort, limit splitting.

> **Solution (Problem 5.3).** (a) $16 \times 800$ KB $= 12.8$ MB; 200 tokens need $\lceil 200/16 \rceil = 13$ blocks. (b) Thirteen blocks hold 208 tokens: 8 tokens, 6.4 MB, are wasted, 3.8% of what is held. Reserved whole, the request holds 2048 tokens' worth and uses 200: 1.48 GB, 90.2%, is wasted. (c) One block less one token: 15 tokens, 12 MB.

> **Solution (Problem 5.4).** (a) The mass of particle $i$ is word $8i + c$ for a fixed $c$: a stride of 8. Each thread's word is in a segment of its own: 32 transactions, 1024 bytes moved for 128 used, 12.5%; laid out properly, 4 transactions and 100%. (b) An element moves 32 bytes read and 4 written, against 4 and 4: $8/36 = 0.22$ of the rate. (c) Keep eight arrays, one for each number, so that the masses are side by side. A kernel that wants all eight numbers of a record then makes eight reads from eight arrays where it made eight reads from one record — each of them coalesced, so nothing is lost; what is lost is the convenience of a record. *Demonstrated* by the count (lab 5c): 32 transactions against 4; 1024 bytes moved against 128; a rate of 0.222. Lab 5a measures the same pair on a device, and awaits its run.

> **Solution (Problem 5.5).** (a) The write is split into $\gcd(W, 32)$ requests: 32, 1, 16, 8 and 16 of them. (b) The write is unsplit when $\gcd(W, 32) = 1$, and 32 being a power of two, that is when $W$ is odd. (c) Along a row the 32 threads address 32 consecutive words, which lie in 32 consecutive banks whatever the row's width.

> **Solution (Problem 5.6).** (a) A cached block serves a request only if it is at least as large: a 40 cannot hold 48, nor a sliver of 16 anything this model asks for. (b) $8 \times (48 + 72) = 960$ MiB; it was holding 936 from the device and using 888. (c) Step 1 obtains eight blocks of 48 and eight of 72, 960 MiB, and returns them to the pool; step 2 finds an exact block for every request, splits nothing, and obtains nothing: the pool stays at 960 for ever. (d) It would have obtained a new block of 48 for layer one where the trace split a 64, leaving the 64 whole and returnable: more memory obtained at once, none lost to slivers; with every block whole, the pool could then have returned them all when the device first refused, and the step, which needs 960 of the device's 1000, would have been completed. That is the trade `max_split_size_mb` offers, and why its cost "can range from 'zero' to 'substantial' depending on allocation patterns".

> **Solution (Problem 5.7).** (a) About half a block for each request, $b/2$ tokens, so $rb/2$ for a batch: linear in $b$. (b) The number of blocks in a request, hence the entries of the table read, the jumps between blocks and the branches that handle them, all as $1/b$; and by Proposition 5.11 the traffic lost at each jump is at most 32 bytes in a block's worth, which for blocks of megabytes is nothing: the cost of small pages is in table and branches, not in coalescing. The paper adds a third consideration, parallelism: "If the block size is too small, vLLM may not fully utilize the GPU's parallelism for reading and processing KV cache." (c) Short requests make the half-block of waste, and the chance that a request is shorter than one block, matter more, which moves the best $b$ down; long ones dilute it. For a model of 100 KB a token a block of 16 is 1.6 MB, still thousands of segments, so traffic does not bind; measure the distribution of request lengths (for the waste) and the attention kernel's time against $b$ (for table and branches), and take the largest $b$ whose waste the memory can afford.

### 5.11 The Reading

Each entry was read at the page; the entry says in what.

- NVIDIA, [*CUDA C++ Best Practices Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Best_Practices_Guide.pdf), the chapter "Memory Optimizations". Read in its PDF, page by page. The measurements of Exhibits 5.4 and 5.6 with their kernels; the best twenty-five pages on this chapter's subject.
- NVIDIA, [*CUDA C++ Programming Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Programming_Guide.pdf): §6.2.4 (shared memory), §6.2.6 (page-locked host memory), §8.3 (memory throughput), §10.6 (the barrier), Chapter 20 (the capabilities' memories) and Chapter 24 (unified memory). Read in its PDF. The [current guide](https://docs.nvidia.com/cuda/cuda-programming-guide/), §2.3.4, has the plainest account of coalescing; read at its web pages.
- PyTorch, ["CUDA semantics"](https://docs.pytorch.org/docs/stable/notes/cuda.html), the section on memory management; and the allocator's source, `c10/cuda/CUDACachingAllocator.cpp` at the tag of version 2.15, for its rules and its message; with the FAQ in PyTorch's notes and the reference pages for `empty_cache` and `memory_stats`. Read at PyTorch's pages and repository.
- W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C. H. Yu, J. E. Gonzalez, H. Zhang and I. Stoica, ["Efficient Memory Management for Large Language Model Serving with PagedAttention"](https://arxiv.org/abs/2309.06180), SOSP 2023. Read at arXiv: the first, second, twelfth and thirteenth pages in the PDF, the rest in its web edition. With it, the page "Paged Attention" of [vLLM's documentation](https://docs.vllm.ai/en/latest/design/paged_attention.html), which now calls itself historical.
- CuPy, ["Memory Management"](https://docs.cupy.dev/en/stable/user_guide/memory.html) and the reference for `cupy.cuda.MemoryPool`, with the pool's source at the tag of version 14.2.0: the pool of lab 5b. Read at CuPy's pages and repository.
- M. Harris, ["How to Optimize Data Transfers in CUDA C/C++"](https://developer.nvidia.com/blog/how-optimize-data-transfers-cuda-cc/), NVIDIA developer blog, 2012: the two copies, and Exhibit 5.10. V. Moens, ["A guide on good usage of non_blocking and pin_memory() in PyTorch"](https://docs.pytorch.org/tutorials/intermediate/pinmem_nonblock.html), for the same from the framework's side. Both read at their pages.
- NVIDIA, ["NVIDIA Hopper Architecture In-Depth"](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/), 2022, for the H100's caches and bus; its figures were given as preliminary. Read at its page.

## Chapter 6. Things That Are Not Multiplication

*Companion to Chapter Six. Operations in which threads must cooperate on a result: the reduction, as a tree at three scales; what a tree does to the order of a floating-point sum; the scatter and the atomic operation, which is not a deterministic one; the scan, by two sweeps of the tree, and the compaction it makes possible; the softmax, its safe form, and the online normalizer that computes it in one pass, proved here equal to the two-pass form and proved to be a reduction; and the selection of the $K$ largest. A warp's shuffle and a scan are each traced.*

### 6.1 Part One — The Tree

**Thirty-two thousand numbers.** Let every thread add its number to one total in memory, and the read, the addition and the write of one thread may be interleaved with those of another: a *data race*. "Any data-race is undefined behavior, and has no defined semantics" (*CUDA C++ Programming Guide* 12.9, §10.5; section numbers in this chapter are that edition's unless the current guide is named). "If a non-atomic instruction executed by a warp writes to the same location in global or shared memory for more than one of the threads of the warp, […] which thread performs the final write is undefined" (§7.1).

> **Definition 6.1 (Reduction).** A *reduction* "uses a binary combining operator to compute a single aggregate from a sequence of input elements" (the documentation of NVIDIA's CUB library). To be computed in parallel the operator must be *associative*, $(a \oplus b) \oplus c = a \oplus (b \oplus c)$: a sequential sum "guarantees the order of summation, while reduce requires associativity of `binary_op` to parallelize the reduction" (Thrust). NVIDIA's libraries assume besides that it is *commutative*, $a \oplus b = b \oplus a$.

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
\foreach \v/\x in {3/0,1/12,7/24,0/36,4/48,1/60,6/72,3/84} {
  \node[unit,minimum width=7mm] (l\x) at (\x,0) {\v};
}
\foreach \v/\x in {4/6,7/30,5/54,9/78} {
  \node[mem,minimum width=7mm] (m\x) at (\x,12) {\v};
}
\foreach \v/\x in {11/18,14/66} {
  \node[mem,minimum width=8mm] (u\x) at (\x,24) {\v};
}
\node[mem,minimum width=8mm] (root) at (42,36) {25};
\foreach \a/\b in {l0/m6,l12/m6,l24/m30,l36/m30,l48/m54,l60/m54,l72/m78,l84/m78,m6/u18,m30/u18,m54/u66,m78/u66,u18/root,u66/root} {
  \draw[flow] (\a) -- (\b);
}
\node[lbl,anchor=west] at (92,12) {step 1: four additions};
\node[lbl,anchor=west] at (92,24) {step 2: two};
\node[lbl,anchor=west] at (92,36) {step 3: one};
\end{tikzpicture}
```

**Exhibit 6.1.** A reduction as a tree: eight numbers, three steps, seven additions. Within a step no two additions write to the same place. The numbers are those of Harris's slides.

> **Proposition 6.2 (Steps and work).** A tree reduces $N = 2^{D}$ values in $D = \log_2 N$ steps and $N - 1$ applications of the operator, the number a sequential loop uses.

*Proof.* Step $s$ combines the $2^{D-s+1}$ values that remain in pairs: $2^{D-s}$ applications, on disjoint operands. $\sum_{s=1}^{D} 2^{D-s} = N - 1$. In Harris's words the reduction "is work-efficient — i.e. does not perform more operations than a sequential algorithm". ∎

For 32 values, 5 steps; for $32{,}768$, 15 steps and $32{,}767$ additions, where a queue at one address takes $32{,}768$ turns (lab 6c). On the device the tree is built at three scales.

*Within a warp*, in registers, by the *warp shuffle*: the shuffle intrinsics "exchange a variable between threads within a warp", "without use of shared memory. The exchange occurs simultaneously for all active threads within the warp" (§10.22).

> **Kernel — Box 6.1: the guide's reduction across a warp**
> As printed in the guide (§10.22.3.3). Each lane begins with $31$ less its own number, and at each step adds what the lane whose number differs from its own in one bit is holding.
>
> ```cuda
> __global__ void warpReduce() {
>     int laneId = threadIdx.x & 0x1f;
>     // Seed starting value as inverse lane ID
>     int value = 31 - laneId;
>
>     // Use XOR mode to perform butterfly reduction
>     for (int i=16; i>=1; i/=2)
>         value += __shfl_xor_sync(0xffffffff, value, i, 32);
>
>     // "value" now contains the sum across all threads
>     printf("Thread %d final value = %d\n", threadIdx.x, value);
> }
> ```
>
> The listing is the maker's and has not been run by this course; lab 6c simulates it.

> **Trace — Box 6.2: one warp through the butterfly**
> The cast: the 32 lanes of Box 6.1; lane $L$ holds $31 - L$. Computed by lab 6c.
>
> 1. *$i = 16$.* Every lane adds the value of the lane 16 away. Lane $L$ now holds $46 - 2\,(L \bmod 16)$: sixteen different values, each the sum of a pair, each held by both lanes of the pair.
> 1. *$i = 8$.* Every lane adds the value of the lane 8 away, which holds another pair's sum: $76 - 4\,(L \bmod 8)$, eight values, each the sum of four of the original numbers.
> 1. *$i = 4$.* $136 - 8\,(L \bmod 4)$: four values, each a sum of eight.
> 1. *$i = 2$.* $256$ in the even lanes and $240$ in the odd: two values, each a sum of sixteen.
> 1. *$i = 1$.* $256 + 240 = 496$ in every lane, which is $0 + 1 + \dots + 31$.
>
> No memory was read or written. Every lane holds the total, because at every step every lane, and not one of each pair, did the addition.

*Within a block*, through shared memory and the barrier (Chapter 5): each warp deposits its total, the block synchronizes, and one warp reduces the totals. *Across blocks* there is no barrier: "CUDA has no global synchronization. Why? — Expensive to build in hardware for GPUs with high processor count — Would force programmer to run fewer blocks […] to avoid deadlock"; the remedy is to "decompose into multiple kernels — Kernel launch serves as a global synchronization point" (M. Harris). Each block writes its total to a place of its own in global memory, and a further launch reduces the totals.

| Harris's kernel, $2^{22}$ integers, G80 | Time | Bandwidth | Step | Of 86.4 |
| --- | --- | --- | --- | --- |
| 1: interleaved addressing, divergent branching | 8.054 ms | 2.083 GB/s |  | 2.4% |
| 2: interleaved addressing, bank conflicts | 3.456 ms | 4.854 GB/s | 2.33 | 5.6% |
| 3: sequential addressing | 1.722 ms | 9.741 GB/s | 2.01 | 11.3% |
| 4: first add during global load | 0.965 ms | 17.377 GB/s | 1.78 | 20.1% |
| 5: unroll last warp | 0.536 ms | 31.289 GB/s | 1.8 | 36.2% |
| 6: completely unrolled | 0.381 ms | 43.996 GB/s | 1.41 | 50.9% |
| 7: multiple elements per thread | 0.268 ms | 62.671 GB/s | 1.42 | 72.5% |

**Exhibit 6.2.** One sum, seven kernels (M. Harris, "Optimizing Parallel Reduction in CUDA"; the last column by lab 6c against the 86.4 GB/s the slides compute for the card's memory). Blocks of 128 threads throughout; the slides give no date, and no method of timing. From first to last, "30.04x". Each step is a chapter of this volume: kernel 1's faults are divergence and a slow operator ("highly divergent warps are very inefficient, and % operator is very slow"), removed together, kernel 2's is "Shared Memory Bank Conflicts", kernel 7 answers "High kernel launch overhead in last levels with few blocks", and the measure of all seven is bandwidth, since "Reductions have very low arithmetic intensity — 1 flop per element loaded".

> **Remark 6.3 (The slides are older than the guide).** Kernels 5 to 7 omit the barrier within the last warp because "Instructions are SIMD synchronous within a warp". The guide now says otherwise: "any warp-synchronous code (such as synchronization-free, intra-warp reductions) should be revisited to ensure compatibility with NVIDIA Volta and beyond" (§7.1). Box 6.1 is the present form of the same idea.

### 6.2 Part Two — The Order of the Sum

A tree applies the operator in another order than a loop, and floating-point addition is associative only to rounding: "Floating-point addition and multiplication in finite precision are not associative because they often result in mathematical values that cannot be directly represented in the target format, requiring rounding. The order in which these operations are evaluated affects how rounding errors accumulate and can significantly alter the final result" (the current guide, §5.6.1.8).

| Method | Result | As stored |
| --- | --- | --- |
| exact | .0559587528435… |  |
| serial: a loop | .0559588074 | `0x3D653510` |
| a loop of fused multiply-adds | .0559587515 | `0x3D653501` |
| parallel: a tree | .0559587478 | `0x3D653500` |

**Exhibit 6.3.** One dot product of two vectors of four single-precision numbers, three ways, each in strict conformity with IEEE 754 (N. Whitehead and A. Fit-Florea, NVIDIA, 2011, their Figure 5; $a = [1.907607, -.7862027, 1.147311, .9604002]$, $b = [-.9355000, -.6915108, 1.724470, -.7097529]$). "Each algorithm yields a different result, and they are all slightly different from the correct mathematical dot product." The "parallel" method is a grouping of the additions, $((a_1 b_1) + (a_2 b_2)) + ((a_3 b_3) + (a_4 b_4))$, and needs no second thread. The vectors are printed to seven figures, and the single-precision values nearest those decimals do *not* reproduce the table: of the 9216 sets of single-precision inputs that round to the printed decimals, lab 6c finds exactly one that gives all four printed results. The table is the paper's, for inputs the paper does not fully print.

Two consequences. *The device's sum is not the host's, and is not therefore wrong*: "In this example the FMA version is the most accurate, and the parallel algorithm is more accurate than the serial algorithm. In our experience these results are typical; fused multiply-add significantly increases the accuracy of results, and parallel tree reductions for summation are usually much more accurate than serial summation" (*usually*: with the nearest inputs of the last paragraph the serial loop is nearer than the tree; over $2^{20}$ values in lab 6c the loop is out by 42 units of the last place and the tree by under one), and "Differences are not automatically evidence that the result computed by the GPU is wrong or that there is a problem on the GPU." *The bits depend on how the work was cut*: "Changing the number of threads per block reorganizes the reduction; if the reduction is addition, then the change rearranges parentheses in the long string of additions." NVIDIA's CUB promises "'run-to-run' determinism for pseudo-associative reduction (e.g., addition of floating point types) on the same GPU device", and warns that results "may be inconsistent from one device to a another device of a different compute-capability because CUB can employ different tile-sizing for different architectures."

### 6.3 Part Three — Many Hands, One Address

> **Definition 6.4 (Scatter; atomic operation).** A *scatter* is a write at an address that was computed. "An atomic function performs a read-modify-write atomic operation on one 32-bit, 64-bit, or 128-bit word residing in global or shared memory" (§10.14); `atomicAdd()` "reads the 16-bit, 32-bit or 64-bit `old` located at the address `address` in global or shared memory, computes `(old + val)`, and stores the result back to memory at the same address. These three operations are performed in one atomic transaction."

The tree serves when all contributions are known beforehand to go to one place. Where each thread computes its own destination from the data — the gradient of an embedding table, to which every token of a batch adds a row's worth, and a token that occurs twice adds twice — the collisions cannot be known beforehand.

> **Kernel — Box 6.3: a count with a race, and without**
> The two kernels at the centre of lab 6b. The first has the fault seeded in it: between its read and its write, another thread may read the same counter.
>
> ```cuda
> extern "C" __global__
> void count_racy(const int* idx, int* hist, const int n)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) {
>         hist[idx[i]] = hist[idx[i]] + 1;
>     }
> }
>
> extern "C" __global__
> void count_atomic(const int* idx, int* hist, const int n)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) {
>         atomicAdd(&hist[idx[i]], 1);
>     }
> }
> ```
>
> On the host, where the rehearsal runs threads one after another, both kernels count correctly: the race is a property of the device. Both are this course's, authored and not yet run on one.

| Two threads, each: read, (add one,) write | Counter at the end |
| --- | --- |
| read$_1$ write$_1$ read$_2$ write$_2$ | 2 |
| read$_2$ write$_2$ read$_1$ write$_1$ | 2 |
| read$_1$ read$_2$ write$_1$ write$_2$ | 1 |
| read$_1$ read$_2$ write$_2$ write$_1$ | 1 |
| read$_2$ read$_1$ write$_1$ write$_2$ | 1 |
| read$_2$ read$_1$ write$_2$ write$_1$ | 1 |

**Exhibit 6.4.** Every order in which the reads and writes of two unsynchronized increments of one counter can fall (lab 6c): two of the six count both. For three threads there are 90 orders, and 6 count all three. A warp that executes each instruction of the increment in step is the worst case: all 32 threads read the old value, and whatever is written last is the old value and one. The table is a model of what can happen and not a promise: the guide assigns a race no behaviour at all.

Three properties of atomics.

*Atomic is not ordered, and so not deterministic.* "If an atomic instruction executed by a warp reads, modifies, and writes to the same location in global memory for more than one of the threads of the warp, each read/modify/write to that location occurs and they are all serialized, but the order in which they occur is undefined" (§7.1). For integers every order gives one sum. For floating point, by Part Two, it need not: "The ordering of arithmetic atomic operations depends on hardware scheduling which can vary between runs" (the current guide, §5.6.1.8). PyTorch says of `scatter_add_` that it "may behave nondeterministically when given tensors on a CUDA device", lists "`torch.nn.Embedding` when attempting to differentiate a CUDA tensor" among the operations its deterministic mode must alter, and warns that "Deterministic operations are often slower than nondeterministic operations". PyTorch gives no reason; the connexion with the order of atomic additions is this volume's inference.

*Atomics are serialized, and no maker prints their price.* The current guide says only: "block-scoped atomics are much faster than system-scoped atomics" and "shared memory atomics are faster than global memory atomics" (§3.2.4.1.2). The design that follows is to accumulate privately, in registers and shared memory, and to touch global memory atomically as seldom as may be.

*There are few of them.* `atomicAdd` exists for the integer and floating-point types; `atomicMin` and `atomicMax` for integers only. "Any atomic operation can be implemented based on `atomicCAS()` (Compare And Swap)", which "computes `(old == compare ? val : old)`, and stores the result back to memory at the same address", returning `old`: a thread reads the old value, computes the new, and has it stored only if the old is still there, repeating until it is.

**Exhibit 6.5.** *Awaiting the device run.* Lab 6b counts $2^{22}$ items into one bin, into 256 and into $2^{20}$, with the kernels of Box 6.3; asserts that the atomic count equals the host's, and that an atomic sum of numbers chosen so that no addition rounds equals the host's exactly; expects the racy count to fall short where bins are shared, and reports by how much; adds the same single-precision numbers atomically twenty times and reports how many different totals result; and reports, at each number of bins, the time of three kernels that read the same index and go to the same word — a plain store, the racy increment and the atomic one — so that the atomic's own cost can be read apart from the scatter's.

### 6.4 Part Four — The Running Total

> **Definition 6.5 (Scan).** "The all-prefix-sums operation takes a binary associative operator $\oplus$ with identity $I$, and an array of $n$ elements $[a_0, a_1, \dots, a_{n-1}]$ and returns the array $[I, a_0, (a_0 \oplus a_1), \dots, (a_0 \oplus a_1 \oplus \dots \oplus a_{n-2})]$" (M. Harris, S. Sengupta and J. D. Owens, *GPU Gems 3*, ch. 39). This is the *exclusive scan*; "In an inclusive scan, all elements including $j$ are summed." With addition it is the *prefix sum*: $[3\ 1\ 7\ 0\ 4\ 1\ 6\ 3]$ gives $[0\ 3\ 4\ 11\ 11\ 15\ 16\ 22]$.

A scan of ones and zeros counts, for each position, how many ones came before it, and a count is an address. "Stream compaction requires two steps, a scan and a scatter": mark each element that passes a test with a 1, scan the marks, and let each survivor write itself at the address the scan gives. To keep the elements of the array above that exceed 2: marks $[1\ 0\ 1\ 0\ 1\ 0\ 1\ 1]$, scan $[0\ 1\ 1\ 2\ 2\ 3\ 3\ 4]$, output $[3\ 7\ 4\ 6\ 3]$ (lab 6c). No two survivors have the same address: a scatter without collisions, without atomics, and the same on every run.

> **Trace — Box 6.4: a scan by two sweeps of the tree**
> The cast: the array $[3\ 1\ 7\ 0\ 4\ 1\ 6\ 3]$, scanned in place by the method the chapter cited gives "after Blelloch 1990". Computed by lab 6c.
>
> 1. *Up, pairs.* Each pair's sum replaces its right member: $[3\ \mathbf{4}\ 7\ \mathbf{7}\ 4\ \mathbf{5}\ 6\ \mathbf{9}]$.
> 1. *Up, fours.* $[3\ 4\ 7\ \mathbf{11}\ 4\ 5\ 6\ \mathbf{14}]$.
> 1. *Up, the whole.* $[3\ 4\ 7\ 11\ 4\ 5\ 6\ \mathbf{25}]$. This is the reduction of Exhibit 6.1, with its partial sums kept. Seven additions.
> 1. *The root is set to the identity.* $[3\ 4\ 7\ 11\ 4\ 5\ 6\ \mathbf{0}]$.
> 1. *Down, the whole.* A node holds the sum of all that precedes its subtree. It gives that to its left child, and that plus the left child's old value to its right: $[3\ 4\ 7\ \mathbf{0}\ 4\ 5\ 6\ \mathbf{11}]$.
> 1. *Down, fours.* $[3\ \mathbf{0}\ 7\ \mathbf{4}\ 4\ \mathbf{11}\ 6\ \mathbf{16}]$.
> 1. *Down, pairs.* $[\mathbf{0}\ \mathbf{3}\ \mathbf{4}\ \mathbf{11}\ \mathbf{11}\ \mathbf{15}\ \mathbf{16}\ \mathbf{22}]$: the exclusive scan. Seven additions and seven exchanges.

> **Proposition 6.6 (The work of a scan).** For $n$ a power of two the scan of Box 6.4 "performs $2 \times (n - 1)$ adds and $n - 1$ swaps", in $2 \log_2 n$ steps; a scan that adds, at step $d$, to every element the element $2^{d-1}$ places before it takes $\log_2 n$ steps and $n \log_2 n - (n - 1)$ additions.

*Proof.* Each sweep visits each of the $n - 1$ internal nodes of the tree once, adding once; the down-sweep exchanges once at each. The second count is $\sum_{d=1}^{\log_2 n} (n - 2^{d-1})$. For $n = 1024$: 2046 additions against 9217 (lab 6c). ∎

The scan needs an associative operator and, unlike NVIDIA's reduction, not a commutative one: CUB's scan "supports non-commutative sum operators". Of its own method, a different one from Box 6.4, CUB's documentation says that it "requires only $\sim$2$n$ data movement ($n$ inputs are read, $n$ outputs are written), and typically proceeds at 'memcpy' speeds": a scan, like a reduction, is memory bound.

### 6.5 Part Five — Softmax in One Pass

> **Definition 6.7 (Softmax; its safe form).** For $x \in \mathbb{R}^{V}$, $y = \mathrm{Softmax}(x)$ is $y_i = e^{x_i} / \sum_{j=1}^{V} e^{x_j}$. Since $e^{x_j}$ may overflow, it is computed in the *safe* form
>
> $$y_i = \frac{e^{x_i - m}}{\sum_{j=1}^{V} e^{x_j - m}}, \qquad m = \max_{k} x_k ,$$
>
> in which the largest term is 1 (M. Milakov and N. Gimelshein, NVIDIA, 2018, their equations (1) and (2)).

The safe form, as the authors found it in the frameworks of 2018, makes three passes: one for $m$, one for the normalizer $d = \sum_j e^{x_j - m}$, one to write the $y_i$; "This results in 4 memory access per vector element overall." And "The softmax function has a very low flops per byte ratio; that means the memory bandwidth should be limiting the performance". Their Algorithm 3 computes $m$ and $d$ together, in one pass:

$$m_0 = -\infty,\quad d_0 = 0; \qquad m_j = \max(m_{j-1}, x_j), \qquad d_j = d_{j-1}\, e^{m_{j-1} - m_j} + e^{x_j - m_j} \qquad (j = 1, \dots, V).$$

"At each iteration it needs to adjust the normalizer $d$ to the new maximum $m_j$ and only then add new value to the normalizer."

> **Theorem 6.8 (Milakov and Gimelshein, Theorem 1).** The recurrence computes $m_V = \max_{k=1}^{V} x_k$ and $d_V = \sum_{j=1}^{V} e^{x_j - m_V}$.

*Proof.* By induction on $V$, after the paper. For $V = 1$: $m_1 = x_1$, and $d_1 = 0 \cdot e^{-\infty} + e^{x_1 - m_1} = 1 = \sum_{j=1}^{1} e^{x_j - m_1}$. Suppose the statement for $S - 1$. Then $m_S = \max(m_{S-1}, x_S) = \max_{k \le S} x_k$, and

$$d_S = \Bigl(\sum_{j=1}^{S-1} e^{x_j - m_{S-1}}\Bigr) e^{m_{S-1} - m_S} + e^{x_S - m_S} = \sum_{j=1}^{S-1} e^{x_j - m_S} + e^{x_S - m_S} = \sum_{j=1}^{S} e^{x_j - m_S}.$$ ∎

That makes one pass of two. To make it a tree the paper defines an operation on pairs:

$$\begin{bmatrix} m_1 \\ d_1 \end{bmatrix} \oplus \begin{bmatrix} m_2 \\ d_2 \end{bmatrix} = \begin{bmatrix} \max(m_1, m_2) \\ d_1\, e^{m_1 - \max(m_1, m_2)} + d_2\, e^{m_2 - \max(m_1, m_2)} \end{bmatrix},$$

so that $[m_V; d_V] = [x_1; 1] \oplus [x_2; 1] \oplus \dots \oplus [x_V; 1]$, and says: "The operation $\oplus$ is associative, which enables parallel evaluation […]. It is also commutative […]. We omit the proofs for these two statements for brevity." They are these.

> **Proposition 6.9 (The operation is a maximum and a sum, side by side).** Consider pairs $p = [m; d]$ with $m$ real and $d > 0$: a set that contains every $[x; 1]$ and is closed under $\oplus$. Put $\sigma(p) = d\, e^{m}$. Then $p \oplus q$ has first component $\max(m_p, m_q)$ and $\sigma(p \oplus q) = \sigma(p) + \sigma(q)$. Consequently $\oplus$ is associative and commutative on such pairs, and for any grouping and any order of its operands
>
> $$[x_1; 1] \oplus \dots \oplus [x_V; 1] = \Bigl[\ \max_k x_k\ ;\ \sum_{j} e^{x_j - \max_k x_k}\ \Bigr].$$

*Proof.* Write $M = \max(m_p, m_q)$. The second component of $p \oplus q$ is $d_p e^{m_p - M} + d_q e^{m_q - M}$, and multiplying by $e^{M}$ gives $d_p e^{m_p} + d_q e^{m_q} = \sigma(p) + \sigma(q)$. A pair is determined by $(m, \sigma)$, since $d = \sigma e^{-m}$; so the map $p \mapsto (m_p, \sigma(p))$ is one-to-one, and it carries $\oplus$ to the operation $(m, \sigma), (m', \sigma') \mapsto (\max(m, m'), \sigma + \sigma')$, which is associative and commutative because $\max$ and $+$ are. Hence $\oplus$ is. For the last statement, $\sigma([x_j; 1]) = e^{x_j}$, so any product of the $V$ pairs has first component $\max_k x_k$ and $\sigma = \sum_j e^{x_j}$, whence $d = e^{-\max_k x_k} \sum_j e^{x_j}$. (Closure: the second component of $p \oplus q$ is a sum of positive terms.) The pair $[-\infty; 0]$ with which the recurrence starts lies outside the set. It acts as an identity against any pair of the set if $e^{-\infty}$ is read as 0; combined with itself the formula as printed gives $\infty - \infty$ in an exponent and defines nothing (lab 6c), so a kernel does well to start, as Box 6.5 does, from the first element. ∎

So the pair is a value a tree can reduce: the normalizer is a reduction, by an operator made for the purpose. *Two cautions.* The equality is of exact arithmetic; in floating point the groupings differ in their rounding, as every reduction's do (Part Two). And $\sigma$ serves the proof only: to compute $d\, e^{m}$ would be to overflow again. The pair is safe where $\sigma$ is not: by the display, applied to any sub-product of $n$ of the pairs, its $d$ is a sum of $n$ terms each at most 1 and one of them equal to 1, so $1 \le d \le n \le V$ (the paper asserts "$1 \le d_j \le j$" of the recurrence, as "easily proven by induction").

| Milakov and Gimelshein, Tesla V100 | Accesses an element | Measured |
| --- | --- | --- |
| naive softmax (may overflow) | 3 |  |
| safe softmax | 4 | the baseline |
| online softmax | 3 | $\sim$1.3x, large batch; $\sim$1.15x, small |
| safe softmax, then top-$K$ | 5 | the baseline |
| online softmax, then top-$K$ | 4 |  |
| online softmax fused with top-$K$, $K = 5$ | 1 | approaching 5x, large batch |
| the same, $K = 10$, 15, 30 | 1 | 3.5x, 2x, 1.4x |

**Exhibit 6.6.** The published counts and measurements (arXiv:1805.02867; single precision; CUDA Toolkit 9.1; "one threadblock per vector", the reductions by CUB; batches of 4,000 vectors and of 10; neither the timing method nor the inputs are stated). The accesses are counted by the authors, the speedups measured. "This is quite close to 1.33x reduction in memory accesses"; of the 5x, "2.5x due to function fusion and 2x due to Online Softmax itself."

> **Kernel — Box 6.5: the online normalizer as a kernel**
> The kernel of lab 6a that follows Algorithm 3. The batch is stored interleaved, element $j$ of vector $i$ at `x[j * b + i]`, and thread $i$ computes vector $i$, so that at every turn of the loop a warp reads 32 neighbouring words (Chapter 5).
>
> ```cuda
> extern "C" __global__
> void softmax_online(const float* x, float* y, const int b, const int v)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < b) {
>         float m = x[i];
>         float d = 1.0f;
>         for (int j = 1; j < v; ++j) {
>             const float xj = x[(long long)j * b + i];
>             const float e = expf(-fabsf(xj - m));
>             d = (xj > m) ? d * e + 1.0f : d + e;
>             m = fmaxf(m, xj);
>         }
>         for (int j = 0; j < v; ++j) {
>             y[(long long)j * b + i] = expf(x[(long long)j * b + i] - m) / d;
>         }
>     }
> }
> ```
>
> Two reads and a write for each element, where the safe form, with a loop for the maximum before a loop for the sum, makes three reads and a write. The two cases of the recurrence need the same exponential, $e^{-|x_j - m|}$, and differ only in what is done with it; so the kernel takes it once and is written so that the compiler may select between the two and need not branch: the threads of a warp, some of which meet a new maximum where others do not, then need not diverge (Chapter 3). Whether the compiler does select is its own affair. The kernel is this course's, authored and not yet run on a device.

**Exhibit 6.7.** *Awaiting the device run.* Lab 6a computes the softmax of a batch three ways — naive, safe and online — as kernels of the pattern of Box 6.5; asserts that each agrees with the host, that the safe and online forms agree with one another, and that the naive form overflows where they do not; expects the online form to be no slower than the safe; and reports the ratio beside the count's $4/3$, with the time of the safe form's first loop run alone, which is what the pass that the online form saves costs in this arrangement. Its arrangement is not the paper's — one thread a vector, 65,536 threads in all — and the count is no prediction for it: the ratio should near $4/3$ only where the memory's bandwidth binds, and near 1 where the exponentials do.

### 6.6 Part Six — The Few Largest

> **Definition 6.10 (Top-$K$; $k$-selection).** "The TopK function is producing the vector of $K$ integer indices referencing the largest values in the input vector, along with those values" (Milakov and Gimelshein). To find the $K$ largest or smallest of $\ell$ values without ordering the rest is *$k$-selection*.

"For input from global memory, k-selection cannot run faster than the time required to scan the input once at peak memory bandwidth. We aim to get as close to this limit as possible. Thus, we wish to perform a single pass over the input data […]. We want to keep intermediate state in the fastest memory: the register file" (Johnson, Douze and Jégou, 2017). Their method, WarpSelect, gives one warp to one array: lane $j$ takes elements $j, 32 + j, \dots$, so that "the reads are contiguous and coalesced into a minimal number of memory transactions"; each lane keeps a short sorted queue in registers as a first filter; the warp keeps a larger queue in registers across its lanes; and when a warp ballot shows that some lane's queue has come to hold a value better than the worst of the warp's, the queues are merged and sorted by warp shuffles, the $k$ best lying meanwhile in the queues together. It "maintains state entirely in registers, requires only a single pass over data and avoids cross-warp synchronization."

| Johnson, Douze and Jégou, one Titan X |  |
| --- | --- |
| WarpSelect, $k = 100$, of the memory's bandwidth limit | 55% |
| WarpSelect, $k = 1000$ | 16% |
| a full sort of each row (their §6.3, another experiment) | more than 10 times slower |

**Exhibit 6.8.** Published figures for selection (arXiv:1702.08734; CUDA 8.0; 10,000 rows of random single-precision values, rows of 1000 to 128,000). "Performance against peak possible drops off for all implementations at larger k", the price of "bigger thread queues and merge/sort networks".

To join softmax and selection in one kernel is *fusion*: Milakov and Gimelshein's Algorithm 4 carries $m$, $d$ and the $K$ best through one pass, writes $K$ probabilities, and makes "just one memory access per element of the input vector" (Exhibit 6.6). The libraries' own words on selection are few. `torch.topk`: "the indices of tied elements are not guaranteed to be stable and may vary across different invocations". NVIDIA's `cub::DeviceTopK` "will return K items in an unspecified order". CuPy's `argpartition` "fully sorts the given array".

### 6.7 The Bill

> **The Bill — Box 6.6: what each operation costs**
> A reduction of $N$ values: $N - 1$ applications of the operator, in $\log_2 N$ steps, and one read of each value. A scan by two sweeps: $2(N - 1)$, in $2 \log_2 N$ steps; by CUB's account of its own single-pass method, each value read once and written once. An atomic update: one turn at its address, in no promised order. Softmax: 4 accesses to memory an element in its safe form, 3 with the online normalizer, and 1 when fused with the selection of the $K$ largest (the authors' counts). Selection: one pass, at 55% of the roof for $k = 100$ on the card its authors used.

Threads add by a tree: in a warp by the shuffle, in a block through shared memory and the barrier, across blocks through global memory and a further launch. The tree needs an associative operator and adds in its own order, so that a floating-point sum depends, in its last places, on how the work was divided. Where destinations are computed, threads scatter and add atomically: every addition occurs, in no promised order, so that an atomic sum is not a deterministic one. Where destinations can be agreed beforehand they are agreed by a scan, two sweeps of the tree. The softmax's two reductions travel through one tree as a pair; fused with selection, one pass serves for all. None of these operations wants for arithmetic: each is bounded by its passes over memory.

**The register.** *Debts paid*: how threads add (Chapter 5's closing question). *Debts issued*: the online normalizer's larger use, in attention (payable in Chapter 8). *The audio chapter*: 5,672 spoken words. *The Bench*: lab 6a (softmax three ways) and lab 6b (a race seeded and caught) are device labs, authored and unverified — Exhibits 6.7 and 6.5 await them; lab 6c (trees by hand) is a pencil lab, run.

### 6.8 Problems

#### Tier I

> **Problem 6.1 (Steps and turns).** A block of 1024 threads holds 1024 numbers. (a) How many steps and how many additions does a tree need to sum them? (b) How many of the steps can be taken within warps, by shuffles alone? (c) If every thread instead adds its number atomically to one word, how many updates are serialized at that word?

> **Problem 6.2 (A scan by hand).** For the array $[2\ 0\ 5\ 1]$: (a) give the exclusive and the inclusive prefix sums; (b) carry out the two sweeps of Box 6.4, writing the array after each level; (c) compact the elements that are not zero, giving the marks, their scan and the output.

> **Problem 6.3 (The normalizer by hand).** For the logits $x = [0, \ln 2, \ln 4]$ follow the recurrence of Theorem 6.8 element by element, and give $m_3$, $d_3$ and the three probabilities. Check $d_3$ against its definition.

#### Tier II

> **Problem 6.4 (Sabotage: the histogram without atomics).** The first kernel of Box 6.3 is launched on 4096 items whose indices fall in 16 bins. It compiles, it runs without error, and on the host's rehearsal it counts exactly. (a) What is wrong with it, in the guide's words? (b) Two threads increment one bin. In how many of the possible interleavings is an increment lost? (c) Repair it. (d) The repaired kernel is changed to add a single-precision weight for each item. Is its result now the same on every run? On every device?

> **Problem 6.5 (Why every lane holds the total).** In Box 6.1: (a) show that after the step with $i = 2^{t}$ lane $L$ holds the sum of the starting values of all lanes that agree with $L$ in their bits below bit $t$; (b) conclude that after $i = 1$ every lane holds the total; (c) for single-precision values, write out the grouping of the additions that lane 0 has performed for a warp of 8, and say whether lane 1's sum is certain to have the same bits.

> **Problem 6.6 (The fold is the algorithm).** Show that applying the operation $\oplus$ of Part Five from the left, beginning from the pair $[-\infty; 0]$, reproduces the recurrence of Theorem 6.8; and that $[-\infty; 0]$ is an identity for $\oplus$ when $e^{-\infty}$ is read as 0.

#### Tier III

> **Problem 6.7 (What fusion buys, and when it stops ($\ast$)).** Count the accesses to memory, for each element of the input, of (a) safe softmax followed by a separate top-$K$; (b) online softmax followed by a separate top-$K$; (c) Algorithm 4, which carries $m$, $d$ and the $K$ best in one pass and writes only $K$ outputs. (d) Algorithm 4 keeps its $K$ best sorted by insertion. What does an element cost it in the worst case, and why did the authors' gain fall from 5x at $K = 5$ to 1.4x at $K = 30$ though the count of accesses did not change? (e) What would you keep in registers, and what in shared memory, for $K = 50$ over a vocabulary of 100,000, and which of Part Six's two methods does the question lead to?

### 6.9 Hints

> **Hint (Problem 6.1).** A warp is 32 threads, and $32 = 2^5$.

> **Hint (Problem 6.2).** On the way down a node gives one thing to its left child and another to its right.

> **Hint (Problem 6.3).** $e^{\ln a - \ln b} = a/b$.

> **Hint (Problem 6.4).** Only the read and the write touch memory; the addition is private. List the orders of those four events.

> **Hint (Problem 6.5).** Induction on $t$, downward from 4; the lane that $L$ reads at step $i$ differs from $L$ in exactly one bit.

> **Hint (Problem 6.6).** What does one step of the recurrence combine?

> **Hint (Problem 6.7).** An access is a read or a write of an element of the input or of the output; registers are not memory in this count.

### 6.10 Solutions

> **Solution (Problem 6.1).** (a) $\log_2 1024 = 10$ steps and 1023 additions (Proposition 6.2). (b) All ten: each warp reduces its 32 numbers in 5 shuffle steps; the 32 totals are then deposited in shared memory, the block synchronizes, and one warp takes them up and reduces them in 5 more. Shared memory and the barrier are used once, between the two. (c) 1024, each waiting its turn.

> **Solution (Problem 6.2).** (a) Exclusive $[0\ 2\ 2\ 7]$; inclusive $[2\ 2\ 7\ 8]$. (b) Up: $[2\ 2\ 5\ 6]$, then $[2\ 2\ 5\ 8]$. Root to the identity: $[2\ 2\ 5\ 0]$. Down: $[2\ 0\ 5\ 2]$, then $[0\ 2\ 2\ 7]$. (c) Marks $[1\ 0\ 1\ 1]$; their exclusive scan $[0\ 1\ 1\ 2]$; output $[2\ 5\ 1]$, three elements.

> **Solution (Problem 6.3).** $m_1 = 0$, $d_1 = 1$. Then $\ln 2 > 0$: $m_2 = \ln 2$, $d_2 = 1 \cdot e^{0 - \ln 2} + 1 = 1.5$. Then $\ln 4 > \ln 2$: $m_3 = \ln 4$, $d_3 = 1.5 \cdot e^{\ln 2 - \ln 4} + 1 = 1.75$. By definition $d_3 = (1 + 2 + 4)/4 = 1.75$. The probabilities are $e^{x_i - m_3}/d_3 = (1/4, 1/2, 1)/1.75 = 1/7, 2/7, 4/7$.

> **Solution (Problem 6.4).** (a) Two threads may read and write one location without synchronization: "Any data-race is undefined behavior". The rehearsal cannot show it, because there no thread runs until the one before has finished. (b) Four of six (Exhibit 6.4): every order in which both threads read before either writes. (c) Replace the statement by `atomicAdd(&hist[idx[i]], 1)`, as in `count_atomic`. (d) Not certainly either: every addition now occurs, but "the order in which they occur is undefined", and single-precision addition is not associative; for the integer count the order was immaterial. *Demonstrated* by a model (lab 6c): 4096 items, 16 bins, each warp's 32 increments made in step so that one write to each bin survives; the model's histogram totals 1766 of 4096, more than half being lost (it could not exceed 2048, sixteen a warp), and the atomic one totals 4096. Lab 6b seeds the same fault on a device, and awaits its run.

> **Solution (Problem 6.5).** (a) Before any step lane $L$ holds its own value, the sum over lanes agreeing with $L$ in all five bits. At the step $i = 2^{t}$ it adds the value of the lane whose number is $L$ with bit $t$ reversed, which by the hypothesis holds the sum over the lanes agreeing with *it* in bits $t$ and below; the two sets differ in bit $t$ and agree below it, so together they are the lanes agreeing with $L$ below bit $t$. (b) After $t = 0$ the condition is empty. (c) With values $v_0, \dots, v_7$ and steps $i = 4, 2, 1$, lane 0 computes $((v_0 + v_4) + (v_2 + v_6)) + ((v_1 + v_5) + (v_3 + v_7))$ and lane 1 computes $((v_1 + v_5) + (v_3 + v_7)) + ((v_0 + v_4) + (v_2 + v_6))$: the same two sums added in the other order, and addition of two floating-point numbers is commutative, so the bits agree. Lanes agree here because the tree is the same tree; a different tree would not.

> **Solution (Problem 6.6).** $[m_{j-1}; d_{j-1}] \oplus [x_j; 1]$ has first component $\max(m_{j-1}, x_j) = m_j$ and second $d_{j-1} e^{m_{j-1} - m_j} + 1 \cdot e^{x_j - m_j}$, which is $d_j$. For the identity: $[-\infty; 0] \oplus [m; d] = [m;\ 0 \cdot e^{-\infty - m} + d\, e^{0}] = [m; d]$, and likewise on the right, for $m$ finite; it is the pair with $\sigma = 0$, which the Proposition's set excludes, and combined with itself the formula defines nothing.

> **Solution (Problem 6.7).** (a) Three reads and a write for the softmax, and a read of each probability for the selection: 5. (b) Two reads and a write, and a read: 4. (c) One read: 1. (d) Up to $K$ comparisons and exchanges to place it; the accesses to memory stay at one, but the kernel ceases to be memory bound: "The cost of keeping partial TopK results […] increases quickly as K gets bigger", and "For these cases the TopK is dominating (in terms of runtime) over the Softmax." A count of accesses prices a kernel only while it is waiting for memory (Chapter 2). (e) $m$ and $d$ are two registers. Fifty values with their indices are a hundred words: too many to keep sorted by insertion in one thread's registers at every element, and few enough for a warp to hold across its lanes — which is WarpSelect's arrangement, a short queue in each lane as a filter and the $K$ best spread over the warp, merged by shuffles; and its state need never go to shared memory at all.

### 6.11 The Reading

Each entry was read at the page; the entry says in what.

- M. Milakov and N. Gimelshein, ["Online normalizer calculation for softmax"](https://arxiv.org/abs/1805.02867), 2018 (arXiv, 1805.02867). Nine pages, read whole in the PDF. Algorithm 3, its theorem, the operation on pairs, and Exhibit 6.6.
- M. Harris, ["Optimizing Parallel Reduction in CUDA"](https://developer.download.nvidia.com/assets/cuda/files/reduction.pdf), NVIDIA Developer Technology, undated slides. Read whole in the PDF. Exhibit 6.2; to be read with Remark 6.3.
- N. Whitehead and A. Fit-Florea, ["Precision & Performance: Floating Point and IEEE 754 Compliance for NVIDIA GPUs"](https://docs.nvidia.com/cuda/floating-point/), NVIDIA, 2011. The prose at NVIDIA's documentation pages and in the PDF of 2011; Exhibit 6.3 from the PDF, which NVIDIA's own server delivers from its content network.
- M. Harris, S. Sengupta and J. D. Owens, ["Parallel Prefix Sum (Scan) with CUDA"](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda), *GPU Gems 3*, ch. 39, 2007. Read at NVIDIA's developer pages; its figures, which are images, were not.
- NVIDIA, [*CUDA C++ Programming Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Programming_Guide.pdf): §7.1, §10.5, §10.14 (atomic functions), §10.22 (warp shuffle). Read in its PDF. The [current guide](https://docs.nvidia.com/cuda/cuda-programming-guide/), in part, at its web pages.
- Johnson, Douze and Jégou, "Billion-scale similarity search with GPUs", 2017, at [arXiv](https://arxiv.org/abs/1702.08734) as 1702.08734. Pages 3 to 8 read in the PDF: WarpSelect and Exhibit 6.8.
- The documentation of [NVIDIA's CUB and Thrust](https://nvidia.github.io/cccl/) (reduce, scan, top-K), of [PyTorch](https://docs.pytorch.org/docs/stable/notes/randomness.html) ("Reproducibility", `scatter_add_`, `topk`) and of CuPy (`argpartition`). Read at their pages.

## Chapter 7. The Solved Problem

*Companion to Chapter Seven. One matrix multiplication, billed three times: the kernel of three lines; the tiled kernel of the tutorials, with its two barriers and the two hazards they prevent; and a library's kernel, tiled once for each place where bytes can be held. The rule for a tile of any shape, proved, and the bound that the register file sets on it. The tensor cores, which a warp drives and which move the ridge point and not a byte. And what a caller still decides. One block is traced through two rounds, and each hazard is shown under a schedule that exposes it.*

### 7.1 Part One — The Careless Kernel

**The operation and its name.** The libraries call it GEMM: "GEMM is the BLAS term for a matrix-matrix multiplication" (NVIDIA, "Programming Tensor Cores in CUDA 9"), BLAS being the Basic Linear Algebra Subprograms. In full, the routine "performs the matrix-matrix multiplication $C = \alpha\,\mathrm{op}(A)\,\mathrm{op}(B) + \beta C$ where $\alpha$ and $\beta$ are scalars" (cuBLAS 12.9, §2.7.1). This chapter takes $\alpha = 1$, $\beta = 0$, no transposition, and for simplicity $n \times n$ matrices: $C = AB$, with $c_{ij} = \sum_{k} a_{ik} b_{kj}$.

> **Lemma 7.1 (The arithmetic).** Computed from its definition, with each sum begun at zero, the product of two $n \times n$ matrices takes $n^3$ multiplications and $n^3$ additions: $W = 2n^3$ operations, whatever the order in which they are done.

> **Remark 7.2 (Three counts of one thing).** The classical notes agree ("the algorithm we just described takes $2n^3$ flops", CS267). The cuBLAS documentation says that "a single $n \times n$ large matrix-matrix multiplication performs $n^3$ operations for $n^2$ input size" (§2.1.7), which counts a multiplication and its addition as one. CUTLASS's profiler prints, for an $m \times n$ result of depth $k$, a figure that is $2mnk + 2mn$ (lab 7c), which is consistent with counting the scaling and addition of GEMM's $\beta C$ as well. This volume counts $2n^3$.

NVIDIA's guide prints the kernel of three lines as "a straightforward implementation of matrix multiplication that does not take advantage of shared memory. Each thread reads one row of A and one column of B and computes the corresponding element of C […] A is therefore read B.width times from global memory and B is read A.height times" (*CUDA C++ Programming Guide* 12.9, §6.2.4; section numbers of the guide in this chapter are that edition's). The last sentence means that each *element* of $A$ is read once by every thread that needs it, and there are as many such threads as $B$ has columns.

> **Kernel — Box 7.1: the kernel of three lines**
> After the guide's first listing, with plain pointers for its matrix structure, and a guard so that $n$ need not be a multiple of the block (lab 7a). One thread to an element of the result; launched over a grid of $\lceil n/16 \rceil \times \lceil n/16 \rceil$ blocks of $16 \times 16$.
>
> ```cuda
> extern "C" __global__
> void matmul_naive(const float* a, const float* b, float* c, int n)
> {
>     int col = blockIdx.x * blockDim.x + threadIdx.x;
>     int row = blockIdx.y * blockDim.y + threadIdx.y;
>     if (row >= n || col >= n) return;
>     float sum = 0.0f;
>     for (int k = 0; k < n; ++k)
>         sum += a[row * n + k] * b[k * n + col];
>     c[row * n + col] = sum;
> }
> ```
>
> The running total `sum` lives in a register (the guide: "by accumulating results into Cvalue"). No thread reads what another writes: there is no race and no barrier.

> **Proposition 7.3 (The careless bill).** Let an element occupy $b$ bytes. The kernel of Box 7.1 requests $2n^3$ elements from global memory and writes $n^2$, so that, counting requests, $Q = b\,(2n^3 + n^2)$ and
>
> $$I \;=\; \frac{2n^3}{b\,(2n^3 + n^2)} \;=\; \frac{1}{b}\cdot\frac{1}{1 + 1/(2n)} ,$$
>
> which is $1/b$ to within one part in $2n$: one quarter in single precision, one half in half precision.

*Proof.* Each of the $n^2$ threads reads $n$ elements of $A$ and $n$ of $B$, and writes one of $C$. The operations are those of Lemma 7.1. ∎

For $n = 4096$ in half precision this is $0.4999$, the figure of Chapter 2 (lab 7c). On the H100 SXM, whose maker prints 67 teraFLOPS for single precision and 3.35 TB/s, the ridge point for that arithmetic is $20.00$ operations per byte (Exhibit 2.2); a kernel at $I = 1/4$ is permitted $0.84$ teraFLOPS (Exhibit 7.4).

> **Remark 7.4 (Requests and journeys).** Proposition 7.3 counts what threads ask of global memory. The roofline counts less: "we define total bytes accessed as those that go to the main memory after they have been filtered by the cache hierarchy. That is, we measure traffic between the caches and memory rather than between the processor and the caches" (Williams, Waterman and Patterson). Between a device's threads and its memory stand the L1 and L2 caches (Chapter 5), so $1/b$ is the intensity *if nothing is filtered*. Of a kernel of this kind, a product of one tile, NVIDIA's best practices guide says that a line fetched in one iteration could be reused in the next; "however, when many warps execute on the same multiprocessor simultaneously, as is generally the case, the cache line may easily be evicted from the cache between iterations $i$ and $i+1$" (§12.2.3.2 of its edition 12.9). That is said of the nearer cache: the same passage goes on to "the hardware L1 cache eviction policy". Of what the L2 does for such a kernel the guide says nothing. What the caches do for this kernel on a given card is measured by lab 7a, which reports whether a multiply ran faster than its bill and the device's bandwidth allow.

> **Remark 7.5 (The bill by transactions).** Chapter 5 counted a warp's read in transactions of 32 bytes. So counted, the careless kernel is charged half, or five eighths, of what Proposition 7.3 says, because the threads of a warp that ask for the same element of $A$ are served by one transaction, and, where a warp is two rows of the block, each element of $B$ is asked for twice: for blocks of $16 \times 16$ in single precision the bytes moved give $I = 0.5$, and for blocks of $32 \times 32$, $0.4$, against $0.25$ by requests. The tiled kernel's loads are fully coalesced, and its two counts agree (lab 7c).

### 7.2 Part Two — The Tile

The repair is the pattern of Chapter 5: "Shared memory […] can be used as scratchpad memory (or software managed cache) to minimize global memory accesses from a CUDA block" (§6.2.4). The threads of a block that computes a square of $C$ have their operands in common: the threads along one row of the square want the same row of $A$, and those down one column the same column of $B$. The guide's second kernel has the block fetch each such operand once. In the guide's words, "each thread block is responsible for computing one square sub-matrix Csub of C and each thread within the block is responsible for computing one element of Csub. […] Csub is equal to the product of two rectangular matrices: the sub-matrix of A of dimension (A.width, block_size) that has the same row indices as Csub, and the sub-matrix of B of dimension (block_size, A.width) that has the same column indices as Csub. In order to fit into the device's resources, these two rectangular matrices are divided into as many square matrices of dimension block_size as necessary and Csub is computed as the sum of the products of these square matrices. Each of these products is performed by first loading the two corresponding square matrices from global memory to shared memory with one thread loading one element of each matrix, and then by having each thread compute one element of the product. Each thread accumulates the result of each of these products into a register and once done writes the result to global memory."

The two rectangular matrices are the block's *bands*; the squares are *tiles*; the method is *tiling*, which the literature of the host calls *blocking* ("Any blocked version of this matrix multiplication algorithm", CS267).

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
% B, above C
\draw (60,52) rectangle (100,92);
\fill[gray!18] (70,52) rectangle (75,92);
\fill[gray!55] (70,72) rectangle (75,77);
\draw (70,52) rectangle (75,92);
\node[lbl,anchor=west] at (101,72) {$B$};
\node[lbl,anchor=west] at (76,74.5) {tile $t$ of the band};
% A, left of C
\draw (10,2) rectangle (50,42);
\fill[gray!18] (10,27) rectangle (50,32);
\fill[gray!55] (25,27) rectangle (30,32);
\draw (10,27) rectangle (50,32);
\node[lbl,anchor=east] at (9,12) {$A$};
\node[lbl,anchor=north] at (27.5,26) {tile $t$};
% C
\draw (60,2) rectangle (100,42);
\fill[gray!55] (70,27) rectangle (75,32);
\draw (70,27) rectangle (75,32);
\node[lbl,anchor=west] at (101,12) {$C$};
\node[lbl,anchor=west] at (101,29.5) {the block's square};
\draw[flow] (50,29.5) -- (69,29.5);
\draw[lane] (75,29.5) -- (100.5,29.5);
\draw[flow] (72.5,52) -- (72.5,33);
\node[lbl,anchor=east] at (9,29.5) {$T$ rows};
\node[lbl,anchor=south] at (72.5,92.5) {$T$ columns};
\end{tikzpicture}
```

**Exhibit 7.1.** One block's work (after the guide's Figure 9). The block computes a $T \times T$ square of $C$; it needs a band of $A$, $T$ rows by the full width, and a band of $B$, the full height by $T$ columns. It takes the two bands a pair of tiles at a time, $n/T$ pairs in all. Every block in the same row of the grid needs the same band of $A$, and every block in the same column the same band of $B$.

> **Kernel — Box 7.2: the tiled kernel**
> After the guide's second listing (lab 7a). Launched over a grid of $(n/T) \times (n/T)$ blocks of $T \times T$ threads, $T$ being `TILE`; $n$ must be a multiple of $T$ (the guide: "Matrix dimensions are assumed to be multiples of BLOCK_SIZE", which it sets to 16).
>
> ```cuda
> #ifndef TILE
> #define TILE 16
> #endif
> extern "C" __global__
> void matmul_tiled(const float* a, const float* b, float* c, int n)
> {
>     __shared__ float as[TILE][TILE];
>     __shared__ float bs[TILE][TILE];
>     int tx = threadIdx.x, ty = threadIdx.y;
>     int col = blockIdx.x * TILE + tx;
>     int row = blockIdx.y * TILE + ty;
>     float sum = 0.0f;
>     for (int t = 0; t < n / TILE; ++t) {
>         as[ty][tx] = a[row * n + (t * TILE + tx)];   // load
>         bs[ty][tx] = b[(t * TILE + ty) * n + col];
>         __syncthreads();                             // first barrier
>         for (int k = 0; k < TILE; ++k)               // multiply
>             sum += as[ty][k] * bs[k][tx];
>         __syncthreads();                             // second barrier
>     }
>     c[row * n + col] = sum;
> }
> ```
>
> The guide's comments on the two barriers: "Synchronize to make sure the sub-matrices are loaded before starting the computation", and "Synchronize to make sure that the preceding computation is done before loading two new sub-matrices of A and B in the next iteration". The two shared arrays take $2T^2$ elements: 2,048 bytes at $T = 16$ in single precision.

> **Trace — Box 7.3: one block through two rounds**
> The cast: $n = 4$ and $T = 2$, so four blocks of four threads, and two rounds to a block (the lab prints *step* for a round). $A$ holds 1 to 16 by rows; $B$ is $A$ with its rows in reverse order, its first row 13, 14, 15, 16 and its last 1, 2, 3, 4. The threads of block $(0,0)$ are numbered 0 to 3, with $(\mathtt{tx}, \mathtt{ty}) = (0,0), (1,0), (0,1), (1,1)$; they compute $c_{00}$, $c_{01}$, $c_{10}$, $c_{11}$, and each begins with a sum of zero. Computed by lab 7d.
>
> 1. *Round 0, the load.* Thread 0 sets `as[0][0]` $= a_{00} = 1$ and `bs[0][0]` $= b_{00} = 13$. Thread 1 sets `as[0][1]` $= a_{01} = 2$ and `bs[0][1]` $= b_{01} = 14$. Thread 2 sets `as[1][0]` $= a_{10} = 5$ and `bs[1][0]` $= b_{10} = 9$. Thread 3 sets `as[1][1]` $= a_{11} = 6$ and `bs[1][1]` $= b_{11} = 10$.
> 1. *The barrier.* All four wait until all four have loaded.
> 1. *Round 0, the multiply.* Thread 0: $1 \cdot 13 + 2 \cdot 9 = 31$. Thread 1: $1 \cdot 14 + 2 \cdot 10 = 34$. Thread 2: $5 \cdot 13 + 6 \cdot 9 = 119$. Thread 3: $5 \cdot 14 + 6 \cdot 10 = 130$. Of the four numbers thread 0 used it had fetched two; the 2 was fetched by thread 1 and the 9 by thread 2.
> 1. *The barrier.* All four wait until all four have multiplied.
> 1. *Round 1, the load.* Thread 0: `as[0][0]` $= a_{02} = 3$, `bs[0][0]` $= b_{20} = 5$. Thread 1: `as[0][1]` $= a_{03} = 4$, `bs[0][1]` $= b_{21} = 6$. Thread 2: `as[1][0]` $= a_{12} = 7$, `bs[1][0]` $= b_{30} = 1$. Thread 3: `as[1][1]` $= a_{13} = 8$, `bs[1][1]` $= b_{31} = 2$. The same eight cells, overwritten.
> 1. *The barrier.*
> 1. *Round 1, the multiply.* Thread 0: $3 \cdot 5 + 4 \cdot 1 = 19$, sum 50. Thread 1: $3 \cdot 6 + 4 \cdot 2 = 26$, sum 60. Thread 2: $7 \cdot 5 + 8 \cdot 1 = 43$, sum 162. Thread 3: $7 \cdot 6 + 8 \cdot 2 = 58$, sum 188.
> 1. *The barrier, and the writes.* $c_{00} = 50$, $c_{01} = 60$, $c_{10} = 162$, $c_{11} = 188$: the top left of $AB$.
>
> Four barriers, $2n/T$. Each of the block's sixteen fetches was of a different element, and each element fetched was used twice.

> **Definition 7.6 (The two hazards).** "When some threads within a block access the same addresses in shared or global memory, there are potential read-after-write, write-after-read, or write-after-write hazards for some of these memory accesses. These data hazards can be avoided by synchronizing threads in-between these accesses" (§10.6, on `__syncthreads()`). In Box 7.2: a *read-after-write hazard* is a read in the multiply that ought to follow another thread's load of the same cell and may precede it; the first barrier removes it. A *write-after-read hazard* is a load of the next round that ought to follow another thread's read of the same cell and may precede it; the second barrier removes it.

> **Trace — Box 7.4: each hazard, under a schedule that exposes it**
> The cast of Box 7.3, with shared memory begun as zeros (on a device it begins as whatever was there). The schedule: thread 0 runs until it must wait, then thread 1, then 2, then 3, a thread's turn ending at a barrier. Computed by lab 7d, which runs each thread event by event.
>
> 1. *The first barrier deleted.* In round 0 thread 0 loads its two cells and multiplies at once. It reads `as[0][1]`, which thread 1 has not yet written, and finds 0 where 2 was due; it reads `bs[1][0]`, which thread 2 has not yet written, and finds 0 where 9 was due. Thread 1 then finds 0 for the 10 that thread 3 owes, and thread 2 finds 0 for thread 3's 6. Thread 3, last, finds every cell loaded. In round 1 the same four reads find round 0's values where round 1's were due. The block writes $c_{00} = 46$, $c_{01} = 72$, $c_{10} = 106$ and $c_{11} = 188$, of which only the last is right. Over the four blocks, 12 of 16 elements are wrong. These are read-after-write hazards: every wrong read came before the write it needed.
> 1. *The second barrier deleted.* Thread 0 loads, waits at the barrier that remains, multiplies, and with nothing to stop it loads round 1's values over its two cells. So thread 1, multiplying for round 0, finds 3 in `as[0][0]` where 1 was due; thread 2 finds 5 in `bs[0][0]` where 13 was due; thread 3 finds 7 for 5 and 6 for 14. The block writes $c_{00} = 50$, which is right, and $c_{01} = 88$, $c_{10} = 122$, $c_{11} = 160$, which are not. Again 12 of 16. These are write-after-read hazards: every wrong read came after the cell had been written for the next round.
> 1. *A schedule that hides both.* Let the four threads take one event each in turn. Then every load of a round precedes every read of it and follows every read of the round before, barrier or no barrier, and both sabotaged kernels give the right product, with no wrong read at all.
> 1. *Random schedules.* Of 200 random interleavings, the kernel without its first barrier was wrong in all 200; without its second, wrong in 199 and right in one.
> 1. *A row at a time.* Let the two threads of each row of the block move together, as the threads of a warp commonly do, and the rows run one ahead of the other. Then every wrong read is of `bs` and none of `as`, since a row of `as` is written and read only by the threads of that row. Without the first barrier the row that runs ahead is spoiled; without the second, the row behind: 8 of 16 elements each time.
>
> In no run of any form was a result wrong without a wrong read, and the true kernel was right under every schedule tried.

> **Remark 7.7 (What to expect of a device).** At tiles of 8, 16 and 32 a warp holds whole rows of the block. If the threads of a warp move together, item 5 of Box 7.4 applies: the hazards run through the tile of $B$ alone, between warps. That is a deduction from the source and a model of the schedule; the guide no longer promises that a warp's threads move in step (Chapter 3), and nothing here was observed on a device. Nor is a hazard obliged to occur: with the second barrier gone, a warp that has finished its products must still wait on a fetch from global memory before it can overwrite a cell, and the other warps may have finished by then. The fault is in the kernel whether or not a run shows it.

**Exhibit 7.2.** *Awaiting the device run.* Lab 7b launches the kernel of Box 7.2 and its two sabotaged forms, each with one barrier deleted, twenty times apiece on inputs of small integers, for which every correct order of addition gives the same bits; asserts that the true kernel is exact every time and that the sabotaged ones write nowhere they should not; and reports, for each sabotage, in how many launches the result was wrong, in how many elements, and whether two wrong results agreed. It expects the kernel without its first barrier to be wrong at least once; of the kernel without its second it sets no expectation, for the reason given in Remark 7.7; and it reports a race that did not show as a finding that acquits nothing. On the host rehearsal, where each thread of a block is a thread of the host and the barrier a real one, the true kernel was exact and each sabotaged kernel was wrong in most elements of the result; that is a rehearsal's observation and not a measurement of any device.

> **Proposition 7.8 (The tiled bill).** Let $T$ divide $n$. The kernel of Box 7.2 requests $2n^3/T$ elements from global memory and writes $n^2$: $Q = b\,(2n^3/T + n^2)$, and
>
> $$I \;=\; \frac{2n^3}{b\,(2n^3/T + n^2)} \;=\; \frac{T}{b}\cdot\frac{1}{1 + T/(2n)} ,$$
>
> which is $T/b$ to within $T$ parts in $2n$: $T/4$ in single precision, $T/2$ in half.

*Proof.* Each of the $n^2$ threads makes $n/T$ rounds and in each reads one element of $A$ and one of $B$: $2n^3/T$ reads. In each round it performs $T$ multiplications and $T$ additions, $2n$ in all, so the operations are still $2n^3$. ∎

The guide's own account of the gain: "By blocking the computation this way, we take advantage of fast shared memory and save a lot of global memory bandwidth since A is only read (B.width / block_size) times from global memory and B is read (A.height / block_size) times." It gives no measurement. The best practices guide measures three kernels of its own on a Tesla V100, for a product in which each block needs only one $32 \times 32$ tile of each operand: without shared memory, with a tile of $A$ in shared memory, and with both, at effective bandwidths of 119.9, 144.4 and 195.5 GB/s; and says of them: "Note that the performance improvement is not due to improved coalescing in either case, but to avoiding redundant transfers from global memory." Those figures are bytes read and written per second, not operations, and they are not measurements of the kernel of Box 7.2.

> **Proposition 7.9 (A tile of any shape).** Let a block compute a $p \times q$ tile of $C$, bringing from global memory, for each stretch of depth $r$, the $p \times r$ tile of $A$ and the $r \times q$ tile of $B$ that the stretch needs, each element once. Then the block requests $n\,(p + q)$ elements whatever $r$ is, performs $2pqn$ operations, and, counting its $pq$ writes,
>
> $$I \;=\; \frac{2pqn}{b\,\bigl(n(p+q) + pq\bigr)} \;=\; \frac{2pq}{b\,(p+q)}\cdot\frac{1}{1 + pq/(n(p+q))} .$$

*Proof.* There are $n/r$ stretches, and each brings $pr + rq$ elements: $n(p+q)$ in all, in which $r$ has cancelled. Each of the $pq$ elements of the tile is a sum of $n$ products. ∎

> **Corollary 7.10 (Three cases).** (a) A square tile, $p = q = T$, has $I \approx T/b$: Proposition 7.8. (b) A tile that is the whole result, $p = q = n$, has $I = 2n/(3b)$ exactly: $n/3$ in half precision and $n/6$ in single, which is the careful bill of Chapter 2. (c) Among tiles holding a given number $S = pq$ of running sums, the square has the greatest intensity, and $I < \sqrt{S}/b$.

*Proof.* (a) and (b) by substitution. (c): with $pq = S$ fixed, $I = 2Sn/\bigl(b\,(n(p+q) + S)\bigr)$ decreases as $p + q$ grows, and $p + q \ge 2\sqrt{S}$ with equality when $p = q$: the square is best. For the bound, $2pq/(p+q)$ is the harmonic mean of $p$ and $q$, at most their geometric mean $\sqrt{S}$, and the second factor is less than one. ∎

The depth $r$ of a stretch does not enter the bill: it decides only how much shared memory the two input tiles take, $b\,r\,(p+q)$ bytes. What the block cannot avoid holding is the $pq$ running sums.

### 7.3 Part Three — How Wide a Tile

| $n = 4096$ | Single: bytes | $I$ | Half: bytes | $I$ |
| --- | --- | --- | --- | --- |
| the kernel of three lines | 549,822,922,752 | 0.2500 | 274,911,461,376 | 0.4999 |
| tiled, $T = 8$ | 68,786,585,600 | 1.9980 | 34,393,292,800 | 3.9961 |
| tiled, $T = 16$ | 34,426,847,232 | 3.9922 | 17,213,423,616 | 7.9844 |
| tiled, $T = 32$ | 17,246,978,048 | 7.9689 | 8,623,489,024 | 15.9377 |
| each element once | 201,326,592 | 682.67 | 100,663,296 | 1365.33 |

**Exhibit 7.3.** One multiplication, five bills (lab 7c; bytes requested from and written to global memory; $W = 2n^3 = 1.374 \times 10^{11}$ operations in every row). The first row is Chapter 2's careless bill and the last its careful one.

| Single precision, 67 teraFLOPS printed | H100 SXM | H200 SXM |
| --- | --- | --- |
| ridge point, operations per byte | 20.00 | 13.96 |
| permitted the kernel of three lines, $I = 1/4$, teraFLOPS | 0.84 | 1.20 |
| permitted the tiled kernel at $T = 8$ | 6.7 | 9.6 |
| at $T = 16$ | 13.4 | 19.2 |
| at $T = 32$, its widest | 26.8 | 38.4 |
| least square tile that reaches the ridge point | 80 | 56 |

**Exhibit 7.4.** The tiled kernel under the two roofs of Chapter 2 (lab 7c, from the makers' printed figures: 3.35 and 4.8 TB/s). A rate "permitted" is bandwidth times intensity, the slope of the roof at that intensity, with $I$ taken as $T/4$. With the $n^2$ elements written counted too, at $n = 4096$, a tile of 80 gives 19.81 and one of 56 gives 13.90, and the least tiles are 81 and 57.

**The wall.** The kernel of Box 7.2 gives one thread to each element of its tile, and a block holds at most 1,024 threads (Chapter 3): $T \le 32$ and $I \le 8$, on any card. Shared memory is not the constraint: two tiles of $T = 80$ are 51,200 bytes, and a block on a device of compute capability 9.0 may have 227 KB. To pass the ridge point a thread must hold more than one running sum.

**Exhibit 7.5.** *Awaiting the device run.* Lab 7a multiplies two single-precision matrices of 2,048 square five ways: by the kernel of Box 7.1, by that of Box 7.2 with tiles of 8, 16 and 32, and by the library through CuPy. It asserts that on inputs of small integers all five agree exactly with the host, and that on random inputs each is within the rounding bound that holds for any order of addition; measures the device's bandwidth with a copy; and reports each multiply's rate beside its bill and beside bandwidth times intensity, saying, where a rate exceeds what its bill by request permits, whether the count by transactions (Remark 7.5) accounts for it or only a cache can (Remark 7.4). It expects the library to be fastest and a tile of 16 to be no slower than a tile of 8. A tile of 32 against 16 it reports without an expectation, beside the number of blocks of each size that a multiprocessor of the device can hold: a block of 1,024 threads is one or two to a multiprocessor, and the best practices guide advises: "Use several smaller thread blocks rather than one large thread block per multiprocessor if latency affects performance. This is particularly beneficial to kernels that frequently call `__syncthreads()`" (Chapter 3). Whether the tile of 16 beats the kernel of three lines on a given card it predicts, and will report as a finding if it does not.

**The classical bound.** The analysis is older than the device. Lecture notes of 1996 for Berkeley's CS267 take "two levels of memory hierarchy, fast and slow", the fast holding $M$ words, and count "$q = f/m$ = average number of flops per slow memory reference". For the unblocked algorithm, which in their version holds a row of $A$ while columns of $B$ are fetched afresh, "$q = f/m = (2n^3)/(n^3 + 3n^2) \sim 2$"; blocked into an $N \times N$ array of sub-blocks, "$q \sim n/N$", the width of a sub-block; and since three sub-blocks must fit in the fast memory, "if we choose $N$ as small as possible […] then $q \sim \sqrt{M/3}$. Now $q$ is independent of $n$, and in fact essentially optimal": they cite a theorem of Hong and Kung (1981) that "any blocked version of this matrix multiplication algorithm has $q = O(\sqrt{M})$". Their $q$ is in operations per *word*, and their unblocked count is not Proposition 7.3's: the figures are not to be set beside this chapter's without conversion. Corollary 7.10(c) is the same square root, with the running sums in the place of $M$. The libraries of the host are built on the same reasoning: under a simple model, the block held in cache "should occupy as much of the cache as possible and should be roughly square" (Goto and van de Geijn).

**The debt of Chapter 2.** The road from $1/b$ to $2n/(3b)$ is Proposition 7.9, with the tile growing from a single element to the whole result. No kernel walks it to the end, and none needs to: beneath the roof, intensity past the ridge point buys nothing. The roofline's authors on kernels of this kind: "there are kernels where the operational intensity increases with problem size, such as for Dense Matrix and FFT problems"; "optimizations that improve cache performance increase operational intensity"; "This shift right of operational intensity could put a kernel in a different optimization region. The advice is generally to improve operational intensity of the kernel before other optimizations."

### 7.4 Part Four — What the Library Does

**Which library.** A program calls cuBLAS, NVIDIA's "implementation of BLAS (Basic Linear Algebra Subprograms)". Its documentation does not describe its kernels. Of the choice among them it says "Apply Heuristics to select the GEMM algorithm" (`CUBLAS_GEMM_DEFAULT`); the enumeration that let a caller name one of algorithms 0 to 23 is "to specify the algorithm for matrix-matrix multiplication on GPU architectures up to sm_75. On sm_80 and newer GPU architectures, this enumarant has no effect" (§2.2.9; the spelling is the document's). What NVIDIA does publish, in source, is CUTLASS, "a collection of abstractions for implementing high-performance matrix-matrix multiplication (GEMM) and related computations at all levels and scales within CUDA", with a document, "Efficient GEMM in CUDA", on how such a kernel is made. This Part is CUTLASS's account. In 2017 its authors wrote that "in most cases" it came "within a few percent of the performance of the hand-tuned assembly kernels in cuBLAS", and for the tensor cores not yet; nothing read for this chapter says how cuBLAS's kernels are written now.

> **Kernel — Box 7.5: CUTLASS's loop nest**
> As printed in "Efficient GEMM in CUDA", with its right-hand comments abridged to those that name the three levels and the main loop. "cta" is the thread block.
>
> ```cuda
> // threadblock-level concurrency
> for (int cta_n = 0; cta_n < GemmN; cta_n += CtaTileN) {
>   for (int cta_m = 0; cta_m < GemmM; cta_m += CtaTileM) {
>     // "GEMM mainloop": one iteration is one "stage"
>     for (int cta_k = 0; cta_k < GemmK; cta_k += CtaTileK) {
>       // warp-level parallelism
>       for (int warp_n = 0; warp_n < CtaTileN; warp_n += WarpTileN) {
>         for (int warp_m = 0; warp_m < CtaTileM; warp_m += WarpTileM) {
>           for (int warp_k = 0; warp_k < CtaTileK; warp_k += WarpTileK) {
>             // instruction-level parallelism
>             for (int mma_k = 0; mma_k < WarpTileK; mma_k += MmaK) {
>               for (int mma_n = 0; mma_n < WarpTileN; mma_n += MmaN) {
>                 for (int mma_m = 0; mma_m < WarpTileM; mma_m += MmaM) {
>                   mma_instruction(d, a, b, c);
>                 }
>               }
>             }
>           }
>         }
>       }
>     }
>   }
> }
> ```
>
> "This tiled loop nest targets concurrency among threadblocks, warps, and CUDA and Tensor Cores. It takes advantage of memory locality within shared memory and registers." Of the figure that accompanies the nest, where a *stage* is a level and not, as in the listing, a turn of the main loop: "Each stage depicts a nested level of tiling which corresponds to a layer of concurrency within the CUDA execution model and to a level within the memory hierarchy".

| Level | Bytes pass from, to | The kernel of Box 7.2 | CUTLASS |
| --- | --- | --- | --- |
| thread-block tile | global memory, shared memory | $16 \times 16$, one element a thread | tuned to the processor and the problem |
| warp tile | shared memory, registers | none: each thread reads shared memory for every product | a part of the block's tile to each warp |
| thread tile | registers, the arithmetic | one running sum a thread | many, as an "accumulated outer product"; or the tensor cores |

**Exhibit 7.6.** Three levels of tile, one for each place where bytes are held.

**The three levels, in CUTLASS's words.** *The thread-block tile*: "Each threadblock computes its portion of the output GEMM by iteratively loading tiles of input matrices and computing an accumulated matrix product. At the threadblock level, data are loaded from global memory. […] A larger threadblock means fewer fetches from global memory, thereby ensuring that DRAM bandwidth does not become a bottleneck." *The warp tile*: "Multiple warps within a threadblock fetch data from shared memory into registers and perform computations. […] For maximum performance, access to shared memory should be bank conflict free. To maximize data reuse within the warp, a large warp-level GEMM tile should be chosen." *The thread tile*: "Threads cannot access each other's registers, so we choose an organization that enables reuse of values held in registers for multiple math instructions. This results in a 2D tiled structure within a thread, in which each thread issues a sequence of independent math instructions to the CUDA cores and computes an accumulated outer product." A thread that holds $u$ elements of a column of $A$'s tile and $v$ of a row of $B$'s performs $uv$ multiplications and $uv$ additions on $u + v$ fetches from shared memory: the rule of Proposition 7.9 again, one level down (Problem 7.7). Each running sum is an *accumulator*, and "each accumulator is updated once per math operation, so it needs to reside in the fastest memory in the SM: the register file" (the authors' article of 2017).

| As printed, or computed from it | Single precision, ordinary units | Half-precision inputs, tensor cores |
| --- | --- | --- |
| thread-block tile, as printed | $128 \times 128$ | $256 \times 128$ |
| the problem, $m$, $n$, $k$, as printed | 3456, 4096, 4096 | 3456, 4096, 8192 |
| bytes and FLOPs, as printed | 180,355,072; 115,992,428,544 | 180,355,072; 231,956,545,536 |
| accumulators in the tile | 16,384: a quarter of a block's registers | 32,768: a half |
| accumulators a thread, among 256 threads | 64 | 128 |
| intensity by Proposition 7.9 | 32.00 | 85.33 |
| operations per byte, each matrix once | 643.1 | 1286.1 |

**Exhibit 7.7.** The two kernels of the examples in CUTLASS's profiler documentation: a single-precision GEMM for the ordinary units, which CUTLASS marks `simt`, and one for the tensor cores on half-precision inputs, marked `tensorop`; the tile of each is part of its printed name. *The examples name no card*, and their printed run times are therefore not given here; what is taken is the shape of each kernel and the form of its bill. The rows below the first three are this volume's arithmetic on them (lab 7c): the intensity is that of Proposition 7.9; the threads are counted from the examples' settings of four warps one way and two the other; and the profiler's own count of bytes, checked in lab 7c, is each matrix once, which is the careful bill.

> **Corollary 7.11 (The bound of the register file).** A block that keeps each running sum in a register of its own computes a tile of at most $S = 65{,}536$ elements, the guide's "maximum number of 32-bit registers per thread block" (64 K, Table 28; Chapter 3). By Corollary 7.10(c) its intensity, counted by requests, is below $256/b$: 64 in single precision and 128 in half.

Nor would shared memory hold more. The 227 KB that a block may address on a device of compute capability 9.0 holds the sums of a tile 241 wide at four bytes a sum, for an intensity of 120.5 in half precision (lab 7c).

In single precision 64 is past the H100's ridge point of 20, and the tile of 128 in Exhibit 7.7, at 32, is past it too. For half precision on the tensor cores it is not, and Part Five returns to that.

**What follows from full registers.** The consequences come in a chain ("Efficient GEMM in CUDA", under *Pipelining*): "The blocked structure demands a large storage allocation within the registers of each CUDA thread. The accumulator elements typically occupy at least half a thread's total register budget. Consequently, occupancy — the number of concurrent threads, warps, and threadblocks — is relatively low compared to other classes of GPU workloads. This limits the GPU's ability to hide memory latency and other stalls by context switching to other concurrent threads within an SM. To mitigate the effects of memory latency, CUTLASS uses *software pipelining* to overlap memory accesses with other computation within a thread. CUTLASS accomplishes this by double buffering at the following scopes. **Threadblock-scoped shared memory tiles:** two tiles are allocated in shared memory. One is used to load data for the current matrix operation, while the other tile is used to buffer data loaded from global memory for the next mainloop iteration. **Warp-scoped matrix fragments:** two fragments are allocated within registers. One fragment is passed to CUDA and TensorCores during the current matrix computation, while the other is used to receive shared memory fetch returns for the next warp-level matrix operation." Registers are one of the four budgets of occupancy (Chapter 3), and occupancy is what lets a multiprocessor turn to another warp while one waits on memory; the kernel of Box 7.2 does no arithmetic while it loads and fetches nothing while it multiplies.

**The epilogue.** "The above code focuses only on the matrix multiply computation $C = AB$ whose result is held in the registers of each thread within the threadblock. The mapping of logical elements in the output tile to each thread is chosen to maximize performance of the matrix multiply computation but does not result in efficient, coalesced loads and stores to global memory. The epilogue is a separate phase in which threads exchange data through shared memory then cooperatively access global memory using efficient striped access patterns. It is also the phase in which linear scaling and other elementwise operations may be conveniently computed using the matrix product results as inputs."

**When a wide tile is the wrong tile.** "However, large threadblock tiles may not match the dimensions of the problem well. If either the GEMM $M$ or $N$ dimension is small, some threads within the threadblock may not perform meaningful work, as the threadblock may be partially outside the bounds of the problem. If both $M$ and $N$ are small while $K$ is large, this scheme may launch relatively few threadblocks and fail to make full use of all multiprocessors within the GPU." The remedy is to divide the depth: "CUTLASS implements parallel reductions across threadblocks by partitioning the GEMM $K$ dimension and launching an additional set of threadblocks for each partition", which it calls *split K*, and which "requires the execution of 2 kernels", the second a reduction (Chapter 6) of the partial products, with a workspace to hold them. cuBLAS does the same and says what becomes of the order of the sum: "Some GEMM algorithms split the computation along the dimension K to increase the GPU occupancy, especially when the dimension K is large compared to dimensions M and N. When this type of algorithm is chosen by the cuBLAS heuristics or explicitly by the user, the results of each split is summed deterministically into the resulting matrix to get the final result" (§2.1.10). The same section warns that where the output type is narrower than the type computed in, the partial sums may overflow where a single accumulation would not have.

**Hopper.** "Starting with Hopper, CUTLASS 3.0 incorporates the concept of Warp Specialization as part of the kernel design. A thread block is partitioned into two sets of warps, producer warp group and consumer warp group. The producer warp group loads data from global memory into shared memory buffers using the new Tensor Memory Accelerator (TMA)." The consumer group "waits for the producer warp group to signal that the buffer is filled and then launches tensor core MMA operations". *Warp specialization* is named here and walked in Chapter 8.

### 7.5 Part Five — Tensor Cores

> **Definition 7.12 (Matrix multiply-accumulate).** "Tensor Cores are specialized high-performance compute cores for matrix multiply and accumulate (MMA) math operations" (NVIDIA, "Hopper Architecture In-Depth"). They "were first introduced in the NVIDIA V100 GPU", of which NVIDIA wrote in 2017: "Each Tensor Core provides a 4x4x4 matrix processing array that performs the operation $D = A * B + C$, where $A$, $B$, $C$, and $D$ are $4 \times 4$ matrices"; "The V100 GPU contains 640 Tensor Cores, 8 per SM". The $4 \times 4$ description is of that card; none was found for a later generation.

**How they are addressed.** By a warp, and not by a thread: "C++ warp matrix operations leverage Tensor Cores to accelerate matrix problems of the form $D = A*B + C$. These operations are supported on mixed-precision floating point data for devices of compute capability 7.0 or higher. This requires co-operation from all threads in a warp. In addition, these operations are allowed in conditional code only if the condition evaluates identically across the entire warp, otherwise the code execution is likely to hang" (§10.24, *Warp Matrix Functions*; the namespace is `nvcuda::wmma`, whence WMMA). The operand of a warp matrix function is a *fragment*: "An overloaded class containing a section of a matrix distributed across all threads in the warp. The mapping of matrix elements into fragment internal storage is unspecified and subject to change in future architectures." The multiplication itself "waits until all warp lanes have arrived at mma_sync, and then performs the warp-synchronous matrix multiply-accumulate operation $D = A*B + C$".

> **Kernel — Box 7.6: the guide's example, one tile in one warp**
> From §10.24.7: "The following code implements a 16x16x16 matrix multiplication in a single warp."
>
> ```cuda
> #include <mma.h>
> using namespace nvcuda;
>
> __global__ void wmma_ker(half *a, half *b, float *c) {
>    // Declare the fragments
>    wmma::fragment<wmma::matrix_a, 16, 16, 16, half, wmma::col_major> a_frag;
>    wmma::fragment<wmma::matrix_b, 16, 16, 16, half, wmma::row_major> b_frag;
>    wmma::fragment<wmma::accumulator, 16, 16, 16, float> c_frag;
>
>    // Initialize the output to zero
>    wmma::fill_fragment(c_frag, 0.0f);
>
>    // Load the inputs
>    wmma::load_matrix_sync(a_frag, a, 16);
>    wmma::load_matrix_sync(b_frag, b, 16);
>
>    // Perform the matrix multiplication
>    wmma::mma_sync(c_frag, a_frag, b_frag, c_frag);
>
>    // Store the output
>    wmma::store_matrix_sync(c, c_frag, 16, wmma::mem_row_major);
> }
> ```
>
> Half-precision operands, single-precision accumulators. The kernel never indexes a fragment by row and column: it loads, multiplies and stores. It is a tutorial kernel, as is the fuller one in NVIDIA's article of 2017, which loads every tile from "global memory in this example": the levels of Exhibit 7.6 above the innermost are still to be supplied.

| Multiplicands | Accumulator | Sizes, $m$-$n$-$k$ | Capability |
| --- | --- | --- | --- |
| `__half` | `float` or `__half` | 16x16x16, 32x8x16, 8x32x16 | 7.0 |
| `unsigned char`; `signed char` | `int` | 16x16x16, 32x8x16, 8x32x16 |  |
| `__nv_bfloat16` | `float` | 16x16x16, 32x8x16, 8x32x16 | 8.0 |
| `precision::tf32` | `float` | 16x16x8 | 8.0 |
| `double` | `double` | 8x8x4 | 8.0 |

**Exhibit 7.8.** What the warp matrix functions accept (§10.24.2, §10.24.3, §10.24.6; the experimental sub-byte forms omitted). A tile of the first multiplicand is $m \times k$, of the second $k \times n$, of the accumulator $m \times n$. The last column is the least compute capability where the guide states one. Of Hopper, NVIDIA's article says: "The FP8, FP16, BF16, TF32, FP64, and INT8 MMA data types are supported."

> **Definition 7.13 (TensorFloat-32).** TF32 is "a new compute mode added to Tensor Cores in the Ampere generation of GPU architecture. Dot product computation, which forms the building block for both matrix multiplies and convolutions, rounds FP32 inputs to TF32, computes the products without loss of precision, then accumulates those products into an FP32 output. TF32 is only exposed as a Tensor Core operation mode, not a type. All storage in memory and other operations remain completely in FP32, only convolutions and matrix-multiplications convert their inputs to TF32 right before multiplication" (NVIDIA, 2021). It "adopts 8 exponent bits, 10 bits of mantissa, and one sign bit"; single precision has 24 bits of mantissa of which 23 are stored. The guide says "reduced precision ($\ge$10 bits)" and that "the internal layout of this format is implementation defined".

| Peak rate, teraFLOPS | A100 | H100 SXM5, preliminary (2022) | H100 SXM, product page |
| --- | --- | --- | --- |
| single precision, ordinary units | 19.5 | 60 | 67 |
| TF32, tensor cores: dense, and with sparsity | 156, 312 | 500, 1000 |  |
| half precision, tensor cores: dense, and with sparsity | 312, 624 | 1000, 2000 | 1,979 with sparsity |

**Exhibit 7.9.** NVIDIA's printed peak rates. The first two columns are from the tables of "Hopper Architecture In-Depth" (March 2022), read at NVIDIA's page through a tool that relays a page in fragments, so that the pairing of the two figures in a cell is that reading's; the H100's are marked there "Preliminary performance estimates for H100 based on current expectations and subject to change in the shipping products", and the second figure of each pair "Effective TFLOPS / TOPS using the Sparsity feature". The third column is the product page of Chapter 2. That article is the one place read where NVIDIA prints a dense tensor-core figure for Hopper, and it is a preliminary one; that this volume takes half of 1,979 as the dense rate remains its own reading (Exhibit 2.1), with which the article's pairs agree in form.

**Reaching them.** Through the warp matrix functions; or through a library. "Starting with cuBLAS version 11.0.0, the library may automatically make use of Tensor Core capabilities wherever possible, unless they are explicitly disabled by selecting pedantic compute modes in cuBLAS"; "It should be noted that the library will pick a Tensor Core enabled implementation wherever it determines that it would provide the best performance"; and, of the conditions on dimensions and alignment that its earlier versions imposed, "Aside from FP8, there are no longer any restrictions on matrix dimensions and memory alignments to use Tensor Cores", though nine conditions of alignment to 16 bytes are still listed as needed "to get the most performance" (§2.1.11).

**Under the roof.** A tensor core raises $\pi$ and leaves $\beta$ alone, so it moves the ridge point $\rho = \pi/\beta$ to the right: on the H100 SXM from 20.00 operations per byte for the ordinary units to 295.4 for half precision on the tensor cores, by the halved figure (Exhibit 2.2). To have $T/2 \ge 295.4$ a square tile must be 591 wide, and its 349,281 accumulators are 5.33 times what Corollary 7.11 allows a block (lab 7c). The tensor-core kernel of Exhibit 7.7 has a tile of $256 \times 128$: 32,768 accumulators, half the registers of a block, and by Proposition 7.9 an intensity of $85.33$, counted by requests. So on such a card the tiles of one block do not by themselves bring a tensor-core kernel beneath the flat part of the roof, and the difference between requests and journeys (Remark 7.4) is no longer a qualification: if such a kernel is to reach the flat, the cache must supply the rest, and CUTLASS designs for it: "To maximize reuse of data held in the last level cache, CUTLASS defines several functions to affect the mapping of threadblocks to logical partitions of the GEMM problem. These map consecutively launched threadblocks to packed two-dimensional regions of the partitioned GEMM problem to increase the probability that these will access the same tiles of global memory at approximately the same time." The blocks along a row of Exhibit 7.1 want one band of $A$; the cache is the level of tiling above the block. The roofline's authors allow for it ("Fallacy: The Roofline model must use DRAM bandwidth. If the working set fits in the L2 cache, the diagonal Roofline could be L2 cache bandwidth instead of DRAM bandwidth, and the operational intensity on the X-axis would be based on Flops per L2 cache byte accessed"), and NVIDIA's performance guide computes a ridge point both ways for an older card (Chapter 2). No source read for this chapter measures how much of the difference the cache supplies on any card, and none is offered here.

### 7.6 Part Six — What Is Left to the Caller

*Solved* means that the kernel is not the caller's to write: of its own parts CUTLASS says, "When used to construct device-wide GEMM kernels, they exhibit nearly optimal utilization of peak theoretical throughput." That is said of CUTLASS; for cuBLAS there is only Remark 7.14. A linear layer's forward pass in training, the two products of like size in its backward pass, and prefill are this kernel. Three things remain with the caller, in training and in serving alike.

**Precision.** The library's default keeps the precision asked for: `CUBLAS_DEFAULT_MATH` "is the default and highest-performance mode that uses compute and intermediate storage precisions with at least the same number of mantissa and exponent bits as requested. Tensor Cores will be used whenever possible" (§2.2.10). TF32 for single-precision data has to be asked for. cuBLAS has a math mode for it, whose name ends `TF32_TENSOR_OP_MATH` ("Enable acceleration of single-precision routines using TF32 tensor cores"), and a compute type, whose name ends `32F_FAST_TF32`. CuPy asks for it when the environment variable `CUPY_TF32` is set to 1. In PyTorch the flag for matrix multiplication "defaults to True in PyTorch 1.7 to PyTorch 1.11, and False in PyTorch 1.12 and later", and the flag for cuDNN "defaults to True"; since PyTorch 2.9 the documentation prefers a newer setting of the same choice, `fp32_precision`, and says the older flags are "going to be deprecated".

| PyTorch's example, "on A100" | Time | Greatest error against double precision | Over the mean magnitude |
| --- | --- | --- | --- |
| TF32 allowed | 0.016 s | 0.1747 | 0.0022 |
| TF32 not allowed | 0.11 s | 0.0031 | 0.000039 |

**Exhibit 7.10.** One product of two random $10240 \times 10240$ single-precision matrices, from PyTorch's note on CUDA semantics (version 2.15); the mean magnitude of an element of the product is given as 80.7277. The note does not say how the times were taken. "From the above example, we can see that with TF32 enabled, the speed is $\sim$7x faster on A100, and that relative error compared to double precision is approximately 2 orders of magnitude larger. Note that the exact ratio of TF32 to single precision speed depends on the hardware generation, as properties such as the ratio of memory bandwidth to compute as well as the ratio of TF32 to FP32 matmul throughput may vary from generation to generation or model to model."

> **Remark 7.14 (A division).** The product of Exhibit 7.10 is $2 \cdot 10240^3 = 2.147 \times 10^{12}$ operations. At the two printed times that is 19.5 teraFLOPS without TF32 and 134 with it (lab 7c). NVIDIA's table for the A100 (Exhibit 7.9) prints 19.5 for single precision on the ordinary units and 156 for TF32 on the tensor cores. The division is this volume's, on times of two significant figures whose manner of taking the note does not state; on that showing the library's single-precision kernel ran at the flat part of its card's roof.

For training, NVIDIA's own study reported that "All the dozens of considered DL workloads match FP32 accuracy, loss values, and training behavior, with no changes to hyperparameters or training scripts"; it also notes that "speedups observed for networks in practice vary, since all memory accesses remain FP32 and TF32 mode doesn't affect layers that are not convolutions or matrix multiplies". For serving, the same flags govern a model held in single precision, and "TF32 does not accelerate layers that operate on non-FP32 tensors": a model held in half precision is already on the tensor cores at the precision it asked for.

**Reproducibility.** "By design, all cuBLAS API routines from a given toolkit version, generate the same bit-wise results at every run when executed on GPUs with the same architecture and the same number of SMs. However, bit-wise reproducibility is not guaranteed across toolkit versions because the implementation might differ due to some implementation changes. This guarantee holds when a single CUDA stream is active only. If multiple concurrent streams are active, the library may optimize total performance by picking different internal implementations" (§2.1.4 of edition 12.9; the current web edition reads "This guarantee no longer holds when multiple CUDA streams are active or fixed-point emulation is used"). A different kernel means a different tile and perhaps a different split, hence a different order of addition (Chapter 6).

**Shape.** Tiling reuses a byte once fetched, and a product has reuse to offer only if it is large in all three dimensions. cuBLAS: "It is clear that even with millions of small independent matrices we will not be able to achieve the same GFLOPS rate as with a one large matrix" (§2.1.7). And a decode step for a batch of $R$ requests uses each weight $R$ times and no more: in half precision its intensity is $R$ (Chapter 2, on decode, where the batch was written $B$), and no tile, at any level, raises the intensity of a product that uses each byte once.

### 7.7 The Bill

> **The Bill — Box 7.7: one multiplication, three kernels**
> $W = 2n^3$ in all three. The kernel of three lines requests $2n^3$ elements: $I \approx 1/b$. The tiled kernel requests $2n^3/T$: $I \approx T/b$, at most $32/b$ with one thread to an element. A block computing a $p \times q$ tile requests $n(p+q)$ elements whatever the depth of its stretches: $I \approx 2pq/(b(p+q))$, below $\sqrt{S}/b$ for $S$ running sums, and so below $256/b$ where each sum has a register. The whole result as one tile: $I = 2n/(3b)$. A tensor core changes none of these; it raises $\pi$, and so $\rho$.

Three lines get the arithmetic right and fetch every operand afresh for every thread that wants it. The tutorial's kernel fetches each operand once for a block and uses it $T$ times, through shared memory, between two barriers, each of which prevents a hazard. A library's kernel tiles three times, for shared memory, for a warp's registers and for a thread's, holds many accumulators to a thread, and pays for its full registers with pipelining, an epilogue, and a choice among kernels by the shape of the problem. The tensor cores are driven by a warp on fragments held across its registers; they move the ridge point outward, past what a block's tiles can supply by themselves, and the L2 cache supplies part of the rest. The caller keeps the precision, the conditions of reproducibility, and the shape.

**The register.** *Debts paid*: how a multiplication goes from an intensity of one half toward $n/3$ (Chapter 2); the tiled multiplication through shared memory, rehearsed on the host, its device run awaited (Chapter 5). *Debts issued*: warp specialization, walked in Chapter 8; what each format costs in accuracy, Chapter 11. *The audio chapter*: 6,907 spoken words. *The Bench*: lab 7a (three multiplies) and lab 7b (a barrier removed) are device labs, authored and unverified — Exhibits 7.5 and 7.2 await them; lab 7c (three bills) and lab 7d (one block by hand) are pencil labs, run. The host rehearsal now runs a kernel with a barrier (`LAUNCH_BLOCKS`; the Bench Manual).

### 7.8 Problems

#### Tier I

> **Problem 7.1 (Two bills by hand).** Two single-precision matrices of 1,024 square are multiplied. Find the elements requested from global memory, the bytes requested and written, and the operational intensity, for (a) the kernel of Box 7.1; (b) the kernel of Box 7.2 with $T = 16$; (c) with $T = 32$. (d) By what factor does each of (b) and (c) fall short of $T/4$, and why?

> **Problem 7.2 (How wide, on another card).** A card's maker prints 30 teraFLOPS for single precision and 1 TB/s. (a) What is its ridge point for that arithmetic? (b) What is the least square tile that reaches it? (c) What rate does the roof permit the kernel of Box 7.2 at its widest? (d) How many accumulators does the tile of (b) need, and is that within a block's registers?

> **Problem 7.3 (What the tiles occupy).** (a) How many bytes of shared memory do the two arrays of Box 7.2 take at $T = 16$, 32 and 80, in single precision? (b) What is the widest $T$ whose two arrays fit in 227 KB? (c) Which limit does the kernel of Box 7.2 meet first as $T$ grows, and at what $T$?

#### Tier II

> **Problem 7.4 (Sabotage: the second barrier removed).** Delete the second `__syncthreads()` of Box 7.2. (a) Which hazard of Definition 7.6 is now possible, between which two statements? (b) For $n = 4$ and $T = 2$, give an order of execution of the four threads of one block under which an element of the result is wrong, and one under which every element is right. (c) Lab 7b launches the sabotaged kernel twenty times. If every launch gave the right answer, what would that show about the kernel? (d) Would deleting the first barrier and keeping the second be safer?

> **Problem 7.5 (A tile of any shape).** (a) A block computes a $64 \times 16$ tile of the result of a large single-precision product. What is its intensity, and that of a $32 \times 32$ tile with the same number of running sums? (b) Show that the bill does not change if the block takes its bands in stretches of depth 1. What does change? (c) From Proposition 7.9 recover the two figures of Chapter 2 for $n = 4096$ in half precision.

> **Problem 7.6 (Coalescing and banks in the tiled kernel).** Take Box 7.2 with $T = 32$, so that a warp is one row of the block, and suppose the arrays aligned to 32 bytes and $n$ a multiple of 32. (a) How many 32-byte transactions does a warp's load of its part of $A$'s tile take, and its load of $B$'s? (b) In the multiply, do the reads of `as[ty][k]` by the threads of a warp conflict in the banks of shared memory? Do the reads of `bs[k][tx]`? (c) Answer (b) again for $T = 16$, where a warp is two rows.

#### Tier III

> **Problem 7.7 (The rule at every level ($\ast$)).** A thread holds a $u \times v$ rectangle of accumulators. At each step it fetches from shared memory $u$ elements of a column of $A$'s tile and $v$ elements of a row of $B$'s, and adds to each accumulator the product of its pair. (a) How many operations does it perform for each element fetched? Compare Proposition 7.9. (b) How many registers does it need for accumulators and operands when $u = v = 8$? (c) A multiprocessor has 65,536 registers. If every thread of a kernel needs 128, how many threads can be resident, how many warps, and what does CUTLASS conclude from such a count? (d) The thread-block tile of the first kernel of Exhibit 7.7 is $128 \times 128$ and, on the reading given there, is shared among 256 threads. How many accumulators is that to a thread, and what would the tile of the kernel of Box 7.2 have to be for the same intensity?

> **Problem 7.8 (PyTorch's error, estimated ($\ast$)).** In Exhibit 7.10 the operands have independent standard normal elements and $n = 10240$. (a) An element of the product is a sum of $n$ products of independent standard normals. What is its standard deviation, and what is the mean of its magnitude? Compare the 80.7277 that PyTorch prints. (b) Suppose that rounding an operand to TF32 multiplies it by $1 + \delta$ with $\delta$ of root-mean-square size about $2 \times 10^{-4}$, independently for each operand. Estimate the standard deviation of the error in one element of the product. (c) The exhibit's error is the greatest over all $n^2$ elements. Estimate it, taking the greatest of $10^8$ independent normal deviates to be about 5.7 standard deviations, and compare 0.1747. (d) Which of your assumptions is the weakest?

### 7.9 Hints

> **Hint (Problem 7.1).** Propositions 7.3 and 7.8; do not forget the $n^2$ elements written.

> **Hint (Problem 7.2).** $\rho = \pi/\beta$, and $I \approx T/4$.

> **Hint (Problem 7.3).** Two arrays of $T^2$ elements of four bytes. A block has at most 1,024 threads.

> **Hint (Problem 7.4).** For (b), let one thread run as far as it can before any other moves; then let all four move in step. Box 7.4 does both.

> **Hint (Problem 7.5).** The harmonic mean of 64 and 16.

> **Hint (Problem 7.6).** A float is four bytes and a transaction 32. Two threads that read the same word of shared memory do not conflict (Chapter 5).

> **Hint (Problem 7.7).** $uv$ multiplications and $uv$ additions for $u + v$ fetches.

> **Hint (Problem 7.8).** The product of two independent standard normals has mean zero and variance one. For a normal variable of standard deviation $\sigma$ the mean magnitude is $\sigma\sqrt{2/\pi}$. To first order $(1+\delta_1)(1+\delta_2) - 1 = \delta_1 + \delta_2$.

### 7.10 Solutions

> **Solution (Problem 7.1).** (a) $2n^3 = 2{,}147{,}483{,}648$ elements requested; $4\,(2n^3 + n^2) = 8{,}594{,}128{,}896$ bytes; $I = 0.2499$. (b) $2n^3/16 = 134{,}217{,}728$ elements; $541{,}065{,}216$ bytes; $I = 3.969$. (c) $67{,}108{,}864$ elements; $272{,}629{,}760$ bytes; $I = 7.877$. (d) By the factors $1 + T/(2n)$ of Proposition 7.8, 1.0078 and 1.0156: the $n^2$ elements written are the same in every bill, and a larger share of a smaller one.

> **Solution (Problem 7.2).** (a) $30 \times 10^{12} / 10^{12} = 30$ operations per byte. (b) $T/4 \ge 30$ gives $T = 120$. (c) Its widest tile is 32, $I = 8$, and the roof permits $8 \times 1$ TB/s $= 8$ teraFLOPS of the 30. (d) $120^2 = 14{,}400$ accumulators, within the 65,536 registers of a block; but not one to a thread, since a block has at most 1,024 threads: each thread must hold some fourteen or more.

> **Solution (Problem 7.3).** (a) $8T^2$ bytes: 2,048; 8,192; 51,200. (b) $8T^2 \le 227 \times 1024 = 232{,}448$ gives $T \le 170$. (c) The limit on threads, at $T = 32$: a block of $33 \times 33$ would have 1,089 threads. Shared memory would not bind until $T = 171$.

> **Solution (Problem 7.4).** (a) The write-after-read hazard, between the multiply of one round and the load of the next: a thread that has finished its products goes on to overwrite its cells of `as` and `bs` while another thread has yet to read them. (b) Box 7.4 gives both: with one thread run ahead of the rest, that thread's second load reaches a cell before a neighbour's first multiply has read it; with all four in step, every load of a round follows every read of the round before, and the result is right. (c) Nothing: a hazard is a possibility, and a schedule under which it does not occur proves only that such schedules exist. The kernel is wrong because the guide's condition for its correctness is not met, not because a run has shown it. (d) No. That is the read-after-write hazard: a thread may multiply by cells that their owners have not yet loaded. Box 7.4 shows it under the same schedule.

> **Solution (Problem 7.5).** (a) $2 \cdot 64 \cdot 16 / (4 \cdot 80) = 6.4$, against $32/4 = 8$ for the square: the same 1,024 running sums, a fifth less intensity (Corollary 7.10(c)). (b) Each stretch of depth 1 brings one column of $A$'s band, $p$ elements, and one row of $B$'s, $q$: $n$ stretches, $n(p+q)$ elements, as before. What changes is the shared memory the operands occupy, now $b\,(p+q)$ bytes, and the number of barriers, now $2n$; the reuse of each fetched element is unchanged, since an element of $A$'s column is still used $q$ times and one of $B$'s row $p$ times. (c) With $p = q = 1$: $I = 2n/(b(2n+1)) = 0.4999$ for $b = 2$. With $p = q = n$: $2n/(3b) = 1365.3$.

> **Solution (Problem 7.6).** (a) A warp loads 32 consecutive floats of a row of $A$: 128 bytes, four transactions. Its 32 threads share one value of `ty`, so its load of $B$ is also 32 consecutive floats of one row: four transactions. Both are fully coalesced: every byte moved is used. (b) All 32 threads read the same word `as[ty][k]`: one word, broadcast, no conflict. They read `bs[k][tx]` for 32 consecutive `tx`: 32 consecutive words, one in each bank, no conflict. (c) The warp holds rows `ty` and `ty + 1`, with `tx` from 0 to 15 in each. It reads two words of `as`, sixteen words apart and so in different banks; and sixteen words of `bs`, each read by two threads, which is the same word and no conflict. The kernel is free of bank conflicts at both widths.

> **Solution (Problem 7.7).** (a) $2uv/(u+v)$: the form of Proposition 7.9 with the thread's rectangle in the place of the block's tile, and shared memory in the place of global. (b) 64 accumulators and 16 operands, 80, before any index or address. (c) $65{,}536/128 = 512$ threads, 16 warps; "Consequently, occupancy […] is relatively low", the multiprocessor has few warps to turn to while one waits, and the kernel must overlap its own fetches with its arithmetic. (d) $128 \cdot 128 / 256 = 64$ accumulators a thread. The intensity is $128/4 = 32$; the kernel of Box 7.2 would need $T = 128$, a block of 16,384 threads, sixteen times what a block may have.

> **Solution (Problem 7.8).** (a) Variance $n$, so $\sigma = \sqrt{10240} = 101.2$; the sum is very nearly normal, and its mean magnitude is $\sigma\sqrt{2/\pi} = 80.74$. PyTorch prints 80.7277 for its sample. (b) Each product $a_k b_k$ is in error by about $a_k b_k(\delta_1 + \delta_2)$, of variance $2 \cdot (2 \times 10^{-4})^2$; the $n$ errors are independent, so the error of the sum has standard deviation $\sqrt{2n} \cdot 2 \times 10^{-4} = 0.029$. (c) $5.7 \times 0.029 = 0.16$, against 0.1747. (d) The size given for $\delta$. Rounding to 11 significant bits bounds a relative error by $2^{-11} = 4.9 \times 10^{-4}$, and its root-mean-square size depends on how the significands are distributed; $2 \times 10^{-4}$ is a plausible value, not a derived one, and the agreement in (c) is of an order of magnitude and no better. The single-precision row of the exhibit, 0.0031, is smaller by a factor of 56, nowhere near the 8,192 that thirteen more bits would give: its error comes from the rounding of sums, not of operands.

### 7.11 The Reading

Each entry was read at the page; the entry says in what.

- NVIDIA, [*CUDA C++ Programming Guide*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUDA_C_Programming_Guide.pdf): §6.2.4 (shared memory; the two kernels), §10.6, §10.24 (warp matrix functions). Read in its PDF.
- NVIDIA CUTLASS, ["Efficient GEMM in CUDA"](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/efficient_gemm.html). Read whole at the project's repository, and the loop nest again at NVIDIA's documentation pages. Box 7.5. With it the project's [README](https://github.com/NVIDIA/cutlass) and its profiler's documentation (Exhibit 7.7), in part.
- NVIDIA, [*cuBLAS*, Release 12.9](https://docs.nvidia.com/cuda/archive/12.9.1/pdf/CUBLAS_Library.pdf): §2.1.4 (reproducibility), §2.1.7, §2.1.10 (numerical behaviour of GEMM), §2.1.11 (tensor cores), §2.2.9 to §2.2.11, §2.7.1, §2.8.12. Read in its PDF; the [current web edition](https://docs.nvidia.com/cuda/cublas/) in part.
- J. Appleyard and S. Yokim, ["Programming Tensor Cores in CUDA 9"](https://developer.nvidia.com/blog/programming-tensor-cores-cuda-9/), NVIDIA, 2017. Read at NVIDIA's pages. Its rules for reaching tensor cores through cuBLAS are history: see §2.1.11 of the library's present documentation.
- D. Stosic and P. Micikevicius, ["Accelerating AI Training with NVIDIA TF32 Tensor Cores"](https://developer.nvidia.com/blog/accelerating-ai-training-with-tf32-tensor-cores/), NVIDIA, 2021. Read at NVIDIA's pages; its charts, which are images, were not.
- M. Andersch and others, ["NVIDIA Hopper Architecture In-Depth"](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/), NVIDIA, 2022. The passages on tensor cores and the tables of Exhibit 7.9, at NVIDIA's pages.
- A. Kerr, D. Merrill, J. Demouth and J. Tran, ["CUTLASS: Fast Linear Algebra in CUDA C++"](https://developer.nvidia.com/blog/cutlass-linear-algebra-cuda/), NVIDIA, 2017. In part.
- PyTorch, ["CUDA semantics"](https://docs.pytorch.org/docs/2.15/notes/cuda.html) (version 2.15), the section on TensorFloat-32, and the pages of `set_float32_matmul_precision` and `matmul`. Exhibit 7.10.
- CuPy, the documentation of `matmul` and of its environment variables, and the [source](https://github.com/cupy/cupy/blob/v14.2.0/cupy/_core/_routines_linalg.pyx) of its matrix product at version 14.2.0, from which, and not from the documentation, it is read that a product of two-dimensional arrays is one call of cuBLAS's `cublasGemmEx`.
- K. Goto and R. van de Geijn, ["Anatomy of High-Performance Matrix Multiplication"](https://www.cs.utexas.edu/~flame/pubs/GotoTOMS_revision.pdf), the authors' manuscript for *ACM Transactions on Mathematical Software*. Pages 1 to 12 of 25, in the PDF.
- ["Notes for Lecture 2 (part 1): Designing fast linear algebra kernels in the presence of memory hierarchies"](https://people.eecs.berkeley.edu/~demmel/cs267/lecture02.html), CS267, University of California at Berkeley, 18 January 1996. Read at the course's page, which carries no byline. Hong and Kung's theorem is cited as these notes cite it; their paper was not read.
- S. Williams, A. Waterman and D. Patterson, ["Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures"](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf), 2008. Sections 3, 5 and 7 and the appendix, in the PDF. It does not work the matrix multiplication.
- NVIDIA, *CUDA C++ Best Practices Guide*, Release 12.9, §12.2.3: the passages read for Chapter 5.

## Chapter 8. Attention as a Kernel

*Companion to Chapter Eight, both parts. Attention as the library computes it, and its bill; the softmax taken a tile at a time, proved exact in the form each kernel uses; the backward pass derived, with the identity that spares it a whole row of weights, and the recomputation that spares it the matrix; and four generations of one kernel, each set down as a change to the bill: the bytes in global memory, the traffic through shared memory, the order of events, and the units that are not tensor cores. A row of eight scores is traced through the recurrence, and a block through its producers and consumers.*

In quotations from the four papers their bracketed citation numbers and pointers to figures are omitted without mark, and `%` in an algorithm is written mod.

### 8.1 Part One — Attention, Billed

> **Definition 8.1 (Scaled dot-product attention).** "We compute the dot products of the query with all keys, divide each by $\sqrt{d_k}$, and apply a softmax function to obtain the weights on the values" (Vaswani and others, 2017, §3.2.1). For one head, with $Q$, $K$ and $V$ of $N$ rows (the tokens) and $d$ columns (the head dimension) and $\alpha = 1/\sqrt{d}$: the *scores* $S = \alpha\,QK^{\top}$, an $N \times N$ matrix; the *weights* $P$, the softmax of each row of $S$, $P_{ij} = e^{S_{ij}} / \sum_{k} e^{S_{ik}}$; and the output $O = PV$, $N \times d$. An element occupies $b$ bytes.

The authors expected the library to serve: dot-product attention "is much faster and more space-efficient in practice, since it can be implemented using highly optimized matrix multiplication code". The form in which it was so implemented, from a maker's own page:

> **Kernel — Box 8.1: the standard form, as PyTorch prints it**
> The last lines of the reference implementation in PyTorch's documentation of `scaled_dot_product_attention` (version 2.15), which says that the function is an "efficient implementation equivalent to the following".
>
> ```python
> attn_weight = query @ key.transpose(-2, -1) * scale_factor
> attn_weight += attn_bias
> attn_weight = torch.softmax(attn_weight, dim=-1)
> attn_weight = torch.dropout(attn_weight, dropout_p, train=True)
> return attn_weight @ value
> ```
>
> A product whose result is $N \times N$; a mask added, elementwise; a softmax; a dropout; a product. Each line is an operation of its own on an array in global memory.

The FlashAttention paper states the same as its Algorithm 0, in which HBM, high-bandwidth memory, is this volume's global memory: "1: Load $Q$, $K$ by blocks from HBM, compute $S = QK^{\top}$, write $S$ to HBM. 2: Read $S$ from HBM, compute $P = \mathrm{softmax}(S)$, write $P$ to HBM. 3: Load $P$ and $V$ by blocks from HBM, compute $O = PV$, write $O$ to HBM." And its successor: "As most of the operations are bounded by memory bandwidth, the large number of memory accesses translates to slow wall-clock time. Moreover, the required memory is $O(N^2)$ due to having to materialize $S$ and $P$. Moreover, one has to save $P \in \mathbb{R}^{N \times N}$ for the backward pass to compute the gradients" (FlashAttention-2, §2.2).

> **Proposition 8.2 (The standard bill).** By Algorithm 0 the $N \times N$ matrix crosses global memory four times ($S$ written and read, $P$ written and read) and each of $Q$, $K$, $V$, $O$ once: $Q_{\mathrm{bytes}} = b\,(4N^2 + 4Nd)$. The two products perform $W = 4N^2 d$ operations. Hence
>
> $$I \;=\; \frac{4N^2 d}{b\,(4N^2 + 4Nd)} \;=\; \frac{d}{b}\cdot\frac{1}{1 + d/N} ,$$
>
> which for $N \gg d$ is $d/b$: half the head dimension in half precision.

*Proof.* Each product is of an $N \times d$ by a $d \times N$ matrix or of an $N \times N$ by an $N \times d$: $N^2 d$ multiplications and as many additions each. The crossings are read from the three lines. ∎

| $N = 1024$, $d = 64$, half precision, one head | Bytes | Intensity |
| --- | --- | --- |
| the standard form, Algorithm 0 | 8,912,896 | 30.1 |
| with a mask and a dropout, each a kernel of its own | 17,301,504 | 15.5 |
| tiled, the loop order of 2023, 32 queries a tile | 8,652,800 | 31.0 |
| 64 queries a tile | 4,458,496 | 60.2 |
| 128 queries a tile | 2,361,344 | 113.7 |
| tiled, the loop order of 2022, 64 keys a tile | 6,819,840 | 39.4 |
| 128 keys a tile | 3,608,576 | 74.4 |

**Exhibit 8.1.** The forward pass, billed (lab 8c; $W = 4N^2 d = 268{,}435{,}456$ operations in every row; one $N \times N$ matrix is 2,097,152 bytes and one $N \times d$ matrix 131,072, a ratio of $N/d = 16$). The counts are this volume's, from the algorithms as their papers print them; the papers' own statements are Theorem 2 of FlashAttention, quoted below, and Exhibit 8.2. The H100's ridge point for half precision on the tensor cores is about 300 operations per byte, by this volume's halved reading (Exhibit 2.2).

> **Remark 8.3 (The seams).** No tiling inside a product mends this. The first product does $2N^2 d$ operations and must write its $N \times N$ result: taken alone its intensity is $2N^2 d / \bigl(b\,(N^2 + 2Nd)\bigr)$, which is below $2d/b$ however the library computes it, because its output is as large as its work divided by $2d$. The softmax between the products reads and writes $b$ bytes an element for a few operations: an intensity of order one. Each kernel may be at its own best, and the traffic is what passes between them. "This problem is exacerbated by other elementwise operations applied to the attention matrix, such as masking applied to $S$ or dropout applied to $P$" (FlashAttention, §2.2); each, as a kernel of its own, adds a reading and a writing of an $N \times N$ matrix. Figure 1 of that paper draws the time of the standard form in five segments, "Matmul", "Mask", "Softmax", "Dropout", "Matmul", without printing their values.

### 8.2 Part Two — The Softmax a Tile at a Time

The products can be tiled (Chapter 7). The obstacle is between them: "Softmax couples columns of K, so we decompose the large softmax with scaling" (FlashAttention, §3.1, citing among others Milakov and Gimelshein, whose online normalizer is Chapter 6's). Fix one query, with scores $s_1, \dots, s_N$ against the keys and the values $v_1, \dots, v_N \in \mathbb{R}^d$; its row of the output is $o = \sum_k e^{s_k} v_k \big/ \sum_k e^{s_k}$. Let the keys arrive in tiles $T_1, \dots, T_J$, any partition of $\{1, \dots, N\}$ taken in any order.

> **Definition 8.4 (What a query carries).** A *maximum* $m$, a *sum* $\ell$ and a *partial output* $\tilde{o} \in \mathbb{R}^d$, begun as $m_0 = -\infty$, $\ell_0 = 0$, $\tilde{o}_0 = 0$, and brought up to date at tile $T_j$ by
>
> $$m_j = \max\bigl(m_{j-1},\ \max_{k \in T_j} s_k\bigr), \qquad r_j = e^{m_{j-1} - m_j},$$
>
> $$\ell_j = r_j\,\ell_{j-1} + \sum_{k \in T_j} e^{s_k - m_j}, \qquad \tilde{o}_j = r_j\,\tilde{o}_{j-1} + \sum_{k \in T_j} e^{s_k - m_j}\, v_k ,$$
>
> with $r_1 = 0$. This is the recurrence as FlashAttention-4 prints it (§3.1.4): "The rescaling factor $e^{m_{j-1} - m_j}$ ensures numerical stability by renormalizing previous results when larger values are encountered."

> **Theorem 8.5 (The tiled softmax is exact).** After tile $T_j$, writing $U_j = T_1 \cup \dots \cup T_j$,
>
> $$m_j = \max_{k \in U_j} s_k, \qquad \ell_j = \sum_{k \in U_j} e^{s_k - m_j}, \qquad \tilde{o}_j = \sum_{k \in U_j} e^{s_k - m_j}\, v_k .$$
>
> Consequently $\tilde{o}_J / \ell_J = o$. Moreover no exponent in the recurrence is positive, $r_j \le 1$, and $\ell_j \ge 1$ for $j \ge 1$.

*Proof.* By induction on $j$; for $j = 1$ the sums over $U_0$ are empty and $r_1 = 0$. The claim for $m_j$ is immediate. For $k \in U_{j-1}$, $r_j\, e^{s_k - m_{j-1}} = e^{s_k - m_j}$, so $r_j \ell_{j-1}$ and $r_j \tilde{o}_{j-1}$ are the sums over $U_{j-1}$ taken against the new maximum, and the tile's own terms complete them. At the end the common factor $e^{-m_J}$ cancels from the quotient. Every exponent is $s_k - m_j$ with $k \in U_j$, or $m_{j-1} - m_j$: none is positive. The key that attains the maximum contributes $e^{0} = 1$ to $\ell_j$. ∎

> **Remark 8.6 (Three forms of one recurrence).** (a) *Normalized at every step* (FlashAttention, 2022, Algorithm 1, line 12): the kernel carries $o_j = \tilde{o}_j / \ell_j$, and its update, $o_j = \ell_j^{-1}\bigl(\ell_{j-1}\, r_j\, o_{j-1} + \sum_{k \in T_j} e^{s_k - m_j} v_k\bigr)$, is Definition 8.4 divided through. (b) *Normalized once* (FlashAttention-2 onward): "Only at the every end of the loop do we scale the final $\tilde{O}^{(\mathrm{last})}$ by $\mathrm{diag}(\ell^{(\mathrm{last})})^{-1}$ to get the right output" (§3.1; the spelling is the paper's). (c) The pair $(m, \ell)$ alone is Milakov and Gimelshein's operation on pairs (Chapter 6); what attention adds is the third quantity, scaled by the same factor. *A caution*: as printed, FlashAttention-2's Algorithm 1 (line 10) and FlashAttention-3's Algorithm 1 (line 21) carry the factor with an inverse, $\mathrm{diag}(e^{m^{(j-1)} - m^{(j)}})^{-1}$, which would multiply the carried output by a number at least one; the right-hand side that FlashAttention-2 itself states for its two-tile example, and FlashAttention-4's §3.1.4, agree with Definition 8.4. Lab 8c shows what the printed form gives.

> **Proposition 8.7 (Any reference will do).** Let $c_1, c_2, \dots$ be any real numbers, and replace $m_j$ by $c_j$ throughout Definition 8.4 (with $r_j = e^{c_{j-1} - c_j}$, $r_1 = 0$). Then $\ell_j = \sum_{k \in U_j} e^{s_k - c_j}$ and $\tilde{o}_j = \sum_{k \in U_j} e^{s_k - c_j} v_k$, and $\tilde{o}_J / \ell_J = o$ still. If $c_j \ge m_j - \tau$ for all $j$, every term is at most $e^{\tau}$.

*Proof.* The induction of Theorem 8.5 used of $m_j$ only that it is the same number in every term. ∎

The maximum is chosen for the reference so that nothing overflows, not because the answer needs it. FlashAttention-4 uses the latitude (§3.1.4): "Rescaling is only necessary when $m_j > m_{j-1}$" and "We can tolerate some 'slack' in the rescaling: only rescale when $m_j - m_{j-1} > \tau$, where $\tau$ is a threshold (typically set to $\log_2(256) = 8.0$, corresponding to a rescaling factor of 256.0)"; "When $m_j - m_{j-1} \le \tau$, we skip updating $m$ and continue using $m_{j-1}$." The $m$ of those lines is thus the carried reference, the $c$ of Proposition 8.7, and not the true maximum: it is moved up whenever the scores exceed it by more than $\tau$, and so never lags by more. The kernel works in powers of two. "In practice, to avoid warp divergence, we rescale when any of the threads in the warp needs rescaling."

> **Trace — Box 8.2: one row of eight scores, a tile at a time**
> The cast: one query; eight keys in two tiles of four, with scores $(1, 3, 2, 0 \mid 5, 4, 6, 2)$ and, for values, the numbers 1 to 8 ($d = 1$). The plain formula gives $o = 6.235175$, and the logsumexp of the row is $6.469284$. Computed by lab 8c.
>
> 1. *Begin.* $m = -\infty$, $\ell = 0$, $\tilde{o} = 0$.
> 1. *The first tile.* Its largest score is 3: $m = 3$. Nothing is carried yet, so nothing is rescaled. The four exponentials $e^{s_k - 3}$ sum to $\ell = 1.553002$; weighted by the values they sum to $\tilde{o} = 3.438122$. (So far $\tilde{o}/\ell = 2.213856$, the output for the first four keys alone: what the form of 2022 carries.)
> 1. *The second tile: the maximum.* Its largest score is 6, more than 3: the maximum rises.
> 1. *The rescaling.* $r = e^{3 - 6} = 0.049787$. Both carried quantities are multiplied by it.
> 1. *The contribution.* The four exponentials $e^{s_k - 6}$ are added: $\ell = 1.598850$, $\tilde{o} = 9.969108$, $m = 6$.
> 1. *The end.* $\tilde{o}/\ell = 6.235175$, and $m + \log \ell = 6.469284$.
> 1. *The same with slack* ($\tau = 8$, Proposition 8.7). The rise of 3 is not more than $\tau$: the reference stays at 3, nothing is rescaled, and the second tile's exponentials are of $s_k - 3$, the largest $e^{3} = 20.0855$. Then $\ell = 32.113756$ and $\tilde{o} = 200.234887$, each $e^{3}$ times the value above, and their quotient is $6.235175$ still.
> 1. *The same as misprinted.* With the factor inverted, the carried output is multiplied by $20.0855$ and not by $0.049787$: $\tilde{o} = 78.854458$, and $\tilde{o}/\ell = 49.319492$, which is larger than every value in the row and so not a weighted mean of them at all. Had the largest score stood in the first tile the factor would have been one either way, and the misprint harmless: a test whose maximum never rises does not catch it.

### 8.3 Part Three — The First Kernel

"We argue that a missing principle is making attention algorithms IO-aware—accounting for reads and writes between levels of GPU memory"; "Our main goal is to avoid reading and writing the attention matrix to and from HBM. This requires (i) computing the softmax reduction without access to the whole input (ii) not storing the large intermediate attention matrix for the backward pass" (FlashAttention, abstract and §1). The paper's two techniques are tiling, by the recurrence above, and recomputation (Part Four): "We apply two established techniques (tiling, recomputation) to overcome the technical challenge of computing exact attention in sub-quadratic HBM accesses." They are carried out by *kernel fusion*: "Tiling enables us to implement our algorithm in one CUDA kernel, loading input from HBM, performing all the computation steps (matrix multiply, softmax, optionally masking and dropout, matrix multiply), then write the result back to HBM."

**The procedure, as printed in 2022.** With on-chip memory of size $M$ the paper takes tiles of $B_c = \lceil M/(4d) \rceil$ keys and $B_r = \min(\lceil M/(4d) \rceil, d)$ queries, and loops *outside* over the tiles of $K$ and $V$ and *inside* over the tiles of $Q$: "Load $K_j$, $V_j$ from HBM to on-chip SRAM"; then for each tile of queries, "Load $Q_i$, $O_i$, $\ell_i$, $m_i$ from HBM to on-chip SRAM", compute on the chip, and write $O_i$, $\ell_i$, $m_i$ back to HBM. What each query carries therefore lives in global memory and is fetched and written at every step. (In these papers a *block* is a tile, never a thread block, and SRAM is shared memory.)

**What the paper proves.** "Theorem 1. Algorithm 1 returns $O = \mathrm{softmax}(QK^{\top})V$ with $O(N^2 d)$ FLOPs and requires $O(N)$ additional memory beyond inputs and output." Its proof of correctness is the induction of Theorem 8.5, over all rows at once and in the normalized form. "Theorem 2. Let $N$ be the sequence length, $d$ be the head dimension, and $M$ be size of SRAM with $d \le M \le Nd$. Standard attention (Algorithm 0) requires $\Theta(Nd + N^2)$ HBM accesses, while FlashAttention (Algorithm 1) requires $\Theta(N^2 d^2 M^{-1})$ HBM accesses." The more that is held close, the less is fetched: Chapter 7's rule, with $M$ in the place of the tile.

| Forward and backward together | Standard | FlashAttention |
| --- | --- | --- |
| GFLOPs | 66.6 | 75.2 |
| HBM R/W (GB) | 40.3 | 4.4 |
| Runtime (ms) | 41.7 | 7.3 |

**Exhibit 8.2.** The paper's own measured row (FlashAttention, Figure 2, left): "Forward + backward runtime of standard attention and FlashAttention for GPT-2 medium (seq. length 1024, head dim. 64, 16 heads, batch size 64) on A100 GPU. HBM access is the primary factor affecting runtime." More operations, by this volume's division $1/9.2$ of the traffic and $1/5.7$ of the time. The paper does not say how the first two rows were obtained.

> **Remark 8.8 (Which gain is whose).** The paper has several speed-ups for several arrangements: "up to 7.6x on GPT-2" (Figure 1, arrangement not stated); Exhibit 8.2; "up to 3$\times$ faster than the PyTorch implementation" in its benchmark by sequence length. And tiling and fusion can be told apart: "We generally see 2-4$\times$ speedup, and we see more speedup when using dropout and masking due to kernel fusion" (Appendix E.5). In its benchmark tables (one A100, 8 heads of 64, batch 16, half precision; read in small type) forward and backward together at $N = 1024$ take 3.67 ms against 2.29 with neither mask nor dropout, and 8.29 against 2.55 with both. The kernel was not written from nothing: "Our implementation uses Apex's FMHA code […] as a starting point", a fused attention kernel of NVIDIA's. Nor does the paper claim the two techniques: "both FlashAttention and Rabe and Staats operate on blocks of the attention matrix using the well-established technique of tiling (or softmax scaling). To reduce the memory footprint, both methods avoid storing the large attention matrix in the forward pass and recompute it in the backward pass" (Appendix B.5; Rabe and Staats was not read for this volume). What it claims is the purpose and three particulars: it "focuses on reducing memory accesses" where the earlier work "focuses on the reducing the total memory footprint" and "is around the same speed or slightly slower than standard attention"; it "incrementally updates the output […] after processing each block, so only one copy of the output is needed"; and it "simplifies the backward pass analytically".

> **Proposition 8.9 (The tiled bill, by this volume's count).** In the loop order of 2023 (outside over tiles of $B_r$ queries, what is carried kept on the chip), a forward pass reads $Q$ once and $K$ and $V$ once for every tile of queries, and writes $O$ and one number a row: $b\,\bigl(Nd + 2Nd\,(N/B_r) + Nd + N\bigr)$ bytes. For long sequences that is $2bN^2 d / B_r$, and $I \to 2B_r / b$: the number of queries in a tile, in half precision. In the loop order of 2022 (outside over tiles of $B_c$ keys, what is carried kept in global memory) it is $b\,\bigl(2Nd + (N/B_c)(3Nd + 4N) + Nd + 2N\bigr)$, the last two terms being what is carried, set in global memory before the loops.

By this count (Exhibit 8.1) the bytes fall by a factor of at most four at these tiles, not nine; at a tile of 32 queries and a head dimension of 64 they do not fall at all, the ratio being $2B_r/d$; and an intensity near $B_r$ is still short of 300. Three things stand between the count and the measurements, of which the papers state the first two. The nine-fold figure of Exhibit 8.2 is forward and backward together, with mask and dropout, by a method not stated. The re-reading of $K$ and $V$, which for one head are small, need not be paid at global memory's price: FlashAttention-2 sets the question aside ("As the L2 cache is not directly controllable by the programmer, we focus on the HBM and SRAM"), and FlashAttention-4 schedules for the cache ("mainloop KV loads won't hit in L2 cache"; "can thrash the L2 cache if they exceed its capacity"); that the re-reads are in practice served by the L2 cache is this volume's inference, as in Chapter 7, and no paper counts it. And the standard form's cost was never only bytes per operation in the aggregate: it was whole kernels that are memory bound and multiply nothing (Remark 8.3).

> **Kernel — Box 8.3: a tiled attention, forward**
> The kernel of lab 8a, its comments abridged. One thread block to a tile of `BR` queries, one thread to a query, in the loop order of 2023; launched over a grid of $N/\mathtt{BR}$ blocks of `BR` threads, $N$ a multiple of both tiles. It is a teaching kernel: its products are scalar loops, and a thread keeps its partial output in a local array of `D` numbers.
>
> ```cuda
> #ifndef D
> #define D 16
> #endif
> #ifndef BR
> #define BR 32
> #endif
> #ifndef BC
> #define BC 32
> #endif
> // One thread block computes BR rows of the output; one thread a row.
> // Launch: grid (n / BR), block (BR). n a multiple of BR and of BC.
> extern "C" __global__
> void attention_tiled(const float* q, const float* k, const float* v,
>                      float* o, float* lse, int n, float scale)
> {
>     __shared__ float qs[BR][D];
>     __shared__ float ks[BC][D];
>     __shared__ float vs[BC][D];
>     int t = threadIdx.x;
>     int row0 = blockIdx.x * BR;
>     for (int i = t; i < BR * D; i += BR)
>         qs[i / D][i % D] = q[row0 * D + i];
>     float m = -3.402823466e+38f, l = 0.0f;
>     float acc[D];
>     for (int c = 0; c < D; ++c) acc[c] = 0.0f;
>     __syncthreads();                                // the tile of Q is whole
>     for (int j0 = 0; j0 < n; j0 += BC) {
>         for (int i = t; i < BC * D; i += BR) {
>             ks[i / D][i % D] = k[j0 * D + i];
>             vs[i / D][i % D] = v[j0 * D + i];
>         }
>         __syncthreads();
>         float s[BC];
>         float mt = m;
>         for (int j = 0; j < BC; ++j) {
>             float dot = 0.0f;
>             for (int c = 0; c < D; ++c) dot += qs[t][c] * ks[j][c];
>             s[j] = dot * scale;
>             mt = fmaxf(mt, s[j]);
>         }
>         float r = expf(m - mt);          // the rescaling factor, at most one
>         l *= r;
>         for (int c = 0; c < D; ++c) acc[c] *= r;
>         for (int j = 0; j < BC; ++j) {
>             float p = expf(s[j] - mt);
>             l += p;
>             for (int c = 0; c < D; ++c) acc[c] += p * vs[j][c];
>         }
>         m = mt;
>         __syncthreads();
>     }
>     for (int c = 0; c < D; ++c) o[(row0 + t) * D + c] = acc[c] / l;
>     lse[row0 + t] = m + logf(l);
> }
> ```
>
> The running maximum begins at the most negative finite number, so that the first factor is $e^{-\infty} = 0$ applied to zeros. The three barriers are those of Chapter 7: the tile of queries whole; each tile of keys and values whole; every thread done with a tile before the next is loaded. It writes the output and the logsumexp, once.

**Exhibit 8.3.** *Awaiting the device run.* Lab 8a computes one head's forward pass two ways: by the library called twice with a softmax kernel between, the two $N \times N$ arrays held in global memory; and by the kernel of Box 8.3. It asserts that both agree with the host; that a row whose largest score is large enough to overflow an unguarded exponential is computed rightly, whether that score arrives in the last tile or in the first (a kernel that took each tile's own maximum would survive the one and not the other); and that a change made to the values on the device changes both outputs as the host predicts. It reports what each form holds in global memory, which is the ordering the chapter derives; says plainly that at its own tile of 32 queries and head dimension of 64 the kernel of Box 8.3 asks global memory for as many bytes as the standard form (Exhibit 8.1), so that what it shows is what is held and not what is fetched; and reports the time of each *without* an expectation: the standard form's two products are the library's, on its best kernels, and Box 8.3 is a teaching kernel of scalar loops with one thread to a row, where the papers' kernel is built on the tensor cores. Its bill, moreover, does not count the thread's own arrays: if the compiler keeps them in local memory and not in registers, every access to them is a journey (Chapter 5), and the lab reports what the device will say of where they went.

### 8.4 Part Four — The Step Backwards

Let $\varphi$ be a scalar loss and write $G = \partial\varphi/\partial O$, and $dX$ for $\partial\varphi/\partial X$.

> **Lemma 8.10 (The softmax, backwards).** If $p = \mathrm{softmax}(s)$ then $\partial p_j / \partial s_k = p_j(\delta_{jk} - p_k)$, so that a gradient $dp$ with respect to $p$ gives $ds_k = p_k\bigl(dp_k - \sum_j p_j\, dp_j\bigr)$.

> **Proposition 8.11 (The backward pass of attention).** With $S = \alpha\,QK^{\top}$, $P$ the row-wise softmax of $S$, and $O = PV$:
>
> $$dV = P^{\top} G, \qquad dP = G\,V^{\top}, \qquad dS_{ij} = P_{ij}\,(dP_{ij} - D_i), \qquad dQ = \alpha\, dS\, K, \qquad dK = \alpha\, dS^{\top} Q ,$$
>
> where $D_i = \sum_j P_{ij}\, dP_{ij} = g_i \cdot o_i$, the dot product of row $i$ of $G$ with row $i$ of $O$.

*Proof.* $O = PV$ is linear in each factor, whence $dV$ and $dP$. Lemma 8.10, row by row, gives $dS$ with $D_i = \sum_j P_{ij}\, dP_{ij}$; and $dP_{ij} = g_i \cdot v_j$, so $D_i = g_i \cdot \sum_j P_{ij} v_j = g_i \cdot o_i$. $S$ is linear in $Q$ and in $K$, whence the last two. ∎

The identity for $D_i$ is what makes a tiled backward pass possible: "we use Eq. (4) to compute $D_i = P_{i:}^{\top} dP_{i:}$ without reducing over $P_{i:}$ and $dP_{i:}$ of size $N$ (they might not fit into SRAM). Instead we can rewrite $D_i = do_i^{\top} o_i$ and compute the dot product between vectors of size $d$" (FlashAttention, Appendix B.4).

**Recomputation.** The standard backward pass (the paper's Algorithm 3) requires $P$ in global memory, kept from the forward pass, and writes two more $N \times N$ matrices, $dP$ and $dS$. "However, by storing the output $O$ and the softmax normalization statistics $(m, \ell)$, we can recompute the attention matrix $S$ and $P$ easily in the backward pass from blocks of $Q$, $K$, $V$ in SRAM. This can be seen as a form of selective gradient checkpointing. While gradient checkpointing has been suggested to reduce the maximum amount of memory required, all implementations (that we know off) have to trade speed for memory. In contrast, even with more FLOPs, our recomputation speeds up the backward pass due to reduced HBM accesses" (§3.1; the spelling is the paper's). From FlashAttention-2 on one number a row is kept, the *logsumexp* $L_i = m_i + \log \ell_i$, and a tile of weights is recomputed with one exponential an element and no running maximum: $P_{ij} = \exp(S_{ij} - L_i)$.

| One head | Standard | Tiled, recomputing |
| --- | --- | --- |
| kept from forward to backward | $P$: $N^2$ numbers | $L$: $N$ numbers (2022: $m$ and $\ell$) |
| $N \times N$ matrices written or read backward | $P$ read twice; $dP$ written, read; $dS$ written, read twice | none |
| products | 4 | 5: the scores again |
| operations, by the later papers' formula | $8N^2 d$ | $2.5 \times 4N^2 d$ |

**Exhibit 8.4.** The backward pass, two ways. The crossings are this volume's count of FlashAttention's Algorithm 3 (lab 8c). The formula: "To get the FLOPs of the backward pass, we multiply the forward pass FLOPs by 2.5 (since there are 2 matmuls in the forward pass and 5 matmuls in the backward pass, due to recomputation)" (FlashAttention-2, §4.1).

| Milliseconds, at sequence length | 128 | 256 | 512 |
| --- | --- | --- | --- |
| forward: FMHA, FlashAttention | 0.10, 0.08 | 0.29, 0.22 | 1.14, 0.81 |
| backward: FMHA, FlashAttention | 0.17, 0.20 | 0.52, 0.53 | 1.81, 2.00 |
| both: FMHA, FlashAttention | 0.27, 0.28 | 0.81, 0.75 | 2.95, 2.81 |

**Exhibit 8.5.** What recomputing costs, against a fused kernel that keeps the matrix (FlashAttention, Table 7: "an A100-SXM4-40GB GPU", "with masking and dropout", "Batch size 64, 16 heads, head dimension 64"). "Generally FlashAttention is slightly faster than FMHA in the forward pass and slightly slower than FMHA in the backward pass. This is because we do not store the attention matrix in the forward pass and recompute it in the backward pass." What is bought is memory: "FlashAttention is up to 20$\times$ more memory efficient than exact attention baselines".

> **Kernel — Box 8.4: a tiled attention, backward**
> The kernel of lab 8b, its comments abridged. One thread block to a tile of `BC` keys, one thread to a key; launched over a grid of $N/\mathtt{BC}$ blocks of `BC` threads, after a small kernel has formed $D_i = g_i \cdot o_i$ for every row and with `dq` set to zero.
>
> ```cuda
> #ifndef D
> #define D 16
> #endif
> #ifndef BR
> #define BR 32
> #endif
> #ifndef BC
> #define BC 32
> #endif
>
> // One thread block owns BC keys (columns of the attention matrix); one
> // thread a key. It streams over the rows in tiles of BR, recomputes
> // P from the stored logsumexp, keeps dK and dV for its keys on chip,
> // and adds its share of dQ to global memory atomically.
> // Launch: grid (n / BC), block (BC). dq must be zero beforehand.
> extern "C" __global__
> void attention_backward(const float* q, const float* k, const float* v,
>                         const float* dout, const float* lse, const float* dvec,
>                         float* dq, float* dk, float* dv, int n, float scale)
> {
>     __shared__ float ks[BC][D];
>     __shared__ float vs[BC][D];
>     __shared__ float qs[BR][D];
>     __shared__ float gs[BR][D];
>     __shared__ float ls[BR];
>     __shared__ float ds[BR];
>     int t = threadIdx.x;
>     int col0 = blockIdx.x * BC;
>     for (int i = t; i < BC * D; i += BC) {
>         ks[i / D][i % D] = k[col0 * D + i];
>         vs[i / D][i % D] = v[col0 * D + i];
>     }
>     float gk[D], gv[D];
>     for (int c = 0; c < D; ++c) { gk[c] = 0.0f; gv[c] = 0.0f; }
>     __syncthreads();
>     for (int i0 = 0; i0 < n; i0 += BR) {
>         for (int i = t; i < BR * D; i += BC) {
>             qs[i / D][i % D] = q[i0 * D + i];
>             gs[i / D][i % D] = dout[i0 * D + i];
>         }
>         for (int i = t; i < BR; i += BC) {
>             ls[i] = lse[i0 + i];
>             ds[i] = dvec[i0 + i];
>         }
>         __syncthreads();
>         for (int i = 0; i < BR; ++i) {
>             float sdot = 0.0f, pdot = 0.0f;
>             for (int c = 0; c < D; ++c) {
>                 sdot += qs[i][c] * ks[t][c];
>                 pdot += gs[i][c] * vs[t][c];
>             }
>             float p = expf(sdot * scale - ls[i]);
>             float g = p * (pdot - ds[i]);             // dS
>             for (int c = 0; c < D; ++c) {
>                 gv[c] += p * gs[i][c];
>                 gk[c] += scale * g * qs[i][c];
>                 atomicAdd(&dq[(i0 + i) * D + c], scale * g * ks[t][c]);
>             }
>         }
>         __syncthreads();
>     }
>     for (int c = 0; c < D; ++c) {
>         dk[(col0 + t) * D + c] = gk[c];
>         dv[(col0 + t) * D + c] = gv[c];
>     }
> }
> ```
>
> The weights are recomputed, one exponential each, from the stored logsumexp. A thread sums the gradients of its own key and its value in a fixed order and writes them once; into the gradient of the queries every thread of every block adds atomically, in whatever order the additions fall. A production kernel reduces within the block first and adds once a block; this one does not.

**Exhibit 8.6.** *Awaiting the device run.* Lab 8b runs the forward kernel of Box 8.3, keeping $O$ and the logsumexp, and then the backward kernel of Box 8.4. It asserts that the three gradients agree with the host's; checks the host's formulas themselves, in double precision, against finite differences; and asserts that the gradients of the keys and of the values, each summed by one thread in a fixed order, are the same bits in every one of ten runs. Of the gradient of the queries, summed by atomic additions, it expects that the ten runs do not all agree in their last bits, and will report it as a finding, which proves nothing, if they do. It also prints what its kernel asks of global memory, and that is *more* than the standard pass: at its own size ($N = 1024$, $d = 32$, single precision) 277,610,496 bytes against 30,408,704, by the lab's count, because Box 8.4 adds to the queries' gradient once for every row, key and column, each addition a read and a write. Reducing within the block and adding once a block would make it 17,563,648. What the kernel shows is what is kept and that recomputing is right, not a saving of traffic.

### 8.5 Part Five — The Second Kernel

FlashAttention-2 (T. Dao, 2023) begins from a measure: "the forward pass only reaches 30-50% of the theoretical maximum FLOPs/s of the device, while the backward pass is even more challenging, reaching only 25-35% of maximum throughput on A100 GPU. In contrast, optimized GEMM can reach up to 80-90% of the theoretical maximum device throughput. Through careful profiling, we observe that FlashAttention still has suboptimal work partitioning between different thread blocks and warps on the GPU, causing either low-occupancy or unnecessary shared memory reads/writes" (§1).

**Fewer operations that are not multiplication.** "As an example, the A100 GPU has a max theoretical throughput of 312 TFLOPs/s of FP16/BF16 matmul, but only 19.5 TFLOPs/s of non-matmul FP32. Another way to think about this is that each non-matmul FLOP is 16$\times$ more expensive than a matmul FLOP" (§3.1; the figures are the author's statement, and agree with NVIDIA's table in Exhibit 7.9). Hence form (b) of Remark 8.6, and one stored number a row.

**The loops turned round.** Outside over tiles of $Q$, inside over tiles of $K$ and $V$; what a tile of queries carries is initialized on the chip, stays there, and is written once. The tiles of queries are then independent: "the outer loop (over sequence length) is embarrassingly parallel, and we schedule them on different thread blocks that do not need to communicate with each other". The first kernel had used "1 thread block to process one attention head", which fills a device only when heads and sequences are many. "These ideas of swapping the order of the loop […] as well as parallelizing over the sequence length dimension were first suggested and implemented by Phil Tillet in the Triton implementation."

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
% (a) 2022: K split across warps
\node[lbl,anchor=west] at (0,34) {(a) FlashAttention: the keys divided};
\draw (0,8) rectangle (12,28); \node[lbl] at (6,18) {$Q$};
\node[lbl] at (6,4) {all warps};
\foreach \i in {0,1,2,3} { \draw (18+\i*8,8) rectangle (26+\i*8,28); }
\foreach \i/\w in {0/1,1/2,2/3,3/4} { \node[lbl] at (22+\i*8,18) {\w}; }
\node[lbl] at (34,4) {$K^{\top}$ and $V$, a warp each};
% (b) 2023: Q split across warps
\node[lbl,anchor=west] at (70,34) {(b) FlashAttention-2: the queries divided};
\foreach \i in {0,1,2,3} { \draw (70,8+\i*5) rectangle (82,13+\i*5); }
\foreach \i/\w in {0/4,1/3,2/2,3/1} { \node[lbl] at (76,10.5+\i*5) {\w}; }
\node[lbl] at (76,4) {$Q$, a warp each};
\draw (88,8) rectangle (120,28); \node[lbl] at (104,18) {$K^{\top}$ and $V$};
\node[lbl] at (104,4) {all warps};
\end{tikzpicture}
```

**Exhibit 8.7.** How a block's four warps share a tile (after FlashAttention-2, Figure 3). In (a) every row of the output is a sum to which all four warps contribute: "all warps need to write their intermediate results out to shared memory, synchronize, then add up the intermediate results". In (b) each row belongs to one warp: "There is no need for communication between warps."

**A caution on a name.** The paper calls (a) "the 'split-K' scheme". That is a division among *warps*, and of the tile of keys. Chapter 7's split K is CUTLASS's division of a long sum among *thread blocks*; CUTLASS's name for a division among warps is sliced K.

**The backward pass** is divided the other way, one thread block to a tile of keys, and the gradient of the queries is then common to all: "We thus parallelize over the sequence length dimension as well, and schedule 1 thread block for each column block of the backward pass. We use atomic adds to communicate between different thread blocks to update $dQ$" (§3.2). An atomic sum is not a deterministic one (Chapter 6); the package's `deterministic` option is described as "slightly slower and uses more memory. The forward pass is always deterministic."

**The measure.** "FlashAttention-2 reaches up to 230 TFLOPs/s, 73% of the theoretical maximum TFLOPs/s on A100 GPUs" (§4), forward, "on an A100 80GB SXM4 GPU", the operations counted as "$4 \cdot \mathrm{seqlen}^2 \cdot$ head dimension $\cdot$ number of heads" and divided by the author's 312; backward, "up to 63%". It is the author's measure, of the multiplications alone, at its best case. With it Chapter 2's debt is paid: by Proposition 8.2 the standard form stood at a tenth of the ridge point.

### 8.6 Part Six — A Device with Specialists

The third paper begins where the second stopped: "However, it has yet to take advantage of new capabilities present in recent hardware, with FlashAttention-2 achieving only 35% utilization on the H100 GPU" (FlashAttention-3, abstract). "More fundamentally, FlashAttention-2's algorithm adheres to a simplified synchronous model and makes no explicit use of asynchrony and low-precision in its design. Asynchrony is a result of hardware specialization to accelerate the most important operations in a ML workload: specific hardware units performing matrix multiplication (Tensor Cores) or memory loading (Tensor Memory Accelerator – TMA), separate from the rest of the CUDA cores performing logic, integer, and floating point computation" (§1). "For async memory copy between GMEM and SMEM, Hopper has the Tensor Memory Accelerator (TMA) as a dedicated hardware unit. Furthermore, unlike prior architectures such as Ampere, the Tensor Core of Hopper, exposed via the warpgroup-wide WGMMA instruction, is also asynchronous and can source its inputs directly from shared memory" (§2.2); a *warpgroup* is "4 contiguous warps", and CTA, "cooperative thread array", is the thread block.

### 8.7 Part Seven — Warp Specialization

> **Definition 8.12 (Warp specialization).** From FlashAttention-3, §2.2, which cites work of 2011 that was not read for this volume: "Hardware support for asynchrony allows for warp-specialized kernels, where the warps of a CTA are divided into producer or consumer roles that only ever issue either data movement or computation". CUTLASS's account, read for Chapter 7: "A thread block is partitioned into two sets of warps, producer warp group and consumer warp group."

> **Trace — Box 8.5: one block, its producers and its consumers**
> After FlashAttention-3, Algorithm 1 ("forward pass without intra-consumer overlapping – CTA view"). The cast: one thread block, owning a tile $Q_i$ of queries; its producer warpgroup and its consumers; in shared memory a ring of $s$ buffers, each a *stage* holding one tile of keys and one of values, with a barrier to each stage by which one party signals the other.
>
> 1. *Producers.* "Deallocate predetermined number of registers." "Issue load $Q_i$ from HBM to shared memory."
> 1. *Producers, for each tile $j$.* "Wait for the $(j \bmod s)$th stage of the buffer to be consumed. Issue loads of $K_j$, $V_j$ from HBM to shared memory at the $(j \bmod s)$th stage of the buffer. Upon completion, commit to notify consumers." For the first $s$ tiles there is nothing to wait for: "issuing TMA loads does not stall on the completion of other loads due to asynchrony".
> 1. *Consumers.* "Reallocate predetermined number of registers as function of number of consumer warps." Initialize what the queries carry, on the chip. "Wait for $Q_i$ to be loaded in shared memory."
> 1. *Consumers, for each tile $j$.* "Wait for $K_j$ to be loaded in shared memory." The first product, $Q_i K_j^{\top}$, both operands read from shared memory by the tensor cores.
> 1. The maximum, the factor, the exponentials and the sum, in registers.
> 1. "Wait for $V_j$ to be loaded in shared memory." The second product, the weights from registers and the values from shared memory, added to the carried output.
> 1. "Release the $(j \bmod s)$th stage of the buffer for the producer."
> 1. *Consumers, at the end.* Divide by the sum, form the logsumexp, and write both to global memory.
>
> The producers issue only loads and the consumers only arithmetic. Registers pass from the one to the other: "those warps doing MMAs can obtain a larger share of RMEM than those just issuing TMA (for which only a single thread is needed)".

### 8.8 Part Eight — The Exponential

"As an example, the H100 SXM5 GPU has 989 TFLOPS of FP16 matmul but only 3.9 TFLOPS of special functions such as exponential (necessary for softmax). For the attention forward pass in FP16 with head dimension 128, there are 512x more matmul FLOPS compared to exponential operations, but the exponential has 256x lower throughput, so exponential can take 50% of the cycle compared to matmul" (§3.1). Both rates are the authors': 989 at a clock they fixed at 1830 MHz (it is very nearly half of NVIDIA's printed 1,979, which is this volume's reading too), and 3.9 from "16 operations of special functions […] per streaming multiprocessor (SM) per clock cycle", which they attribute to NVIDIA's programming guide.

> **Proposition 8.13 (The exponential's share).** Let the tensor cores of a multiprocessor perform $T$ operations in a clock cycle and its exponential unit $E$ exponentials. A forward pass at head dimension $d$ performs $4d$ operations of multiplication for each exponential, so that the exponentials take $T/(4dE)$ of the time of the multiplications.

| The authors' rates, a clock a multiprocessor | $T/E$ | $d = 64$ | $128$ | $256$ |
| --- | --- | --- | --- | --- |
| Hopper: $T = 4096$ (the fourth paper's figure; the third's own give 4,094), $E = 16$ | 256 | 1.00 | 0.50 | 0.25 |
| Blackwell, by FlashAttention-4: $T = 8192$, $E = 16$ | 512 | 2.00 | 1.00 | 0.50 |

**Exhibit 8.8.** The time of the exponentials as a fraction of the time of the multiplications, by Proposition 8.13 (lab 8d, from the rates the third and fourth papers state). On the A100 the second paper's ratio of sixteen is of the tensor cores to ordinary single-precision arithmetic, a different comparison, and is not a member of this series.

**Two overlaps.** The first is between warpgroups. "Since the exponential is performed by a separate hardware unit (the multi-function unit), ideally we'd want the exponential calculation to be scheduled when the Tensor Cores are performing the matmul. To do so, we use synchronization barriers (bar.sync instructions) to force the GEMMs (GEMM1 – $PV$ of one iteration, and GEMM0 – $QK^{\top}$ of the next iteration) of warpgroup 1 to be scheduled before the GEMMs of warpgroup 2. As a result, the softmax of warpgroup 1 will be scheduled while warpgroup 2 is performing its GEMMs. Then the roles swap, with warpgroup 2 doing softmax while warpgroup 1 doing GEMMs (hence, 'pingpong' scheduling). […] Though in practice the pingpong scheduling is not as clean as depicted in the figure, we generally find this to improve performance (e.g., from 570 TFLOPS to 620-640 TFLOPS for FP16 forward with head dimension 128 and sequence length 8192)" (§3.1).

*Exhibit — diagram, given as its TikZ source (the caption follows):*

```latex
\begin{tikzpicture}[x=1mm,y=1mm]
\node[lbl,anchor=east] at (-2,14) {warpgroup 1};
\node[lbl,anchor=east] at (-2,4) {warpgroup 2};
\draw[lane] (0,14) -- (120,14);
\draw[lane] (0,4) -- (120,4);
\foreach \x in {0,48} {
  \node[act,minimum width=11mm,anchor=west] at (\x,14) {G0};
  \node[wait,minimum width=23mm,anchor=west] at (\x+12,14) {softmax};
  \node[act,minimum width=11mm,anchor=west] at (\x+36,14) {G1};
}
\foreach \x in {24,72} {
  \node[act,minimum width=11mm,anchor=west] at (\x,4) {G0};
  \node[wait,minimum width=23mm,anchor=west] at (\x+12,4) {softmax};
  \node[act,minimum width=11mm,anchor=west] at (\x+36,4) {G1};
}
\node[act,minimum width=11mm,anchor=west] at (12,4) {G1};
\node[act,minimum width=11mm,anchor=west] at (96,14) {G0};
\draw[flow] (0,-3) -- (120,-3);
\node[lbl,anchor=west] at (104,-6) {time};
\end{tikzpicture}
```

**Exhibit 8.9.** Two consumer warpgroups out of step (a schematic after FlashAttention-3, Figure 1; drawn with the softmax as long as the two products, which is the fourth paper's case; at the third paper's rates for a head dimension of 128 it is half as long, and the dashed boxes would have room to spare). Shaded: a warpgroup's products on the tensor cores, G0 the scores and G1 the output. Dashed: its softmax, on the other units. Each warpgroup's products fall under the other's softmax. Lab 8d has a toy model of the arrangement, whose ceiling at the third paper's ratio is a factor of 1.5; the paper's own measurement of the scheduling, 570 to 620–640 TFLOPS, is a factor of 1.09 to 1.12.

The second overlap is within one warpgroup: the first product of the next tile is issued before this tile's softmax is done (the paper's Algorithm 2). Its price is the chain of Chapter 7: "Specifically, an extra $S_{\mathrm{next}}$ must be kept in registers, leading to extra register usage of size $B_r \times B_c \times$ sizeof(float) per threadblock. This increased register demand may conflict with using larger block sizes". A third stage was tried: "This algorithm behaves worse than the 2-stage pipelining algorithm"; "SASS code shows that only the first WGMMA is overlapped with softmax, while the second WGMMA is not. It's not clear why the compiler chooses to reorder instructions in this way" (Appendix B.3).

**The measures.** Ablation (Table 2; "non-causal FP16", batch 4, sequence 8448, 16 heads of 128, an "H100 80GB SXM5"): 661 TFLOPs/s; without the overlap of softmax and products, 582; without warp specialization, 570. "FlashAttention-3 reaches up to 740 TFLOPs/s, 75% of the theoretical maximum TFLOPs/s on H100 GPUs", which is of the authors' 989; "around 1.5-2.0$\times$ faster than FlashAttention-2 in the forward pass and 1.5-1.75$\times$ faster in the backward pass"; and "For medium and long sequences (1k and above), FlashAttention-3 even surpasses the speed of a vendor's library (cuDNN – closed source) that has been optimized for H100 GPUs". The backward pass has a third role, "a dQ writer, since we need to accumulate the value of dQ produced by each thread block to the global value of dQ. This dQ accumulation introduces memory contention (many thread blocks writing to the same location) so having a separate warp to handle this (along with asynchrony) will avoid blocking the rest of the warps". The eight-bit format ("the WGMMA instruction can target the FP8 Tensor Cores on Hopper to deliver 2x the throughput per SM when compared to FP16 or BF16") is used in the forward pass alone, with two techniques for its error that are Chapter 11's matter.

### 8.9 Part Nine — Asymmetric Scaling

> **Definition 8.14 (Asymmetric hardware scaling).** "However, this evolution is asymmetric: while matrix multiplication units scale aggressively, other functional units such as memory bandwidth and specialized compute units scale more slowly, creating increasingly unbalanced hardware pipelines that demand careful algorithmic co-design" (FlashAttention-4, §1). And from its §2.2: "This imbalance shifts the performance bottleneck away from matrix multiplication toward shared memory traffic and non-matmul operations like softmax".

The paper's feeds and speeds are its authors', from documents of NVIDIA's that were not read for this volume and from others' measurements: tensor cores at "8192 ops / clock / SM, doubled from 4096 ops / clock / SM of Hopper"; the exponential unit at "16 ops / clock / SM, the same as Hopper"; shared memory read at "128 bytes / clock / SM, the same as Hopper, as measured by microbenchmarking" (a study of Hopper). On them it draws what it calls a roofline, which is of the units within a multiprocessor, in clock cycles a tile, and not Chapter 2's of global memory: "We note that this is a simplified analysis that does not consider all resources in the GPU (e.g., floating point math, register bandwidth, L2 bandwidth). Nevertheless, it can identify bottlenecks."

| Clock cycles for one tile | Forward | Backward |
| --- | --- | --- |
| tensor cores | 1,024 | 2,560 |
| shared memory | 768 | 3,328 |
| exponential unit | 1,024 | 1,024 |

**Exhibit 8.10.** FlashAttention-4's analysis by unit, for a tile of 128 queries by 128 keys at head dimension 128 (its Tables 1 and 3, reproduced from its formulas by lab 8d). Forward: "the resources are well-balanced". Backward: "Shared memory traffic is the bottleneck, exceeding MMA compute time by approximately 30%".

**Forward.** Four changes. *Tensor memory*: "Blackwell introduces a new memory level called tensor memory (TMEM), a 256 KB on-chip memory per SM specifically designed for storing intermediate results of tensor core operations. […] This alleviates the extreme register pressure that plagued Hopper kernels and enables larger tile sizes." *More roles*: "two softmax warpgroups, one correction warpgroup, and one warpgroup to drive tensor cores and TMA units"; a thread of a softmax warpgroup processes "an entire row", and the correction warpgroup takes the rescaling "out of the critical path". *The exponential shared*: "we implement a software emulation of $2^x$ using floating-point FMA units, which can operate in parallel with MUFU", by $2^x = 2^{\lfloor x \rfloor}\, 2^{x - \lfloor x \rfloor}$ and a polynomial for the second factor, applied "to only a subset of the entries in each softmax row (10–25%)", since "Using emulation for all exponential evaluations would increase register pressure and could cause spills that negate the throughput benefit"; "after rounding to BF16, the errors become nearly indistinguishable". *Rescaling skipped*: Proposition 8.7.

**Backward.** "Even with improved pipelining and with two of the ten GEMM operands resident in tensor memory, shared memory bandwidth still dominates the backward pass." The remedy is a mode in which two thread blocks act as one tile: "each CTA loads and stages half of operand B and keeps only its own accumulator slice". And: "A complementary benefit of this dQ decomposition is that it halves the number of global atomic reductions. Atomic updates introduce nondeterminism and are expensive as they occur in every iteration of the inner loop." A deterministic mode serializes them under a lock, "getting up to 75% the speed of the nondeterministic backward pass of the 1-CTA backward pass".

**The measure, and the vendor.** "FlashAttention-4 reaches up to 1613 TFLOPs/s, approximately 71% of the theoretical maximum TFLOPs/s on B200 GPUs"; "up to 1.3$\times$ faster than cuDNN 9.13". And the caption of its Figure 4: "Since the initial release of our implementation, newer versions of cuDNN have incorporated many of the techniques described in this paper, yielding similar performance to FA4." The kernel is written "entirely in CuTe-DSL, embedded in Python, without any component in CUDA C++", compiling in 2.5 and 1.4 seconds, forward and backward, where the third kernel took 55 and 45 (its Table 4); the first paper had listed as a limitation that its approach "requires writing a new CUDA kernel for each new attention implementation". Chapter 12 returns to that.

### 8.10 Part Ten — Four Generations, One Lesson

| Kernel | Card | What changed in the bill | The authors' best |
| --- | --- | --- | --- |
| FlashAttention, 2022 | A100 | bytes in global memory: the $N \times N$ matrix neither written nor kept | (not so measured) |
| FlashAttention-2, 2023 | A100 | what a query carries, out of global memory; traffic through shared memory between warps; idle multiprocessors; one operation a tile that is not multiplication | 73% of 312 |
| FlashAttention-3, 2024 | H100 | nothing moved fewer times: loads under arithmetic, one warpgroup's exponentials under another's products | 75% of 989 |
| FlashAttention-4, 2026 | B200 | the units that are not tensor cores: shared memory's bandwidth and the exponential | 71% of 2,250 |

**Exhibit 8.11.** Each generation as a change to the bill. The last column is each paper's own best forward figure as a fraction of the peak, in teraFLOPS, that its authors take for the card, counting only the products' operations by formula; the three are not measurements of one thing and are not to be compared closely. The second kernel run unchanged on an H100 reached, by the third paper, 35%.

**Who is called.** PyTorch: "There are currently three supported implementations of scaled dot product attention", of which the first named is FlashAttention-2; "Scaled dot product attention attempts to automatically select the most optimal implementation based on the inputs"; "Due to the nature of fusing floating point operations, the output of this function may be different depending on what backend kernel is chosen."

**The two workloads.** Training is the backward pass of every section above. For inference, prefill is the forward kernel as walked; decode is one query against the keys a request has gathered, a single row of $S$. The package's record of changes has "Optimize for inference (iterative decoding) when query has very small sequence length (e.g., query sequence length = 1)" and "Support paged KV cache". Chapter 10 takes that shape up.

**Exhibit 8.12.** *Awaiting the device run.* Lab 8e times PyTorch's `scaled_dot_product_attention` with its fused implementation and with its plain one, forward and forward with backward, at sequence lengths from 512 to 8,192 with the number of tokens held constant, and records the peak memory of each. It rests on PyTorch's documentation alone, and needs PyTorch, which no other lab does.

### 8.11 The Bill

> **The Bill — Box 8.6: attention, one head**
> Standard, forward: $W = 4N^2 d$; the $N \times N$ matrix across global memory four times; $I \approx d/b$. Tiled, forward: the same $W$; the matrix never in global memory; three quantities carried a query, scaled together by $e^{m_{j-1} - m_j}$; exact. Backward: five products for four, $2.5\,W$ by the papers' formula; $N$ numbers kept for $N^2$; the queries' gradient summed atomically. On Hopper the exponentials take $T/(4dE)$ of the products' time, one half at $d = 128$ by the authors' rates; on Blackwell, as long as the products. There, in the backward pass, shared memory needs 3,328 cycles a tile to the tensor cores' 2,560.

Attention computed by the library called twice writes its largest intermediate to global memory and reads it back, and keeps it for the step backwards. The tiled kernel computes that intermediate a tile at a time and never sets it down; backward, it computes it again. Its three rebuildings changed, in turn, what passes through shared memory, the order in which things happen, and the load on the units that are not tensor cores. By its authors' measures the kernel has stood at about seven tenths of each card's peak, and has had to be rebuilt for each card to stay there.

**The register.** *Debts paid*: attention under the flat part of the roof (Chapter 2); the tile's pattern "with considerable ingenuity added" (Chapter 5); the online normalizer's larger use, and fusion (Chapter 6); warp specialization walked, and why calling the library twice does not serve (Chapter 7). *Debts issued*: what else a training step keeps from its forward pass, and recomputing against storing in general (Chapter 9); attention at decode time (Chapter 10); the eight-bit format's accuracy (Chapter 11); the language the fourth kernel is written in (Chapter 12). *The audio chapter*: 10,454 spoken words, in two parts. *The Bench*: labs 8a (attention two ways), 8b (the step backwards) and 8e (a production kernel) are device labs, authored and unverified — Exhibits 8.3, 8.6 and 8.12 await them; labs 8c (the softmax a tile at a time) and 8d (four generations on paper) are pencil labs, run.

### 8.12 Problems

#### Tier I

> **Problem 8.1 (The standard bill by hand).** One head, $N = 2048$, $d = 128$, half precision. Find (a) the bytes of one $N \times N$ matrix and of one $N \times d$ matrix, and their ratio; (b) the bytes the standard form moves by Algorithm 0, and its operations; (c) its intensity, and what that is of a ridge point of 300.

> **Problem 8.2 (The recurrence by hand).** A query has scores $0$ and $\ln 2$ against a first tile of two keys, whose values are 1 and 2, and scores $\ln 4$ and $\ln 2$ against a second tile, whose values are 3 and 4 ($d = 1$). Carry the maximum, the sum and the partial output through both tiles by Definition 8.4, and check the result against the plain formula.

> **Problem 8.3 (What is kept).** For one head at $N = 8192$, how many numbers does the standard form keep from its forward pass to its backward, and how many does the tiled form keep from FlashAttention-2 on? In bytes, with the matrix in half precision and the logsumexp in single?

#### Tier II

> **Problem 8.4 (Sabotage: the recurrence as misprinted).** Repeat Problem 8.2 with the factor inverted, as two of the papers print it: from the second tile on, multiply the carried output by $e^{m_j - m_{j-1}}$, leaving the sum as Definition 8.4 has it, which is how the papers print it (the first tile as in the Definition, there being nothing yet to scale). (a) What output results? (b) For which rows of scores does the misprinted form give the right answer? (c) What else goes wrong with it on a long row whose maximum rises many times?

> **Problem 8.5 (The first product alone).** (a) Bill the first product, $S = \alpha QK^{\top}$, as a kernel of its own that reads $Q$ and $K$ and writes $S$. What is its intensity for $N \gg d$? (b) Chapter 7 raised a product's intensity by widening its tile. Why does that not help here? (c) What does fusion change in this bill that tiling cannot?

> **Problem 8.6 (Whose gradient needs the atomics).** (a) Derive $D_i = g_i \cdot o_i$ from $D_i = \sum_j P_{ij}\, dP_{ij}$. (b) The backward pass gives one thread block to each tile of keys. Which of $dQ$, $dK$, $dV$ can a block finish by itself, and which is shared among blocks? (c) Had the backward pass given one block to each tile of queries, as the forward pass does, which gradients would then be shared? (d) Which arrangement makes fewer atomic additions?

#### Tier III

> **Problem 8.7 (The exponential's share ($\ast$)).** (a) Prove Proposition 8.13. (b) With the fourth paper's rates for Blackwell, $T = 8192$ and $E = 16$, what is the share at $d = 128$, and at $d = 64$? (c) If a fraction $f$ of the exponentials is computed on other units, at no cost to the tensor cores, what $f$ brings the exponential unit's time at $d = 128$ down to three quarters of the products'? Compare the paper's "10–25%". (d) Two warpgroups are set out of step, each alternating products of duration $g$ with a softmax of duration $e$, and each unit serves one warpgroup at a time. For which $e/g$ can both units be busy all the time?

> **Problem 8.8 (Rescaling with slack ($\ast$)).** A kernel follows FlashAttention-4's rule: it moves its reference $c$ up to the running maximum only when the maximum exceeds $c$ by more than $\tau$. (a) Show from Proposition 8.7 that its output is exact in exact arithmetic. (b) Bound the largest term $e^{s_k - c}$ it can form, and the largest value of the sum $\ell$ for a row of $N$ keys. (c) With $\tau = 8$ in powers of two, how many binary orders of magnitude of a floating-point format's range does the slack consume, and why is that harmless in single precision and to be watched in half? (d) Why does the kernel rescale a whole warp when one of its threads must?

### 8.13 Hints

> **Hint (Problem 8.1).** Proposition 8.2; two bytes an element.

> **Hint (Problem 8.2).** After the first tile the maximum is $\ln 2$; in the second it rises to $\ln 4$, so the factor is one half.

> **Hint (Problem 8.3).** $N^2$ against $N$.

> **Hint (Problem 8.4).** The factor is one when the maximum does not rise.

> **Hint (Problem 8.5).** The output has $N^2$ elements and the work is $2N^2 d$ operations.

> **Hint (Problem 8.6).** $dK$ and $dV$ have a row for each key; $dQ$ has a row for each query.

> **Hint (Problem 8.7).** A tile of $M$ queries by $N$ keys needs $MN$ exponentials and two products of $2MNd$ operations each.

> **Hint (Problem 8.8).** $c \ge m - \tau$ at every step.

### 8.14 Solutions

> **Solution (Problem 8.1).** (a) $2N^2 = 8{,}388{,}608$ bytes and $2Nd = 524{,}288$; the ratio is $N/d = 16$. (b) $2\,(4N^2 + 4Nd) = 35{,}651{,}584$ bytes; $4N^2 d = 2{,}147{,}483{,}648$ operations. (c) $60.2$ operations per byte, a fifth of 300. Doubling the head dimension doubled the intensity and nothing else did.

> **Solution (Problem 8.2).** First tile: $m = \ln 2$; $\ell = e^{0 - \ln 2} + e^{0} = 1.5$; $\tilde{o} = 0.5 \cdot 1 + 1 \cdot 2 = 2.5$. Second tile: $m = \ln 4$, $r = e^{\ln 2 - \ln 4} = 0.5$; $\ell = 0.5 \cdot 1.5 + (1 + 0.5) = 2.25$; $\tilde{o} = 0.5 \cdot 2.5 + (1 \cdot 3 + 0.5 \cdot 4) = 6.25$. Output $6.25 / 2.25 = 25/9$. Plainly: the weights are $1, 2, 4, 2$ over 9, and $(1 + 4 + 12 + 8)/9 = 25/9$.

> **Solution (Problem 8.3).** $N^2 = 67{,}108{,}864$ numbers against $8{,}192$: 134,217,728 bytes (128 MiB) against 32,768 (32 KiB). The first grows as the square of the sequence and the second as the sequence.

> **Solution (Problem 8.4).** (a) The factor is 2 where it should be one half: $\ell = 2.25$ as before, $\tilde{o} = 2 \cdot 2.5 + 5 = 10$, and the output is $40/9$ where $25/9$ is right. It exceeds every value in the row, so it is not a weighted mean of them at all: the first tile's keys are counted four times too heavily against a sum that counts them rightly. (b) Those whose maximum is in the first tile, for then every factor after the first is one. A test on such rows passes the misprinted form. (c) Every rise of the maximum by $\Delta$ multiplies what is carried by $e^{\Delta}$ where it should divide: the carried values grow without bound, and the exponents the maximum was introduced to keep from overflowing overflow.

> **Solution (Problem 8.5).** (a) $2N^2 d$ operations for $b\,(2Nd + N^2)$ bytes: for $N \gg d$, $2d/b$, which is $d$ in half precision. (b) Widening the tile reduces the re-reading of the *inputs*, which are already a small part of this bill; the $N^2$ elements of the output must each be written once whatever the tile, and they are nearly the whole of it. The product is bounded by its output. (c) Fusion removes the output from global memory: the scores are consumed where they are made. That changes the term the tile could not touch.

> **Solution (Problem 8.6).** (a) $dP_{ij} = g_i \cdot v_j$, so $\sum_j P_{ij}\, dP_{ij} = g_i \cdot \sum_j P_{ij} v_j = g_i \cdot o_i$. (b) A block that owns a tile of keys sees every query pass and so completes the rows of $dK$ and $dV$ for its keys; each row of $dQ$ receives a contribution from every block. (c) The reverse: $dQ$ would be finished within a block, and $dK$ and $dV$ would each be shared. (d) One block to a tile of keys shares one $N \times d$ gradient; one block to a tile of queries would share two.

> **Solution (Problem 8.7).** (a) The tile's products take $4MNd/T$ cycles and its exponentials $MN/E$; the quotient is $T/(4dE)$. (b) $8192/(4 \cdot 128 \cdot 16) = 1$; at $d = 64$, $2$. (c) The unit's time becomes $(1 - f)$ of the products': $f = 1/4$, the upper end of the paper's range. (d) Each warpgroup's period is at least $g + e$, in which the two together want the tensor cores for $2g$ and the other units for $2e$. Neither unit can serve more than $g + e$ in that time, so both are busy throughout only if $e = g$. For $e < g$ the tensor cores are the narrower: they can be kept busy all the time, the period stretches to $2g$, and the other units stand idle for part of it. That is the third paper's case at $d = 128$, where $e/g = 1/2$; at the fourth paper's rates $e = g$.

> **Solution (Problem 8.8).** (a) The reference is some sequence $c_j$; Proposition 8.7 holds for any. (b) $s_k - c \le m - c \le \tau$, so each term is at most $e^{\tau}$ and $\ell \le N e^{\tau}$. (c) Eight: terms may reach $2^8$ and the sum $2^8 N$. Single precision has some 127 binary orders above one, and the accumulators are single precision; a result converted to half precision, which has 15, must be divided by the sum before it is narrowed. (d) Because a warp whose threads disagree about a branch executes both sides, each with some threads idle (Chapter 3); rescaling a row whose maximum did not rise by more than $\tau$ is permitted by Proposition 8.7 and costs one multiplication, less than the divergence.

### 8.15 The Reading

Each entry was read at the page; the entry says in what.

- T. Dao, D. Y. Fu, S. Ermon, A. Rudra and C. Ré, ["FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"](https://arxiv.org/abs/2205.14135), 2022 (arXiv 2205.14135, version 2). All 34 pages, in the PDF; its tables of benchmarks in small type, of which single cells should be read again at the source before they are leaned on.
- T. Dao, ["FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning"](https://arxiv.org/abs/2307.08691), 2023 (arXiv 2307.08691). All 14 pages. To be read with Remark 8.6 on its printed recurrence.
- J. Shah, G. Bikshandi, Y. Zhang, V. Thakkar, P. Ramani and T. Dao, ["FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision"](https://arxiv.org/abs/2407.08608), 2024 (arXiv 2407.08608, version 2). The text and appendices, in the PDF.
- T. Zadouri, M. Hoehnerbach, J. Shah, T. Liu, V. Thakkar and T. Dao, ["FlashAttention-4: Algorithm and Kernel Pipelining Co-Design for Asymmetric Hardware Scaling"](https://arxiv.org/abs/2603.05451), 5 March 2026 (arXiv 2603.05451). All 20 pages. Its hardware figures are its authors'.
- A. Vaswani and others, ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762), 2017. Pages 1 to 6: the definition.
- PyTorch, the documentation of `scaled_dot_product_attention` (version 2.15), read at its page through a tool that relays a page in exact fragments, the listing whole; Box 8.1.
- The [README](https://github.com/Dao-AILab/flash-attention) of the FlashAttention repository, read at the project's own file through the same relay, its quoted sentences exact: what ships, and the `deterministic` option.
- M. Milakov and N. Gimelshein, "Online normalizer calculation for softmax" (Chapter 6), and NVIDIA CUTLASS, "Efficient GEMM in CUDA" (Chapter 7), as read there.

## Chapter 9. The Step Run Backwards

*Companion to Chapter Nine. The training step as four lines and their two bills: what moves and what is held. What a layer's backward pass needs of its forward pass, and how large that is beside the weights; what inference therefore does not keep; checkpointing, with its square root and its price; the gradients, which add; and the optimizer's step, billed for each optimizer in one kernel and in several. A stack of sixteen layers is traced through four segments.*

In quotations from papers their bracketed citation numbers are omitted without mark. PyTorch's pages are those of version 2.15, read through a tool that relays a page in exact fragments.

### 9.1 Part One — What Must Be Kept

> **Kernel — Box 9.1: the step, as PyTorch's tutorial writes it**
> From the tutorial "Optimizing Model Parameters". Its prose: "Gradients by default add up; to prevent double-counting, we explicitly zero them at each iteration."
>
> ```python
> for batch, (X, y) in enumerate(dataloader):
>     # Compute prediction and loss
>     pred = model(X)
>     loss = loss_fn(pred, y)
>
>     # Backpropagation
>     loss.backward()
>     optimizer.step()
>     optimizer.zero_grad()
> ```
>
> Four things happen: a forward pass, a backward pass, the optimizer's step, and the clearing of the gradients. The reference page for the optimizers puts the clearing first; the effect is the same.

> **Definition 9.1 (Saved tensors; activations).** "Autograd is a reverse automatic differentiation system. Conceptually, autograd records a graph recording all of the operations that created the data as you execute operations"; "Some operations need intermediary results to be saved during the forward pass in order to execute the backward pass. For example, the function $x \mapsto x^2$ saves the input $x$ to compute the gradient" (PyTorch, "Autograd mechanics"). The page's second example, the exponential, saves its *result*. What an operation so keeps is a *saved tensor*; the intermediate results of a network's layers, kept or not, are its *activations*.

Each operation keeps what its own backward pass needs, its input or its output; the page shows one of each and says nothing of bytes. For the layer of Chapter 2 the three passes are three products: "Forward propagation, activation gradient computation, and weight gradient computation are directly expressed as matrix-matrix multiplications" (NVIDIA, *Linear/Fully-Connected Layers User's Guide*).

> **Proposition 9.2 (One layer, forward and backward).** Let $X$ be $T \times d$ (the activations of $T$ tokens entering a layer), $W$ be $d \times d$, and $Y = XW$. Let $G_Y = \partial\varphi/\partial Y$ for a scalar loss $\varphi$. Then
>
> $$G_X = G_Y W^{\top}, \qquad G_W = X^{\top} G_Y .$$
>
> Each of the three products performs $2Td^2$ operations and, each number crossing memory once, moves $b\,(d^2 + 2Td)$ bytes: an intensity of $(2/b)\,Td/(d + 2T)$, which in half precision is Chapter 2's $Td/(d + 2T)$. The backward pass is twice the forward pass's operations. The product for $G_W$ has $X$ for an operand: the layer's input must be kept from the forward pass to the backward, $bTd$ bytes, which is $T/d$ times the weights.

*Proof.* $\varphi$ depends on $X$ and $W$ through $Y = XW$, which is linear in each: $d\varphi = \langle G_Y, dX\,W + X\,dW \rangle = \langle G_Y W^{\top}, dX \rangle + \langle X^{\top} G_Y, dW \rangle$. Each product multiplies a $T \times d$ by a $d \times d$ matrix, or a $d \times T$ by a $T \times d$: $Td^2$ multiplications and as many additions; its three matrices have $Td$, $d^2$ and $Td$ elements among them in some order. ∎

| Tokens $T$, at $d = 4096$ | Kept: the input $X$ | The weights $W$ | $T/d$ | Intensity |
| --- | --- | --- | --- | --- |
| 65,536 | 536,870,912 | 33,554,432 | 16 | 1,985.9 |
| 4,096 | 33,554,432 | 33,554,432 | 1 | 1,365.3 |
| 2,048 | 16,777,216 | 33,554,432 | $1/2$ | 1,024.0 |
| 64 | 524,288 | 33,554,432 | $1/64$ | 62.1 |
| 1 | 8,192 | 33,554,432 | $1/4096$ | 1.0 |

**Exhibit 9.1.** What one layer keeps, beside what it is (lab 9c; half precision; bytes). The first row is Chapter 2's training step, thirty-two sequences of 2,048 tokens: its forward pass is $2Td^2 = 2.199 \times 10^{12}$ operations, its backward pass twice that. The kept input grows with the tokens in the batch; the weights do not. That is why, in training, memory and not arithmetic sets the batch.

**The proportion, in the authors' words.** No measured division of a transformer's training memory among activations, weights and optimizer state was found at any maker's or author's page. What was found is arithmetic and statement. Chen and others: "the size of the parameters are relatively small comparing to the size of the intermediate feature maps in many common deep architectures". The Reformer's authors, with four bytes a number: "the 0.5B parameters used in the largest reported Transformer layer account for 2GB of memory. Activations for 64K tokens with embedding size 1024 and batch size 8 account for $64\mathrm{K} \times 1\mathrm{K} \times 8 = 0.5\mathrm{B}$ floats, requiring another 2GB of memory"; and then: "Memory in a model with N layers is N-times larger than in a single-layer model due to the fact that activations need to be stored for back-propagation."

**Where the peak falls.** A backward pass releases what was saved for it ("Running backward with `retain_graph=False` releases the saved tensor"), and the notes speak of "Autograd's aggressive buffer freeing and reuse". That the release is progressive rests on a picture. Of a trace of a training run PyTorch's own account says: "When looking at the peaks, it is easy to see the rise of memory in the forward pass and the fall during the backward pass as the gradients are computed" ("Understanding GPU Memory 1"; a ResNet-50, one image, five iterations; it gives no byte figures). The peak, this volume concludes, is at the turn from forward to backward.

### 9.2 Part Two — What Inference Does Not Keep

Without a backward pass nothing is kept for one, and an activation's memory may be reused as soon as the next exists. Chen and others: "The dependency analysis can usually reduce the memory footprint of deep network prediction of a n layer network from $O(n)$ to nearly $O(1)$ because sharing can be done between each intermediate results. The technique also helps to reduce the memory footprint of training, although only up to a constant factor." For a plain chain the count is this volume's: about two activations at a time, the one read and the one written. What decoding keeps at every layer for the *next token*, the key-value cache of Chapter 5, is another matter and Chapter 10's.

The framework must be told. "PyTorch saves intermediate buffers from all operations which involve tensors that require gradients. Typically gradients aren't needed for validation or inference. `torch.no_grad()` context manager can be applied to disable gradient calculation within a specified block of code, this accelerates execution and reduces the amount of required memory" (the tuning guide).

| Mode | What the documentation says of it | Its example there |
| --- | --- | --- |
| default (grad mode) | "the only mode in which `requires_grad` takes effect" | forward pass |
| no-grad | "computations in no-grad mode are never recorded in the backward graph"; "It will reduce memory consumption for computations that would otherwise have `requires_grad=True`" | optimizer updates |
| inference | "the extreme version of no-grad mode"; "it removes additional overhead by disabling view tracking and version counter bumps" | data processing, model evaluation |
| evaluation (`eval()`) | "not a mechanism to locally disable gradient computation" |  |

**Exhibit 9.2.** Three modes and a fourth that is not one (PyTorch, "Autograd mechanics" and the reference pages of `no_grad` and `inference_mode`). Of the fourth: "It is included here anyway because it is sometimes confused to be such a mechanism"; and conversely, "inference_mode does NOT automatically set the model to evaluation mode." The statement about memory belongs to no-grad mode; inference mode's claim is of speed, with a drawback: "tensors created in inference mode will not be able to be used in computations to be recorded by autograd after exiting inference mode". Evaluation mode and no-grad mode are both wanted: the one for right answers, the other for the memory.

**A middle case.** A frozen weight needs neither a gradient nor optimizer state. Whether its layer's activations are kept depends on where it stands: "During the forward pass, an operation is only recorded in the backward graph if at least one of its input tensors require grad." Layers frozen beneath everything that is trained keep nothing. But where a gradient on its way to what is being trained must pass through frozen layers, their activations are kept, which is this volume's reading of why NVIDIA's guide to its NeMo framework lists "LoRA, which has frozen parameters but significant activation memory demands" (LoRA: low-rank adaptation, small trained matrices added beside frozen weights).

### 9.3 Part Three — Compute It Twice

> **Definition 9.3 (Activation checkpointing).** "Activation checkpointing is a technique that trades compute for memory. By default, tensors computed during the forward pass are kept alive until they are used in gradient computations in the backward pass. To reduce this memory usage, tensors produced in the passed `function` are not kept alive until the backward pass. Instead, any passed tensors in `args` are kept alive, and the unsaved tensors are recomputed by re-invoking `function` in the backward pass as needed for gradient computation" (PyTorch, `torch.utils.checkpoint`). Chen and others, who gave it as "a general methodology that works for general deep neural networks": "we propose to drop some of the intermediate results, and recover them from an extra forward computation when needed"; their algorithm "only remembers the output of each segment and drops all the intermediate results within each segment. The dropped results are recomputed at the segment level during back-propagation." The activations kept are *checkpoints*: "one stores a subset of the activations (called checkpoints) and recomputes the remaining activations as required" (Gomez and others).

> **Trace — Box 9.2: sixteen layers in four segments**
> Chen and others' Algorithm 1 on a chain $h_{i} = f_i(h_{i-1})$, $i = 1, \dots, 16$, with $h_0$ the input, and with one addition to the algorithm as printed: a segment's input and activations are released when its backward pass is done. The count is of activations held after each move, the gradient in flight not among them (lab 9d prints this trace).
>
> 1. *Forward, segment 1.* Store $h_0$; run layers 1 to 4. Held: $h_0, h_4$ (2).
> 1. *Forward, segment 2.* Store $h_4$; run layers 5 to 8. Held: $h_0, h_4, h_8$ (3).
> 1. *Forward, segment 3.* Store $h_8$; run layers 9 to 12. Held: $h_0, h_4, h_8, h_{12}$ (4).
> 1. *Forward, segment 4.* Store $h_{12}$; run layers 13 to 16. Held: the four checkpoints and $h_{16}$ (5). Keeping everything would hold 17 here.
> 1. *The turn.* The loss, and the gradient with respect to $h_{16}$.
> 1. *Segment 4 again.* From $h_{12}$, run layers 13 to 16 keeping each result. Held: $h_0, h_4, h_8, h_{12}$ and $h_{13}, \dots, h_{16}$ (8): the peak.
> 1. *Backward through layers 16 to 13*; release $h_{12}, \dots, h_{16}$. Held: $h_0, h_4, h_8$ (3).
> 1. *Segment 3 again*, from $h_8$: held $h_0, h_4, h_8, \dots, h_{12}$ (7). Backward through layers 12 to 9; release. Held: $h_0, h_4$ (2).
> 1. *Segment 2 again*, from $h_4$: (6). Backward through layers 8 to 5; release. Held: $h_0$ (1).
> 1. *Segment 1 again*, from $h_0$: (5). Backward through layers 4 to 1; release. Held: nothing.
>
> Layers run forward: 16 and 16 again, 32. Layers run backward: 16, each once. As printed nothing is released, and 8 tensors are held after every segment's second run, the peak each time and no more. As printed, too, the last segment is run twice like the rest, though at move 6 its results had only just been dropped; an arrangement that keeps them (as PyTorch's `checkpoint_sequential` does: "All segments except the last will not store the intermediate activations") and that does not run again a layer whose result is a checkpoint runs 25 forward for the same peak (lab 9d's thrifty arrangement, which is this volume's).

> **Proposition 9.4 (Segments).** Let a chain of $n$ layers be cut into $k$ equal segments and run by Chen and others' Algorithm 1. Then every layer is run forward twice and backward once, and the activations held at one time are at most the $k$ checkpoints (each the output of one segment and the input of the next; the algorithm stores it before the segment is run) and the $n/k$ of the segment in hand: $k + n/k$, the input and the chain's output among them and the gradient in flight not (Box 9.2, Exhibit 9.3). The sum $k + n/k$ is least at $k = \sqrt{n}$, where it is $2\sqrt{n}$.

*Proof.* The forward pass keeps one activation a segment. The backward pass takes one segment at a time, runs it forward again keeping each of its $n/k$ activations, runs backward through it, and (this volume's addition; the printed algorithm releases nothing, and its peak is the same) releases them before the next. By the inequality of the means $k + n/k \ge 2\sqrt{n}$, with equality when $k = n/k$. ∎

| Layers $n$ | Segments $k$ | Activations held, at most | Layers run forward |
| --- | --- | --- | --- |
| 16 | 1 | 17 | 32 |
| 16 | 2 | 10 | 32 |
| 16 | 4 | 8 | 32 |
| 16 | 8 | 10 | 32 |
| 16 | 16 | 17 | 32 |
| 64 | 8 | 16 | 128 |
| 100 | 10 | 20 | 200 |
| 1,024 | 32 | 64 | 2,048 |

**Exhibit 9.3.** Chen and others' Algorithm 1, simulated as printed (lab 9d): the peak is $k + n/k$ exactly and the layers run forward $2n$ exactly, whatever $k$. Keeping everything holds $n + 1$ activations and runs $n$ layers forward. The paper: "Setting $k = \sqrt{n}$, we get the cost of $O(2\sqrt{n})$. This algorithm only requires an additional forward pass during training, but reduces the memory cost to be sub-linear."

> **Proposition 9.5 (The price).** Let a forward pass cost $F$ and a backward pass $\rho F$. Keeping costs $(1 + \rho)F$ a step and checkpointing $(2 + \rho)F$: more by the fraction $1/(1 + \rho)$, which is one third at $\rho = 2$ and one half at $\rho = 1$.

*Proof.* By Proposition 9.4 checkpointing runs every layer forward once more and backward no more: $F$ is added to $(1 + \rho)F$. ∎

| Source | More time | Its arrangement |
| --- | --- | --- |
| Chen and others, 2016 | "30% additional runtime" | measured, of their "sublinear plan" (checkpoints chosen by search, with every other economy of the paper): a deep residual network and an LSTM; MXNet; "a single Titan X GPU"; "20 batches" |
| Gomez and others, 2017 | "roughly 33% more"; "closer to 50%" | by count, $N$ operations forward and $2N$ backward; and in practice, "forward and backward passes to be about equally expensive on GPU architectures" |
| NVIDIA, NeMo guide | "approximately 30% additional computation" | "recomputing the full intermediate activations of a Transformer block"; no hardware or model stated |

**Exhibit 9.4.** What recomputing is said to cost. Gomez and others' count is of a reversible network, of which they add "(This is the same as the overhead introduced by checkpointing.)" Chen and others' abstract also gives memory "from 48G to 7G" for a residual network of 1,000 layers; the body gives only "less than 7GB of GPU memory", and which two quantities the abstract compares is not stated. PyTorch's pages give no figure.

**Further, for less memory still.** Applied within segments in turn: "Let $g(n)$ to be the memory cost to do forward and backward pass on a n layer neural network. Assume that we store $k$ intermediate results in the graph and apply the same strategy recursively", whence $g(n) = k + g(n/(k+1))$ and $g(n) = k \log_{k+1} n$ (Chen and others, §4.4; evaluated in lab 9d); at $k = 1$, $\log_2 n$, at a cost in forward computation of the order of $n \log n$.

**Whose idea.** Chen and others claim neither the idea of dropping intermediate results nor its name: "Although not widely known, the idea of dropping intermediate results is also known as gradient checkpointing technique in automatic differentiation literature"; and "the idea of dropping computation has been applied in some limited specific use-cases". What they claim is the general method. Gomez and others credit the arrangement with a square root, in recurrent networks, to Martens and Sutskever (2012; not read). The paper Chen and others cite is Griewank and Walther's "Algorithm 799: revolve", which could not be reached; what follows is from the same authors' paper of the same year in the *ANZIAM Journal*. In that literature the reverse mode's "spatial complexity […] is of the same order as the temporal complexity of the evaluation of the underlying function, since the full trajectory of intermediate results need to be recorded", and for a chain of uniform steps "the length of the evolution that can be reversed is shown to grow exponentially with the number of checkpoints and either the number of repetitions or the number of processors": (Griewank and Walther, 2000). The classical count, that $c$ checkpoints and at most $r$ repetitions of any step reverse a chain of $\binom{c+r}{r}$ steps, is read with caution from that paper's small type; this volume verifies it by search for small $c$ and $r$ (lab 9d) and rests on the search. The same paper, of a record too large for main memory: "storing all intermediates on the way forward and then retrieving them on the way back may slow the calculations considerably. Hence one may apply the checkpointing strategies developed below just to stay within main memory. This may well speed up the overall calculation, even though the operations count will be formally increased." Its subject is main memory against disc.

**When recomputing is nearly free.** "The best is not to store large layer outputs that have small re-computation cost. The example target layers are activation functions (e.g. ReLU, Sigmoid, Tanh), up/down sampling and matrix-vector operations with small accumulation depth" (PyTorch's tuning guide, under "Checkpoint intermediate buffers"). Chen and others, of a convolution followed by normalization and an activation function: "We can always keep the result of convolution, but drop the result of the batch normalization, activation function and pooling. In practice this will translate to a memory saving with little computation overhead". The conditions are two: the thing is large, and it is cheap to make from something held anyway. Attention's matrix of weights (Chapter 8) met both, and there the recomputing was faster than the standard method's keeping.

**Conditions of use.** PyTorch's page recommends `use_reentrant=False`, and warns: "If the function invocation during the backward pass differs from the forward pass, e.g., due to a global variable, the checkpointed version may not be equivalent, potentially causing an error being raised or leading to silently incorrect gradients." Randomness is handled by saving and restoring the generator's state, which "can incur a moderate performance hit".

**Reversible networks.** A different remedy: an architecture "where each layer's activations can be reconstructed exactly from the next layer's. Therefore, the activations for most layers need not be stored in memory during backpropagation" (Gomez and others), at the cost counted in Exhibit 9.4 and exactly only in exact arithmetic ("practical float32 implementations may accumulate numerical error"). The Reformer is so built. Named here and not pursued.

> **Kernel — Box 9.3: the chain's two kernels**
> Lab 9a's chain is $h_{i+1} = \tanh(h_i W_i)$: the products are the library's, and the hyperbolic tangent and its backward pass are these. The backward kernel is handed the layer's *output* `a`, since $1 - \tanh^2(y) = 1 - a^2$; that output is the next layer's input, which is kept in any case, so the tangent keeps nothing of its own (Problem 9.5).
>
> ```cuda
> extern "C" __global__
> void tanh_forward(const float* in, float* out, int n)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) out[i] = tanhf(in[i]);
> }
>
> extern "C" __global__
> void tanh_backward(const float* gout, const float* a, float* gin, int n)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) gin[i] = gout[i] * (1.0f - a[i] * a[i]);
> }
> ```
>
> Each is elementwise and memory bound: 8 bytes a number for one function call, and 12 for three operations.

**Exhibit 9.5.** *Awaiting the device run.* Lab 9a runs a chain of sixteen layers, each a product by the library followed by the kernels of Box 9.3, forward and backward three ways: keeping every activation; in four segments, as in Box 9.2; and forward only, as inference would. It asserts that every step of every way is within a derived bound of the host's double precision on what the step was handed, and that the host's own formulas are the gradients, which it checks against finite differences. It expects the checkpointed gradients to be the kept ones' to the bit. It samples the memory in use after every allocation and release, and expects the peak of activations held to be least for inference and greatest for keeping, beside its own counts of 2, 9 and 18: this chapter's 2, 8 and 17 and, for the two that train, one more for the gradient in flight. It expects keeping's use to be greatest at the turn, and checkpointing to be the slower, and reports the ratio beside Proposition 9.5's two values without judging between them. It reports the time of each kind of kernel in the step beside its bill.

### 9.4 Part Four — Gradients, Kept and Added

After the backward pass there stands beside each weight its gradient: "remember that you will need at least twice the size of the weights, since you also need to store the gradients" (PyTorch's FAQ). And `backward` "accumulates gradients in the leaves — you might need to zero `.grad` attributes or set them to `None` before calling it".

> **Kernel — Box 9.4: gradient accumulation, as PyTorch prints it**
> From "Automatic Mixed Precision examples", under *Gradient accumulation*: "Gradient accumulation adds gradients over an effective batch of size `batch_per_iter * iters_to_accumulate`". The scaler and `autocast` belong to Chapter 11.
>
> ```python
> for epoch in epochs:
>     for i, (input, target) in enumerate(data):
>         with autocast(device_type='cuda', dtype=torch.float16):
>             output = model(input)
>             loss = loss_fn(output, target)
>             loss = loss / iters_to_accumulate
>
>         # Accumulates scaled gradients.
>         scaler.scale(loss).backward()
>
>         if (i + 1) % iters_to_accumulate == 0:
>             # may unscale_ here if desired
>
>             scaler.step(optimizer)
>             scaler.update()
>             optimizer.zero_grad()
> ```
>
> The listing's first line, which creates the scaler, is omitted, and the comment on the line before `scaler.step` is abridged. The loss is divided before the backward pass, so that the gradients sum to those of the mean.

> **Remark 9.6 (The bill of accumulation).** For a batch taken as $k$ passes: the activations held at one time are those of a $k$th of the batch; the gradient is the same $4P$ bytes whatever $k$ (single precision, $P$ weights); the optimizer's step is taken once in $k$ passes (lab 9d). No page of PyTorch's read for this chapter says so; it follows from the construction and is this volume's statement.

**Clearing.** `Optimizer.zero_grad(set_to_none=True)`: "Instead of setting to zero, set the grads to None. This will in general have lower memory footprint, and can modestly improve performance." The tuning guide, whose advice to discard the gradients by hand predates that default and still stands on the page, gives the reason: discarding "does not zero the memory of each individual parameter, also the subsequent backward pass uses assignment instead of addition to store gradients, this reduces the number of memory operations." To write zeros is $4P$ bytes a step; to add into an existing gradient is a read and a write of each element where an assignment is a write.

### 9.5 Part Five — The Cheapest-Looking Line

> **Model — Box 9.5: the update, as PyTorch prints it**
> With learning rate $\gamma$, gradient $g_t$ and weights $\theta$ (`torch.optim.SGD`, `Adam`, `AdamW`; the branches for maximizing, AMSGrad, Nesterov momentum, weight decay within SGD and Adam, and momentum's first step omitted).
>
> *SGD*: $\theta_t \leftarrow \theta_{t-1} - \gamma g_t$. With momentum $\mu$, a buffer $b$ is kept for each weight: $b_t \leftarrow \mu b_{t-1} + (1 - \tau) g_t$, then $\theta_t \leftarrow \theta_{t-1} - \gamma b_t$.
>
> *Adam*, which keeps a first moment $m$ and a second moment $v$ for each weight:
>
> $$m_t \leftarrow \beta_1 m_{t-1} + (1 - \beta_1)\, g_t, \qquad v_t \leftarrow \beta_2 v_{t-1} + (1 - \beta_2)\, g_t^2,$$
>
> $$\widehat{m_t} \leftarrow m_t / (1 - \beta_1^t), \qquad \widehat{v_t} \leftarrow v_t / (1 - \beta_2^t), \qquad \theta_t \leftarrow \theta_{t-1} - \gamma\, \widehat{m_t} / \bigl(\sqrt{\widehat{v_t}} + \epsilon\bigr) .$$
>
> *AdamW*: the same, preceded by $\theta_t \leftarrow \theta_{t-1} - \gamma \lambda \theta_{t-1}$.
>
> Adam's lines are those of Kingma and Ba's Algorithm 1. Loshchilov and Hutter's own rule for AdamW applies the decay $\lambda\theta$ inside a schedule multiplier and not multiplied by the learning rate; PyTorch's page cites the paper and prints the rule above.

| Per weight, single precision | Reads | Writes | Bytes | Operations | Intensity |
| --- | --- | --- | --- | --- | --- |
| SGD, plain | $\theta$, $g$ | $\theta$ | 12 | 2 | $1/6$ |
| SGD with momentum | $b$, $g$, $\theta$ | $b$, $\theta$ | 20 | 4 | $1/5$ |
| Adam, one kernel | $m$, $g$, $v$, $\theta$ | $m$, $v$, $\theta$ | 28 | 14 | $1/2$ |
| AdamW, one kernel | $\theta$, $m$, $g$, $v$ | $\theta$, $m$, $v$ | 28 | 16 | $4/7$ |
| Adam, a kernel a line | 9 in all | 5 in all | 56 | 14 | $1/4$ |

**Exhibit 9.6.** The optimizer's step, billed (lab 9c, from the lines of Box 9.5; an operation is one elementwise multiplication, addition, subtraction, division or square root, and scalars formed once a step are not counted). The first row is Chapter 2's saxpy. The last is Adam with each printed line a kernel of its own, every intermediate written to global memory and read back. All are below the ridge point of the ordinary arithmetic units (about 20 on an H100, by Chapter 7's division) by a factor of 35 to 120. The tensor cores' ridge point is not the one that applies: no line of the update is a product of matrices. The step is memory bound whichever optimizer is used.

**Three implementations.** "We have 3 major categories of implementations: for-loop, foreach (multi-tensor), and fused. The most straightforward implementations are for-loops over the parameters with big chunks of computation. For-looping is usually slower than our foreach implementations, which combine parameters into a multi-tensor and run the big chunks of computation all at once, thereby saving many sequential kernel calls. A few of our optimizers have even faster fused implementations, which fuse the big chunks of computation into one kernel. We can think of foreach implementations as fusing horizontally and fused implementations as fusing vertically on top of that" (`torch.optim`). The default on a device is foreach, not fused: "Why not fused? Since the fused implementation is relatively new, we want to give it sufficient bake-in time." And foreach has a cost in memory: it "uses $\sim$ sizeof(params) more peak memory than the for-loop version due to the intermediates being a tensorlist vs just one tensor." The pages give no figure for the speed of any of the three, only the ordering "fused $>$ foreach $>$ for-loop". Why fusing the update's arithmetic must help is Chapter 6's argument, which the tuning guide makes of pointwise operations at large: "Typically, pointwise operations are memory-bound; PyTorch eager-mode initiates a separate kernel for each operation, which involves loading data from memory, executing the operation (often not the most time-consuming step), and writing the results back to memory. By using a fused operator, only one kernel is launched for multiple pointwise operations, and data is loaded and stored just once. This efficiency is particularly beneficial for activation functions, optimizers, and custom RNN cells etc." How many kernels PyTorch's own for-loop or foreach Adam launches was not read; the last row of Exhibit 9.6 is a model of an unfused step and not an account of PyTorch's.

> **Kernel — Box 9.6: Adam's update in one kernel**
> The kernel of lab 9b that does the whole of Box 9.5's Adam for one weight: a thread a weight. The scalars are formed once on the host: `a1` and `a2` are $1 - \beta_1$ and $1 - \beta_2$, `c1` and `c2` the corrections $1 - \beta_1^t$ and $1 - \beta_2^t$.
>
> ```cuda
> extern "C" __global__
> void adam_fused(float* w, const float* g, float* m, float* v, int n,
>                 float lr, float b1, float a1, float b2, float a2,
>                 float eps, float c1, float c2)
> {
>     int i = blockIdx.x * blockDim.x + threadIdx.x;
>     if (i < n) {
>         float gi = g[i];
>         float mi = b1 * m[i] + a1 * gi;
>         float vi = b2 * v[i] + a2 * (gi * gi);
>         m[i] = mi;
>         v[i] = vi;
>         float mhat = mi / c1;          // registers, never memory
>         float vhat = vi / c2;
>         w[i] = w[i] - lr * mhat / (sqrtf(vhat) + eps);
>     }
> }
> ```
>
> Four arrays read and three written, 28 bytes a weight; 14 operations, of which three are divisions and one a square root. The corrected moments live and die in registers. Taken as five kernels, one to a printed line, they become two arrays in global memory, written by one kernel and read by another: 56 bytes for the same 14 operations.

| Single precision, $P$ weights | At the turn | At the optimizer's step | The step, $P = 10^9$ | The step, $P = 8 \times 10^9$ |
| --- | --- | --- | --- | --- |
| SGD, plain | $\theta$: $4P$ | $\theta$, $g$: $8P$ | 8 GB | 64 GB |
| SGD with momentum | $\theta$, $b$: $8P$ | and $g$: $12P$ | 12 GB | 96 GB |
| Adam; AdamW | $\theta$, $m$, $v$: $12P$ | and $g$: $16P$ | 16 GB | 128 GB |
| Adam, foreach, for a moment |  | about $20P$ | 20 GB | 160 GB |

**Exhibit 9.7.** What is in memory whatever the batch (lab 9c). The weights and the optimizer state stand through the whole step. The gradients do not, under the default clearing: they are discarded after the optimizer's step and made again in the backward pass ("We can observe the gradients in blue are now being cleared from iteration to iteration"), so that one array less stands at the turn than is wanted at the optimizer's step; under gradient accumulation they stand throughout. Kingma and Ba say of Adam that it "has little memory requirements"; the two moments are read off their algorithm, and no page gives the totals. The state arrives late: "the optimizer state in yellow is allocated after the first iteration, and is kept constant for the rest of the job" (PyTorch, "Understanding GPU Memory 1").

| One step over $P = 10^9$ weights, at least | H100 SXM | H200 SXM |
| --- | --- | --- |
| SGD, plain: 12 GB | 3.58 ms | 2.50 ms |
| SGD with momentum: 20 GB | 5.97 ms | 4.17 ms |
| Adam, one kernel: 28 GB | 8.36 ms | 5.83 ms |
| Adam, a kernel a line: 56 GB | 16.72 ms | 11.67 ms |

**Exhibit 9.8.** A floor on the time of the optimizer's step: the bytes of Exhibit 9.6 over the makers' printed bandwidths, 3.35 and 4.8 TB/s (lab 9c). A bound from bandwidth alone, not a prediction.

**Mixed sizes.** Under automatic mixed precision the model and optimizer are created "in default precision" and the eligible operations of the forward pass run in half precision, the backward operations "in the same dtype autocast chose for corresponding forward ops". So, by this volume's inference from those two statements, kept activations are two bytes a number while weights, gradients and optimizer state are four (lab 9c prints the layer of Exhibit 9.1 so). Chapter 11 has the formats.

**Exhibit 9.9.** *Awaiting the device run.* Lab 9b takes the optimizer's step as kernels over $2^{25}$ weights: plain descent, descent with momentum, Adam in one kernel (Box 9.6) and Adam a printed line a kernel. It asserts that through three steps, the state carried from each to the next, every tensor written is within a derived bound of the host's double precision; measures the device's bandwidth with a copy; derives each bill from the kernels' own source; and, since every one of these kernels is far beneath the ridge point of the ordinary arithmetic units, expects their times to stand in the order of the bytes they move, and reports each ratio of times beside the ratio of bytes.

**Exhibit 9.10.** *Awaiting the device run.* Lab 9e asks PyTorch itself, and needs PyTorch: which tensors a handful of operations save, by the documentation's own method; the peak of memory of a forward pass with and without no-grad mode, as the stack deepens; the same stack checkpointed in segments, its gradients held to the plain run's and to the host's; and Adam's step by its for-loop, foreach and fused implementations, in time and in peak memory. Its expectations are those the pages state, the ordering of the three implementations among them, which is the pages' and not a derivation of this volume's.

### 9.6 The Bill

> **The Bill — Box 9.7: a training step**
> *Moves.* Forward and backward through a layer: three products of $2Td^2$ operations, each at $(2/b)\,Td/(d+2T)$ operations per byte. The optimizer's step: 12 bytes a weight for plain descent, 28 for Adam in one kernel, 56 a line a kernel. *Held through the step.* For each linear layer its input, $T/d$ times its weights; in all, in proportion to the batch and to the depth, greatest at the turn. *Stands.* At the optimizer's step, $8P$ bytes for plain descent and $16P$ for Adam, and about $4P$ more at the peak of a foreach step; through the forward pass, $4P$ less (the gradients, under the default clearing). *Checkpointed.* About $2\sqrt{n}$ activations for $n$, at $1/(1+\rho)$ more time. *Inference.* None of it.

Each operation of the forward pass keeps what its backward pass will need, and for a linear layer that is its input, which outgrows the weights as soon as the tokens outnumber the width. Inference keeps nothing, if it is told so by the right switch. What is large and cheap to make is better made twice; and failing that, one activation in every few layers is kept and the rest are made again, for a third more time. The gradients are as large as the weights, add, and under the default clearing exist only from the backward pass to the optimizer's step; the optimizer's state is as large again once or twice, and stands. And the optimizer's step, which does almost no arithmetic, is a pass over all of it, on the slope of the roof.

**The register.** *Debts paid*: what a training step holds (Chapter 1, renewed in Chapter 5); the optimizer's step priced within a step (Chapter 2: one sixth for plain descent, about one half for Adam, against a ridge point of 20 and not 300); what the forward pass must keep and when to compute twice (Chapter 8's closing question). *Debts issued*: the formats under mixed precision, and the scale that keeps a half-precision gradient from vanishing (Chapter 11); attention at decode time (Chapter 10's question). *The audio chapter*: 6,225 spoken words. *The Bench*: labs 9a (keep it or compute it again), 9b (the cheapest-looking line) and 9e (what PyTorch keeps) are device labs, authored and unverified — Exhibits 9.5, 9.9 and 9.10 await them; labs 9c (two bills of a layer) and 9d (checkpoints on paper) are pencil labs, run.

### 9.7 Problems

#### Tier I

> **Problem 9.1 (What a layer keeps).** A layer of width $d = 2048$ in half precision processes a batch of $T = 8192$ tokens. (a) How many bytes are its weights? (b) How many bytes must be kept from its forward pass to its backward, and what is that as a multiple of the weights? (c) At how many tokens is the thing kept as large as the weights?

> **Problem 9.2 (Segments by hand).** A chain of 64 layers is checkpointed. (a) Into how many segments should it be cut, and about how many activations are then held at once, against how many if all are kept? (b) If a backward pass costs twice a forward pass, by what fraction is the step longer?

> **Problem 9.3 (What stands).** A model of $2 \times 10^9$ weights is trained in single precision. How many bytes are in memory at the optimizer's step, apart from any activation, (a) with plain descent; (b) with momentum; (c) with Adam? (d) With Adam, how many more at the peak of a foreach step? (e) With Adam and the default clearing, how many stand through the forward pass?

#### Tier II

> **Problem 9.4 (Sabotage: the step a line at a time).** Take Adam's update in one kernel (Box 9.6) and break it into five kernels, one for each line of Box 9.5, each reading its operands from global memory and writing its result there. (a) Which arrays does each kernel read and write, and how many bytes a weight does the step now move? (b) How many more arrays the size of the model must exist? (c) By what factor would you expect the step's time to grow, and why does the arithmetic not enter into it?

> **Problem 9.5 (Why the input).** (a) Derive $G_W = X^{\top} G_Y$ for $Y = XW$. (b) A hyperbolic tangent follows the layer: $A = \tanh(Y)$. Its backward pass needs $1 - \tanh^2(Y)$ at each element. What may it keep, and why is keeping its output free if another layer follows? (c) The same question for squaring, $A = Y^2$.

> **Problem 9.6 (The three switches).** A model is evaluated on held-out data. Say what is kept, and what a dropout layer does, when the evaluation runs (a) in evaluation mode alone; (b) in no-grad mode alone; (c) in both. (d) Which mistake wastes memory, and which gives wrong answers?

#### Tier III

> **Problem 9.7 (How large a model fits ($\ast$)).** A card has 80 GB. Ignoring activations: (a) what is the largest model, in weights, that can be trained in single precision with Adam? (b) With Adam by the foreach implementation, allowing for its peak? (c) With plain descent? (d) For the model of (a), a layer of width 4,096 and a batch of $T$ tokens keeps $2 \times 4096\,T$ bytes of activation in half precision. How many tokens make one layer's kept input equal to one gigabyte, and how much room is there for kept activations at the turn?

> **Problem 9.8 (Checkpoints of unequal cost ($\ast$)).** In Proposition 9.4 every activation is the same size. Suppose instead that the chain alternates a wide activation of size $w$ with a narrow one of size 1, and that segments may be cut anywhere. (a) Where should the checkpoints be placed? (b) With $n$ layers in $k$ segments so placed, what is held at the worst moment? (c) What is the best $k$, and what does the tuning guide's advice, "not to store large layer outputs that have small re-computation cost", become in this model?

### 9.8 Hints

> **Hint (Problem 9.1).** Proposition 9.2: the ratio is $T/d$.

> **Hint (Problem 9.2).** $k = \sqrt{n}$; Proposition 9.5.

> **Hint (Problem 9.3).** Exhibit 9.7: four bytes a weight for each array.

> **Hint (Problem 9.4).** Two of the lines produce intermediates, $\widehat{m}$ and $\widehat{v}$, that the one kernel kept in registers.

> **Hint (Problem 9.5).** The derivative of $\tanh$ is $1 - \tanh^2$; the derivative of $y^2$ is $2y$.

> **Hint (Problem 9.6).** Exhibit 9.2.

> **Hint (Problem 9.7).** $16P$, $20P$ and $8P$ bytes.

> **Hint (Problem 9.8).** A checkpoint costs its own size; a segment in hand costs the sum of the sizes within it.

### 9.9 Solutions

> **Solution (Problem 9.1).** (a) $2d^2 = 8{,}388{,}608$ bytes. (b) $2Td = 33{,}554{,}432$ bytes, four times the weights: $T/d = 4$. (c) At $T = d = 2048$ tokens.

> **Solution (Problem 9.2).** (a) Eight segments of eight: about $8 + 8 = 16$ activations, against 65. (b) One third: four forward passes' worth of work where there were three.

> **Solution (Problem 9.3).** (a) Weights and gradients, $8P = 16$ GB. (b) $12P = 24$ GB. (c) $16P = 32$ GB. (d) About $4P = 8$ GB more: "$\sim$ sizeof(params) more peak memory". (e) The weights and the two moments, $12P = 24$ GB: the gradients were discarded after the last step and are not made until the backward pass.

> **Solution (Problem 9.4).** (a) The line for $m$ reads $m$ and $g$ and writes $m$: 12 bytes. The line for $v$ reads $v$ and $g$ and writes $v$: 12. The line for $\widehat{m}$ reads $m$ and writes $\widehat{m}$: 8. The line for $\widehat{v}$: 8. The last reads $\theta$, $\widehat{m}$ and $\widehat{v}$ and writes $\theta$: 16. In all 56 bytes a weight, where the one kernel moved 28. (b) Two, for $\widehat{m}$ and $\widehat{v}$. (c) About two, the ratio of the bytes. Every one of these kernels has an intensity well below one ($1/4$, $1/3$, $1/8$, $1/8$ and $5/16$) against a ridge point of about 20: its time is its traffic over the bandwidth, and the arithmetic waits for the bytes. Lab 9b puts the expectation to a device.

> **Solution (Problem 9.5).** (a) The proof of Proposition 9.2: the term of $d\varphi$ in $dW$ is $\langle G_Y, X\,dW \rangle = \langle X^{\top} G_Y, dW \rangle$. (b) Either its input $Y$ or its output $A$, since $1 - \tanh^2(Y) = 1 - A^2$. The output is the next layer's input, which that layer must keep in any case for its own weights' gradient: one tensor serves both, and the tangent's keeping costs nothing more. (c) Its input: $2Y$ cannot be had from $Y^2$ without the sign. PyTorch's page shows a pair of the same two kinds: a power, which saves its input, and an exponential, which saves its result.

> **Solution (Problem 9.6).** (a) Every saved tensor is kept, as in training, for a backward pass that never comes; dropout is switched off, so the answers are right. (b) Nothing is kept; but dropout is still on, so the answers are those of a model with units dropped at random. (c) Nothing kept, dropout off. (d) Evaluation mode alone wastes memory, in proportion to the depth; no-grad mode alone gives wrong answers. The documentation warns of each: evaluation mode "is not a mechanism to locally disable gradient computation", and inference mode "does NOT automatically set the model to evaluation mode".

> **Solution (Problem 9.7).** (a) $16P \le 80 \times 10^9$: five billion weights. (b) $20P$: four billion. (c) $8P$: ten billion. (d) $8192\,T = 10^9$ gives $T \approx 122{,}000$ tokens for a gigabyte a layer. The model of (a) fills the card at the optimizer's step. At the turn, under the default clearing, its gradients are not yet made, and $4P = 20$ GB is free: room for the kept inputs of twenty such layers at that batch and no more. The run is bounded twice, at two moments: the optimizer's step bounds the model, and the turn bounds the batch.

> **Solution (Problem 9.8).** (a) At the narrow activations: a checkpoint there costs 1 and not $w$. (b) $k$ checkpoints of size 1, and a segment of $n/k$ layers of which half are wide: $k + (n/2k)(w + 1)$. (c) $k = \sqrt{n(w+1)/2}$, more segments than $\sqrt{n}$ when $w$ is large: the wider the costly activations, the shorter the stretches one can afford to hold at once. And where the wide activation is cheap to remake from the narrow one before it (an up-sampling, say), the segment need not hold it either: one makes it again when the backward pass arrives, which is the guide's advice, and removes the term in $w$ altogether.

### 9.10 The Reading

Each entry was read at the page; the entry says in what.

- PyTorch, version 2.15: ["Autograd mechanics"](https://docs.pytorch.org/docs/2.15/notes/autograd.html); the page of [`torch.utils.checkpoint`](https://docs.pytorch.org/docs/2.15/checkpoint.html); the pages of `torch.optim` and of its `SGD`, `Adam` and `AdamW`, of `zero_grad`, of `Tensor.backward`, of `no_grad` and of `inference_mode`; the FAQ; the "Performance Tuning Guide"; the tutorial "Optimizing Model Parameters"; "Automatic Mixed Precision examples". Read at PyTorch's pages through a relay, in exact fragments; their listings whole.
- PyTorch, ["Understanding GPU Memory 1: Visualizing All Allocations over Time"](https://pytorch.org/blog/understanding-gpu-memory-1/). Read at PyTorch's page.
- T. Chen, B. Xu, C. Zhang and C. Guestrin, ["Training Deep Nets with Sublinear Memory Cost"](https://arxiv.org/abs/1604.06174), 2016 (arXiv 1604.06174, version 2). All 12 pages, in the PDF.
- A. Griewank and A. Walther, ["Optimal program execution reversal"](https://doi.org/10.21914/anziamj.v42i0.616), *ANZIAM Journal* 42(E), 2000. All 26 pages, in the PDF at the journal's page. Its explicit formula for the cost of an optimal schedule fails a check as printed and is not used; the same authors' "revolve" paper could not be reached and was not read.
- D. P. Kingma and J. Ba, ["Adam: A Method for Stochastic Optimization"](https://arxiv.org/abs/1412.6980), 2015. Pages 1 to 10, in the PDF. I. Loshchilov and F. Hutter, ["Decoupled Weight Decay Regularization"](https://arxiv.org/abs/1711.05101), 2019. Pages 1 to 4.
- A. N. Gomez, M. Ren, R. Urtasun and R. B. Grosse, ["The Reversible Residual Network: Backpropagation Without Storing Activations"](https://arxiv.org/abs/1707.04585), 2017. Pages 1 to 9. N. Kitaev, L. Kaiser and A. Levskaya, ["Reformer: The Efficient Transformer"](https://arxiv.org/abs/2001.04451), 2020. Pages 1, 2 and 5 to 7.
- NVIDIA: the *Linear/Fully-Connected Layers User's Guide*; and, of the NeMo Framework, the "Performance Tuning Guide". The sentences quoted, at NVIDIA's pages through the relay.

## Chapter 10. One Query, Many Contexts

*Companion to Chapter Ten. Attention at decode: one query a request against that request's whole stored context, billed; the batch padded, and what padding costs where it is read; the batch laid flat, with its offsets; the block table handed to the kernel, in a rectangle and in compressed rows, and the kernel that reads through it; why grouping requests by length saves no bytes, and what unequal lengths do cost; the work dealt out among the thread blocks by a plan made on the host. Four forms of one batch of seven are set side by side.*

In quotations from papers their citations, bracketed or by author and year, and their cross-references to their own sections are omitted without mark. Source code and documentation listings are quoted at the tag or version named, and each is an excerpt: every line printed is the source's, and lines are left out without mark except where a box says what. Documentation pages were read through a tool that relays a page in exact fragments.

### 10.1 Part One — One Query

vLLM's documentation, of its first kernel: "Since this kernel is a single query attention kernel, each sequence only has one query token." At each step of decoding a request computes the next token's probabilities "with the key vectors $k_1, \dots, k_{n+t}$ and value vectors $v_1, \dots, v_{n+t}$", of which all but the last "are cached at previous iterations"; the phase "often uses matrix-vector multiplication, which is less efficient. As a result, this phase severely underutilizes GPU computation and becomes memory-bound" (Kwon and others, §2.2).

> **Proposition 10.1 (The bill of a decode step of attention).** Let one query of $d$ numbers be scored against a stored context of $L$ tokens, for one head, the store holding $b$ bytes a number. Counting a multiplication and an addition for each number of each key and of each value, and three operations a token for the softmax, the kernel does $4dL + 3L$ operations and reads or writes $b\,(2dL + 2d)$ bytes: an intensity of
>
> $$\frac{4dL + 3L}{b\,(2dL + 2d)} \;=\; \frac{2}{b} \cdot \frac{1 + 3/(4d)}{1 + 1/L},$$
>
> which in half precision is about one operation per byte, whatever $L$ and $d$. For a batch of requests of any lengths the intensity of the whole lies between the least and the greatest of theirs: it does not rise with the batch.

*Proof.* The scores are $L$ dot products of $d$ terms, $2dL$ operations on $bdL$ bytes of keys. The softmax is $L$ exponentials, $L$ additions and $L$ divisions. The output is $L$ values each scaled and added, $2dL$ operations on $bdL$ bytes. The query and the output are $2bd$ bytes. A batch's operations and bytes are sums over its requests, with no term shared between two requests; a ratio of sums lies between the least and greatest of the ratios. ∎

| Head, $d$ | Context, $L$ | Operations | Bytes, half precision | Operations per byte |
| --- | --- | --- | --- | --- |
| 128 | 16 | 8,240 | 8,704 | 0.947 |
| 128 | 1,024 | 527,360 | 524,800 | 1.005 |
| 128 | 32,768 | 16,875,520 | 16,777,728 | 1.006 |
| 64 | 1,024 | 265,216 | 262,400 | 1.011 |
| 256 | 1,024 | 1,051,648 | 1,049,600 | 1.002 |
| 128, sixty-four requests | 1,024 each | 33,751,040 | 33,587,200 | 1.005 |

**Exhibit 10.1.** One decode step of attention for one query and one head, by the count of Proposition 10.1 (lab 10c, which walks the count over a memory that counts). The last row is a batch: its intensity is one request's. The lab's batches of unequal lengths stand at 1.002 to 1.004. The count is this volume's; the sources give an order and no constant.

**The sources' own statement.** Ye and others (§2.1): "The operational intensity of FlashAttention is given by $O\bigl(1/(1/l_{qo} + 1/l_{kv})\bigr)$, where $l_{qo}$ and $l_{kv}$ are the query and key-value cache lengths, respectively. In LLM serving, the query length is either equal to (prefill) or smaller than (decode/incremental prefill) the key-value cache length, simplifying the operational intensity to $O(l_{qo})$. Techniques like batching do not alter this operational intensity." The same project's earlier account: "During the decode stage, where $l_q$ is consistently 1, the operational intensity is close to $O(1)$, making the operator entirely IO-bound", and "the operational intensity of attention kernels is irrelevant to batch size". The reason is Orca's: "Since the Attention operation is not associated with any model parameters, applying batching to Attention has no benefit of reducing the amount of GPU memory reads by reusing the loaded parameters across multiple requests" (Yu and others, §1).

**Which ridge point.** "For query tile size 1, we use CUDA Cores template since tensor core instruction m (minimum rows) is 16, and use Tensor Cores for other query tile sizes" (Ye and others, §3.2.3). A single query is work for the ordinary arithmetic units, whose ridge point on an H100 is about 20 by Chapter 7's division: decode attention stands some twenty times short of it. This *one* is not Chapter 2's, which was the linear layer's (a token through the weights) and rises with the batch; attention's is by another count and does not.

> **Remark 10.2 (Not a universal measured fact).** Where several query heads share one head of keys and values (grouped-query attention, a group of $g$), the same count gives about $g$ operations per byte, still beneath 20 for groups of 4 and 8, which are the ones in the sources read. The FlashInfer project's account of 2024 nonetheless calls the ordinary-unit kernel "compute-bound" for that case on the cards it names, and moves it to the tensor cores. The roofline is a bound and this volume's figure is a count, not a measurement.

| A batch of 64 decoding, the paper's 13B model | Bytes of keys and values read | Operations per byte, whole step |
| --- | --- | --- |
| No stored context counted | 0 | 64.0 |
| A context of 100 tokens each | 5.24 GB | 53.4 |
| The store full, 245 tokens each | 12.85 GB | 43.2 |

**Exhibit 10.2.** Chapter 2's batched column with the stored context put back (lab 10c). The model is the one Kwon and others describe: 26 GB of weights; "the KV cache of a single token demands 800 KB of space, calculated as 2 (key and value vectors) $\times$ 5120 (hidden state size) $\times$ 40 (number of layers) $\times$ 2 (bytes per FP16)"; a store of 12 GB on their card. By the plain rule a batch of 64 stands at 64 operations per byte of weights (Chapter 2, for its own layer, said "about sixty"). The step's linear layers are the tensor cores' work, and the whole step's figure is to be set against Chapter 2's ridge point of about 300, not against 20. The stored context adds bytes in proportion to its length and almost no arithmetic.

### 10.2 Part Two — The Obvious Way

"The encoded versions have different lengths" and "we can't put them together in the same tensor as-is. The first sequence needs to be padded up to the length of the second one, or the second one needs to be truncated down to the length of the first one. […] The attention mask is a binary tensor indicating the position of the padded indices so that the model does not attend to them" (Hugging Face Transformers, glossary). PyTorch's `pad_sequence` "stacks a list of Tensors along a new dimension, and pads them to equal length".

> **Kernel — Box 10.1: padded, with a mask, as PyTorch writes it**
> From the page of `scaled_dot_product_attention` (version 2.15), which calls this the form its implementation is "equivalent to"; the function's first line, its lines for the causal mask, for grouped queries and for dropout, and its last line are omitted here.
>
> ```python
> L, S = query.size(-2), key.size(-2)
> scale_factor = 1 / math.sqrt(query.size(-1)) if scale is None else scale
> attn_bias = torch.zeros(L, S, dtype=query.dtype, device=query.device)
> if attn_mask is not None:
>     if attn_mask.dtype == torch.bool:
>         attn_bias.masked_fill_(attn_mask.logical_not(), float("-inf"))
>     else:
>         attn_bias = attn_mask + attn_bias
> attn_weight = query @ key.transpose(-2, -1) * scale_factor
> attn_weight += attn_bias
> attn_weight = torch.softmax(attn_weight, dim=-1)
> ```
>
> What is handed: a rectangle of queries, a rectangle of keys and values, and a mask. No lengths. Every score of the $L \times S$ rectangle is computed, padding included; minus infinity is then added where the mask forbids. What a fused kernel does with a mask the page does not say.

**What padding costs, in the makers' words.** PyTorch: "Traditionally, such data has been handled by padding sequences to that of the max length within a batch, performing computation on the padded form, and subsequently masking to remove padding. This is inefficient and error-prone, and nested tensors exist to address these problems"; though the same page opens "Nested tensors are not currently under active development" and "Use at your own risk". Another page, that of `nn.MultiheadAttention`, describes a fast path that uses them, from which "an additional speedup proportional to the fraction of the input that is padding can be expected"; its conditions confine it to inference. Kwon and others: "A straightforward batching technique would pad the inputs and outputs of the requests to equalize their lengths, wasting GPU computation and memory." NVIDIA, of TensorRT-LLM: padding "may result in excessive memory consumption as well as unneeded computations on padding tokens (in the various matrix multiplications that surround the MHA block)"; "As the packed mode is always more memory-efficient and faster than the padded mode, support for padded mode may be removed in the future"; and, of a step that mixes prompts with decoding: "Padding sequences in the generation phase, that contain a single token, to the length of the maximum input sequence is inefficient use of resources."

**Training's remedy.** Where the padding is computed on, have less of it. Hugging Face's trainer has a sampling strategy `"group_by_length"`, which "group[s] samples of roughly the same length together (to minimize padding and be more efficient)"; its collator pads "to the longest sequence in the batch" and not to the model's limit; and it offers to pad *more*, to a multiple, which "is especially useful to enable the use of Tensor Cores". No figure is given for what grouping saves. FlashAttention's `flash_attn_varlen_func` (Box 10.2) has a backward pass: it can serve a training batch without padding.

> **Proposition 10.3 (What a rectangle wastes).** Let $n$ contexts have lengths $k, 2k, \dots, nk$. Padded to the longest they occupy $n^2 k$ tokens, of which $n(n+1)k/2$ are real: a share of $(n+1)/(2n)$, a little over one half.

| Batch | Real tokens | As a rectangle | Share real |
| --- | --- | --- | --- |
| FlashInfer's documented seven | 1,982 | 3,703 | 53.5% |
| Sixty-four lengths: 16, 32, …, 1,024 | 33,280 | 65,536 | 50.8% |
| Sixty-four drawn uniformly from 16 to 1,024 | 31,228 | 65,344 | 47.8% |
| Sixty-four drawn skewed, the longest 1,536 | 19,279 | 98,304 | 19.6% |
| A mixed step: 63 decoding, one prompt of 2,000 | 2,063 | 128,000 | 1.6% |

**Exhibit 10.3.** What padding to the longest holds (lab 10c; the two drawn batches are the lab's own draws, the skewed one with a longest five times its mean). The first row is FlashInfer's documented batch of seven; in pages of sixteen the same seven hold 2,048 places for their 1,982 tokens. Of the three kinds of cost, the rectangle is always *held*; it is *moved* only by a kernel that reads its padding; and it is *computed on* in every linear layer when the padded things are the tokens passing through, which is the last row's case.

> **Remark 10.4 (Not nobody).** Hugging Face's `generate` pads a batch of prompts, on the left, for a reason of correctness: "a LLM is not trained to continue generation from padding tokens". TensorRT-LLM had its padded mode still at the tag read. And the engines that do not pad their data keep several rectangles of other things: a block table as wide as the longest request's count of blocks (Box 10.3), shared memory sized, by the name of its variable, by the longest context, a workspace allocated "to its maximum required capacity". The tables cost kilobytes; the workspace, by FlashInfer's own recommendation, 128 MB.

### 10.3 Part Three — The Batch Laid Flat

"In the canonical batching mechanism, at each iteration, a Transformer layer takes a 3-dimensional input tensor of shape $[B, L, H]$". "Interestingly, not all operations are incompatible with such irregularly shaped tensors. Operations such as non-Attention matrix multiplication and layer normalization can be made to work with irregularly shaped tensors by flattening the tensors. For instance, the aforementioned input tensors for $x_3$ and $x_4$ can compose a 2-dimensional tensor of shape $[\sum L, H] = [5, H]$ without an explicit batch dimension. This tensor can be fed into all non-Attention operations including Linear, LayerNorm, Add, and GeLU operations because they do not need to distinguish tensor elements of different requests. On the other hand, the Attention operation requires a notion of requests" (Yu and others, 2022, §3). Their example batch has two requests still reading their prompts and two decoding: a mixed step. Orca's own names are *selective batching* for this and *iteration-level scheduling* for admitting and releasing requests between any two steps; NVIDIA calls the latter "in-flight batching of requests (also known as continuous batching or iteration-level batching)".

> **Definition 10.5 (Ragged tensor; offsets).** "Query and output matrices are efficiently stored as ragged tensors (also known as jagged arrays) (Tensorflow Developers, 2018) without padding, which facilitates the compact packing of queries and outputs from diverse requests into a single tensor" (Ye and others, §3.1.1). In FlashInfer's documentation: "Q, K, and V are stored in separate `data` tensors, with values from all requests packed without padding. We use an `indptr` array (`num_requests+1` elements, the first element is always zero) to store the information of variable sequence lengths of each request"; the length of request `i` is the difference of entries `i+1` and `i`. PyTorch's jagged layout has "the offsets component delineating batch item boundaries": "[0, 2, 3, 6] indicates that a packed jagged dim of size 6 should be conceptually split into batch elements of length [2, 1, 3]." NVIDIA's word for the arrangement is *packed*.

The offsets are the exclusive scan of the lengths (Chapter 6) with the total appended: the observation is this volume's, the libraries' names being `indptr`, *offsets*, *cumulative sequence lengths* and, in vLLM, `query_start_loc`.

> **Kernel — Box 10.2: laid flat, as FlashAttention's interface documents it**
> From the docstring of `flash_attn_varlen_func` (tag v2.8.3); the arguments that carry the shape, the values' line (as the keys') left out.
>
> ```python
> q: (total_q, nheads, headdim), where total_q = total number of query tokens in the batch.
> k: (total_k, nheads_k, headdim), where total_k = total number of key tokens in the batch.
> cu_seqlens_q: (batch_size + 1,), dtype torch.int32. The cumulative sequence lengths
>    of the sequences in the batch, used to index into q.
> cu_seqlens_k: (batch_size + 1,), dtype torch.int32. The cumulative sequence lengths
>    of the sequences in the batch, used to index into kv.
> max_seqlen_q: int. Maximum query sequence length in the batch.
> max_seqlen_k: int. Maximum key sequence length in the batch.
> ```
>
> One array of everything end to end, and one array of $n + 1$ offsets beginning at zero.

**Why the store is not laid flat.** "When KV-Cache is dynamic (e.g. in append or decode stage), packing all keys/values is not efficient because the sequence length per request changes over time. vLLM proposes to organize KV-Cache as a Page Table" (FlashInfer's documentation). What passes through the layers is laid flat; what stays, and grows by a token a step, is paged.

### 10.4 Part Four — The Table Handed Over

> **Kernel — Box 10.3: the first kernel's arguments and its launch**
> vLLM's `csrc/attention/attention_kernels.cu` at tag v0.4.0, an early release at which the file still stood (the kernel was first published in 2023; the tag's date was not established, and the file by then carried later additions); it is gone from the present code, and the documentation page that describes it is marked as history. The shapes in the comments are the source's. The template line that precedes the function is left out: among its parameters, fixed when the kernel is compiled and so not handed to it, are `HEAD_SIZE`, `BLOCK_SIZE` and `NUM_THREADS`.
>
> ```cuda
> __device__ void paged_attention_kernel(
>   float* __restrict__ exp_sums,           // [num_seqs, num_heads, max_num_partitions]
>   float* __restrict__ max_logits,         // [num_seqs, num_heads, max_num_partitions]
>   scalar_t* __restrict__ out,             // [num_seqs, num_heads, max_num_partitions, head_size]
>   const scalar_t* __restrict__ q,         // [num_seqs, num_heads, head_size]
>   const cache_t* __restrict__ k_cache,    // [num_blocks, num_kv_heads, head_size/x, block_size, x]
>   const cache_t* __restrict__ v_cache,    // [num_blocks, num_kv_heads, head_size, block_size]
>   const int num_kv_heads,                 // [num_heads]
>   const float scale,
>   const int* __restrict__ block_tables,   // [num_seqs, max_num_blocks_per_seq]
>   const int* __restrict__ context_lens,   // [num_seqs]
>   const int max_num_blocks_per_seq,
>   const float* __restrict__ alibi_slopes, // [num_heads]
>   const int q_stride,
>   const int kv_block_stride,
>   const int kv_head_stride) {
> ```
>
> and, from the launcher of its first version (`NUM_THREADS = 128`; two comment lines left out):
>
> ```cuda
>   int padded_max_context_len = DIVIDE_ROUND_UP(max_context_len, BLOCK_SIZE) * BLOCK_SIZE;
>   int logits_size = padded_max_context_len * sizeof(float);
>   int outputs_size = (NUM_WARPS / 2) * head_size * sizeof(float);
>   int shared_mem_size = std::max(logits_size, outputs_size);
>
>   dim3 grid(num_heads, num_seqs, 1);
>   dim3 block(NUM_THREADS);
> ```
>
> One query for each sequence and head; the whole store of blocks of one layer, indexed by physical block number; a *rectangle* of block numbers, a row a sequence, as wide as the longest sequence's count of blocks; a length a sequence. The width of that rectangle is handed too; the size of a block is not. A thread block of 128 threads to each pair of head and sequence, and the same shared memory for every block, sized by `max_context_len`: by its name the longest context of the batch, though where the caller computes it was not read.

The audio chapter says *pages* for what Chapter 5 and vLLM call *blocks*, to keep them apart from thread blocks by ear; here the sources' words are kept, and a *page* is FlashInfer's.

> **Trace — Box 10.4: one thread block, one head of one request**
> Read off the source of Box 10.3; the quoted comments are the source's. The cast: a thread block of four warps; its sequence's row of the block table; a strip of shared memory, one float for each token of the context. With blocks of 16 tokens a warp divides into 16 *thread groups* of two threads.
>
> 1. Each thread reads its sequence's length and finds its row of the table. The query is loaded into shared memory; a barrier.
> 1. *First pass, the keys.* "Each warp fetches a block of keys for each iteration." Warp $w$ takes blocks $w$, $w + 4$, $w + 8$, and so on. For each it reads one integer from the table, the physical block number, and computes the block's address.
> 1. "Each thread group in a warp fetches a key from the block, and computes dot product with the query." The score is written to the strip. For a token past the length the score is replaced, by a selection: "It is required to zero out the masked logits."
> 1. The maximum is reduced across the warp by shuffles, and across the warps through shared memory. Each thread then walks the strip, replaces each score by the exponential of the score less the maximum, and sums; the sums are reduced across the block; every entry is divided by the total. "We use FP32 for the softmax logits for better accuracy."
> 1. *Second pass, the values.* The same blocks, the table read again for each. "Each thread will fetch 16 bytes from the value cache at a time." In the last block, "we should explicitly zero out the values since they may contain NaNs."
> 1. The partial outputs are reduced within each warp and then across the warps, through the same shared memory, and one warp writes the output.
>
> In this course's terms: Chapter 6's *safe form* in two passes over a strip as long as the context, not the online normalizer; Chapter 5's rule kept, the threads of a warp running along a block ("To ensure coalesced memory access, we assign a GPU warp to read each block"); and a sequence given to a thread *block*, so that no warp is divided against itself.

**Provenance, and a second version.** The file's header has it "Adapted from" a kernel of NVIDIA's FasterTransformer; the paper: "We adapt the attention kernel in FasterTransformer to read KV cache according to the block table and perform attention operations on the fly. […] Moreover, we add support for variable sequence lengths within a request batch." NVIDIA says of its own decode kernel in TensorRT-LLM (which this volume takes, without having read either source, for the same family) that it uses "a single CUDA thread-block per head" and "shared memory size proportional to sequence length". The same file's second version cuts a long context into partitions of 512 tokens, a thread block to each, and joins their results in a second kernel; a block whose partition lies past its sequence's length finds "No work to do" and returns. Of unequal lengths Orca had said, of its own kernel made by "concatenating all thread blocks of the kernels for different requests": "Although this fusion makes the thread blocks within a kernel have different characteristics and lifetimes (which is often discouraged by CUDA programming practice) because they process tensors of different shapes, we find this fusion to be beneficial by improving GPU utilization and reducing the kernel launch overhead."

> **Kernel — Box 10.5: the same table in compressed rows**
> FlashInfer's documentation (version 0.7.6), from the example of its decode wrapper: seven requests, pages of sixteen tokens. The interpreter's prompts and the lines that make the store and collect the outputs are left out.
>
> ```python
> kv_page_indices = torch.arange(max_num_pages).int().to("cuda:0")
> kv_page_indptr = torch.tensor(
>     [0, 17, 29, 44, 48, 66, 100, 128], dtype=torch.int32, device="cuda:0"
> )
> # 1 <= kv_last_page_len <= page_size
> kv_last_page_len = torch.tensor(
>     [1, 7, 14, 4, 3, 1, 16], dtype=torch.int32, device="cuda:0"
> )
> # create auxiliary data structures for batch decode attention
> decode_wrapper.plan(
>     kv_page_indptr,
>     kv_page_indices,
>     kv_last_page_len,
>     num_qo_heads,
>     num_kv_heads,
>     head_dim,
>     page_size,
>     pos_encoding_mode="NONE",
>     data_type=torch.float16
> )
> for i in range(num_layers):
>     q = torch.randn(batch_size, num_qo_heads, head_dim).half().to("cuda:0")
>     kv_cache = kv_cache_at_layer[i]
>     # compute batch decode attention, reuse auxiliary data structures for all layers
>     o = decode_wrapper.run(q, kv_cache)
> ```
>
> "In FlashInfer, we treat the page table as a block-sparse matrix (each used page can be viewed as a non-zero block in a block-sparse matrix) and use the CSR format to index the pages in KV-Cache." "The KV sequence length of request `i` is `page_size * (len(page_indices[i]) - 1) + last_page_len[i]`." The page numbers lie end to end, with offsets: Definition 10.5's device applied to the table itself.

| Form | What is handed, for the batch of Box 10.5 | Entries | Bytes |
| --- | --- | --- | --- |
| Padded, with a mask | keys and values $[7 \times 529]$; a mask $[7 \times 529]$ | 3,703 | 3,703 |
| Padded, with lengths | keys and values $[7 \times 529]$; 7 lengths | 7 | 28 |
| Paged, a rectangle table | pages $[128 \times 16]$; a block table $[7 \times 34]$; 7 lengths | 245 | 980 |
| Paged, compressed rows | pages $[128 \times 16]$; 8 offsets; 128 page numbers; 7 last-page lengths | 143 | 572 |

**Exhibit 10.4.** Four forms of one batch of seven (lab 10c), each decoded by the lab to the same seven lengths. The entries and bytes are of what says where each context is and where it ends (a mask at a byte an entry, the rest at four), not of the keys and values themselves: of those the padded forms hold 3,703 places, 53.5 parts in a hundred filled, and the paged forms 2,048, 96.8 filled. Of the rectangle table's 238 page numbers, 128 name a page.

|  | Padded, with a mask | Padded, with lengths | Paged |
| --- | --- | --- | --- |
| Stored context held | $B \times L_{\max}$ | $B \times L_{\mathrm{cap}}$ | $\sum_i \lceil L_i / P \rceil$ pages |
| Where a context is | its row | its row | a table of block numbers |
| Where it ends | a mask, $B \times L_{\max}$ | $B$ lengths | $B$ lengths, or last-page lengths |
| Read by attention | $B \times L_{\max}$ | not stated by any source read | whole pages, $\sum_i \lceil L_i / P \rceil P$; the tail read and masked |
| Source | PyTorch; Hugging Face | FlashAttention; TensorRT-LLM | vLLM; FlashAttention; FlashInfer |

**Exhibit 10.5.** What three kernels are handed, for $B$ requests of contexts $L_i$, longest $L_{\max}$, longest allowed $L_{\mathrm{cap}}$, blocks of $P$ tokens. The middle column is the older decoding form: FlashAttention's `flash_attn_with_kvcache` without a table, where "the KV cache could be pre-allocated with the max sequence length, and you can use cache_seqlens to keep track of the current sequence lengths", and TensorRT-LLM's contiguous store, which "uses a lot more memory than needed when the sequences are shorter than the maximum sequence length". The queries, at a pure decode step, are one a request in every column; it is in a mixed step that they are laid flat.

**The gather's price, measured twice.** Kwon and others: "Compared to the existing systems, our GPU kernels involve extra overheads of accessing the block table, executing extra branches, and handling variable sequence lengths. As shown in Fig. 18a, this leads to 20–26% higher attention kernel latency, compared to the highly-optimized FasterTransformer implementation." Ye and others, of FlashInfer on an H100 with one token to a page: "For decode kernels, the performance gap between sparse and dense KV-Cache is negligible (within 1%). For prefill kernels, there is approximately a 10% performance gap", the dense kernel on that card using "TMA instructions […] for key/value loading, which is unavailable for sparse gathering because Hopper Architecture's TMA only supports fixed-stride accesses". By that paper's own bar labels the gap at prefill is 4 to 6 parts in a hundred in the panel where neither store has the accelerator, and about 15 where the unbroken one has it; no panel shows ten. With pages of 128 tokens or more, the authors add, the accelerator could serve a paged store: "We leave this optimization for future work."

| Kwon and others, Fig. 18a: paged over contiguous | Context 64 | Context 128 | Context 256 |
| --- | --- | --- | --- |
| Batch of 8 | $+44\%$ | $+25\%$ | $+35\%$ |
| Batch of 32 | $+26\%$ | $+19\%$ | $+21\%$ |

**Exhibit 10.6.** The first measurement, *from the drawing*: the paper prints no values, and these are taken from the figure's geometry in the PDF and are graded partly verified. The text's "20–26%" fits the larger batch. The section names no model and no card (the paper's experiments were on A100s). The second measurement, by the printed labels of Ye and others' Figure 12, in the authors' "bandwidth utilization": 84, 85, 83, 83, 83, 83 for a store of one token to a page against 85, 84, 85, 84, 84, 84 for an unbroken one, at batches and lengths from $(32, 1024)$ to $(1, 32768)$, 32 heads of 128, every sequence of a batch of equal length. Different kernels, cards and years; neither measures the other's arrangement.

| One four-byte entry of the table finds | Bytes of one head's keys and values | The entry, as a share |
| --- | --- | --- |
| A page of 1 token, a head of 128 | 512 | 0.781% |
| A page of 16 tokens, a head of 128 | 8,192 | 0.049% |
| A page of 16 tokens, a head of 256 | 16,384 | 0.024% |
| A page of 256 tokens, a head of 128 | 131,072 | 0.003% |

**Exhibit 10.7.** The table's own bytes (lab 10c; half precision). A kernel that reads the table in each of two passes, as that of Box 10.4 does, pays twice the share. *A correction to Chapter 5*, which said that the scattered step came "once in thirteen megabytes": that is a block of sixteen tokens across all forty layers of the paper's model. One launch serves one layer and one thread block one head: between two looks at the table a warp runs along 4,096 bytes of keys (sixteen tokens of a head of 128, the documentation's example; the paper does not give its model's head), which is still 128 of Chapter 5's segments.

### 10.5 Part Five — Unequal Lengths

> **Proposition 10.6 (Grouping by length saves no bytes).** Let a decode step over a set $S$ of requests read $W$ bytes of weights, once, and $c\,L_i$ bytes of keys and values for each request $i$ of context $L_i$, where the kernel is handed the lengths and reads no padding. Then however a collection of requests is dealt into $m$ steps, the bytes read are $mW + c \sum_i L_i$: they depend on the number of steps and not on which requests share a step.

*Proof.* The bytes of a step are $W + c \sum_{i \in S} L_i$, and the second term has no part that joins two requests. Summed over the steps of any partition it is the sum over all requests. ∎

No source read states this; it rests on Orca's sentence and on FlashInfer's, quoted in Part One. Orca gives a second reason, of time: "Batching is only applicable when the two selected requests are in the same phase, with the same number of input tokens […] or with the same token index […]. This restriction significantly reduces the likelihood of batching in real-world workloads, because the scheduler should make a wish for the presence of two requests eligible for batching at the same time."

| The same 64 requests, the paper's 13B model | Bytes read | Of which keys and values |
| --- | --- | --- |
| One step of 64 | 38.86 GB | 12.86 GB |
| Sorted by length, two steps of 32 | 64.86 GB | 12.86 GB |
| Four steps of 16 | 116.86 GB | 12.86 GB |
| Eight steps of 8 | 220.86 GB | 12.86 GB |

**Exhibit 10.8.** Grouping, counted (lab 10c; sixty-four contexts of the lab's skewed draw, scaled to fill the paper's store). Cutting the batch re-reads the weights and leaves the keys and values where they were. A kernel that *read* its padding would move 131.85 GB in the one step and 107.78 in the two: its bill depends on the spread of the lengths, and that of a kernel handed the lengths does not. Likewise 128 requests in two steps of 64 move 66.70 GB as they came and 66.70 bucketed by length. In training, where padding is computed on, the lab's own illustration (256 sequences in batches of 32, its own random lengths) has grouping leave 1.64 times fewer padded tokens and 2.22 times less of attention's square.

**What unequal lengths do cost.** Balance. With a thread block to a request, a block's work is in proportion to its request's context.

| Decode, H100, batch of 16, multi-head | Constant | Uniform | Skewed |
| --- | --- | --- | --- |
| FlashAttention | 70 | 58 | 53 |
| FlashInfer | 73 | 65 | 73 |

**Exhibit 10.9.** Ye and others, Figure 8, as its bars are labelled: "Achieved bandwidth […] utilizations (the higher the better)", in parts in a hundred of a bandwidth the paper does not state; lengths "constant (1024), uniform (512 to 1024) and skewed (Zipf distribution with average length 1024)"; the heads and the page size not stated. This is the row most favourable to the authors' case: with grouped queries the same figure has both kernels lower and closer (on the H100, groups of 4: 43, 43, 52 against 43, 36, 35). The authors put the difference at unequal lengths down to "our load-balanced dynamic scheduler", and add that "FlashAttention use suboptimal tile size for decoding"; FlashAttention's own decode path was not read. In a whole engine (their Table 6; one model on one H100; which column is which is graded partly verified, the table's text being scattered in the PDF) the time between tokens with and without the scheduler was 8.96 against 9.16 ms and 8.21 against 8.42 on two ordinary workloads, and 8.63 against 13.89 where contexts were of 4,096 to 16,384 tokens.

> **Model — Box 10.6: the work dealt out, after the paper's Algorithm 1**
> Ye and others, Algorithm 1, "FlashInfer's balanced scheduling algorithm" (the head dimension omitted, as there; subscripts flattened; its lines 6 to 13, a priority queue and a loop, put into one sentence as the last item here).
>
> 1. Input: the lengths $l_{qo}(i)$, $l_{kv}(i)$ of each request, and the query tile size $T_q$.
> 1. The cost of a tile is $\alpha\, l_q + \beta\, l_{kv}$, with $\alpha$ and $\beta$ chosen.
> 1. The maximum chunk: $L_{kv} \leftarrow \sum_i \lceil l_{qo}(i) / T_q \rceil \, l_{kv}(i) \,/\, \#\mathrm{CTA}$.
> 1. Split each query tile's keys and values into chunks no longer than $L_{kv}$.
> 1. Sort the chunks in descending order of length.
> 1. While chunks remain: take the thread block with the least cost so far; assign it the next chunk; add the chunk's cost to it.
>
> The paper's name for the whole is *load-balanced scheduling*. "Our approach is inspired by Stream-K; however, because LLM serving requires deterministic outputs, we did not incorporate atomic aggregation in Stream-K implementation to avoid non-deterministic behavior." The third line's fraction is read from the page image.

> **Trace — Box 10.7: seven contexts dealt to four thread blocks**
> FlashInfer's documented batch (Box 10.5), contexts of 257, 183, 238, 52, 275, 529 and 448 tokens, 1,982 in all, by the rule of Box 10.6 with one query to a request and, by the lab's choice of the two hyperparameters ($\alpha = 0$, $\beta = 1$), the cost of a chunk its length (lab 10d).
>
> 1. *The fair share.* $\lceil 1982 / 4 \rceil = 496$: no piece of work may be longer.
> 1. *The cut.* Only the context of 529 exceeds it: it becomes a chunk of 496 and a chunk of 33. Eight pieces of work in all.
> 1. *The deal, longest first, to the least loaded.* 496 to block 0; 448 to block 1; 275 to block 2; 257 to block 3; 238 to block 3 again, which then has 495; 183 to block 2, 458; 52 to block 1, 500; and the 33 to block 2, 491.
> 1. *What each block has.* Block 0: 496. Block 1: 500. Block 2: 491. Block 3: 495. The busiest stands at 1.009 of the mean; a search of every way of dealing these eight pieces finds none better than 500.
> 1. *The reduction map.* Six requests have one state each; the request of 529 has two, made by blocks 0 and 2, to be joined. (In the paper a request that was not cut writes its output directly; in lab 10b every state passes through the join, a single state joined with nothing.)
>
> With a thread block to a request the busiest block has 529 against a mean of 283: 1.87 of the mean. What the lab settles that the algorithm as printed leaves open: the hyperparameters; the largest chunk rounded up; a context cut into chunks of exactly that size with the remainder last; a tie given to the lower index; and "sort in descending order" read as longest first. Over 2,000 random batches the lab's busiest block was at worst 1.35 of the mean, and the greedy deal was the best possible in 363 of the 384 small enough to search: observed, not proved.

| Sixty-four contexts, 14,341 tokens, from 15 to 1,536 | Busiest | Idlest | Busiest over mean |
| --- | --- | --- | --- |
| One thread block to a request | 1,536 | 15 | 6.85 |
| The plan, 16 thread blocks | 915 | 888 | 1.02 |
| The plan, 64 thread blocks | 235 | 209 | 1.05 |
| The plan, 256 thread blocks | 57 | 46 | 1.02 |

**Exhibit 10.10.** The imbalance a plan removes, in tokens of context a thread block (lab 10b's first section, which needs no device; the lengths are the lab's skewed draw). With sixty-four equal contexts both arrangements stand at 1.00 or 1.01. This is the work as dealt, on paper; what a device makes of it awaits Exhibit 10.12.

> **Definition 10.7 (Attention state; its join).** For a set $I$ of keys, with scores $s_i = q \cdot k_i$: $\mathrm{LSE}(I) = \log \sum_{i \in I} e^{s_i}$ and $O(I) = \sum_{i \in I} e^{s_i - \mathrm{LSE}(I)}\, v_i$. "We define the Attention State for $I$ as the tuple of attention output and attention scale […]. Crucially, the Attention State of $I \cup J$ can be derived by composing the states of $I$ and $J$." "Since $\oplus$ is associative and commutative, multiple sets of attention states can be composed in any order" (Ye and others, §2.2).

> **Proposition 10.8 (The join).** For disjoint $I$ and $J$, $\mathrm{LSE}(I \cup J) = \log\bigl(e^{\mathrm{LSE}(I)} + e^{\mathrm{LSE}(J)}\bigr)$ and $O(I \cup J) = \bigl(e^{\mathrm{LSE}(I)} O(I) + e^{\mathrm{LSE}(J)} O(J)\bigr) / \bigl(e^{\mathrm{LSE}(I)} + e^{\mathrm{LSE}(J)}\bigr)$; and the join is associative and commutative.

*Proof.* Put $Z(I) = \sum_{i \in I} e^{s_i}$ and $U(I) = \sum_{i \in I} e^{s_i} v_i$. Then $\mathrm{LSE}(I) = \log Z(I)$ and $O(I) = U(I)/Z(I)$, and both $Z$ and $U$ are sums over the set: $Z(I \cup J) = Z(I) + Z(J)$ and $U(I \cup J) = U(I) + U(J)$. The state is the pair $(Z, U)$ in other clothes, and the join is addition of pairs, which is associative and commutative. ∎

A kernel carries the pair in the clothes of Chapters 6 and 8: a maximum and a sum relative to it, with a partial output; vLLM's second version joins its partitions so. Lab 10d checks the join numerically, at any cuts and in any order.

**Plan and run.** "Once plan information is computed on CPU, FlashInfer asynchronously copy the plan information to a specific region of the workspace buffer on GPU […]. The scheduler runs per generation step to produce plan information as the sequence length changes for each generation step on CPU, and overhead can be amortized over multiple layers because the same plan information can be reused for all layers." (The *contraction* is the join of Proposition 10.8; a CTA is a thread block.) "Both attention and contraction stage use persistent kernel and the grid size is fixed once compiled, which means the kernel is launched with the same grid size for each generation step. We set the fixed offset for each section of the workspace buffer […] to make sure the pointers passed to the kernel are the same for each generation step, meeting the requirement of CUDAGraphs." "However, plan function is not captured by CUDAGraph because it's on CPU" (Ye and others, §3.3.1, §3.4). A *persistent kernel*, in their usage, is one launched with a grid fixed by the card and not by the work: "the total number of CTAs is set to $k \times \#\mathrm{SM}$ […] it is often 1 on Hopper (one CTA per SM, also referred to as a persistent kernel)". The lengths are not arguments of the launch (Chapter 4); they are data in a buffer at a fixed address. The number of requests is another matter: "The `batch_size` cannot change during the lifecycle of this wrapper when CUDAGraph is enabled" (FlashInfer's documentation), and the paper's own listing captures several graphs and selects one. The authors name the host's share as a cost: "heavy Python overhead in vLLM integration (e.g. array operations) at host side causes minor regressions with bf16".

> **Kernel — Box 10.8: both devices in one call**
> What vLLM's first-choice backend on these cards hands its kernel today, on its ordinary path (`flash_attn.py` at tag v0.25.1; the arguments that carry the shape, the call's other arguments left out).
>
> ```python
> flash_attn_varlen_func(
>     q=query[:num_actual_tokens],
>     k=key_cache,
>     v=value_cache,
>     out=output[:num_actual_tokens],
>     cu_seqlens_q=cu_seqlens_q,
>     max_seqlen_q=max_seqlen_q,
>     seqused_k=seqused_k,
>     max_seqlen_k=max_seqlen_k,
>     block_table=block_table,
> )
> ```
>
> with, in the same file, `cu_seqlens_q = attn_metadata.query_start_loc` and `seqused_k = attn_metadata.seq_lens`, the query documented as `[num_tokens, num_heads, head_size]` and the store as `[num_blocks, 2, block_size, num_kv_heads, head_size]`. The queries laid flat with their offsets; the store paged, with its table and its lengths. The file's own comment on `num_actual_tokens` is "Number of tokens excluding padding": the flat array may itself be padded at its end, and is sliced. What that kernel does with the table was not read.

**Prompts and decoding in one step.** To the call of Box 10.8 a decoding request is a stretch of queries one token long and a prompt a longer one. vLLM's documentation: "Chunked prefill allows vLLM to process large prefills in smaller chunks and batch them together with decode requests. This feature helps improve both throughput and latency by better balancing compute-bound (prefill) and memory-bound (decode) operations." NVIDIA: "This feature splits the context into several chunks. In this way, the context chunks can be batched with more tokens during the generation phase". Neither page claims the technique, and the papers they point to were not read.

**Exhibit 10.11.** *Awaiting the device run.* Lab 10a runs one decode step for sixty-four requests of unequal contexts with three kernels of one design, a thread block to each head of each request and the safe form in two passes: one handed a rectangle and a mask, which reads every place; one handed the rectangle and the lengths; one handed pages, a block table and the lengths. They are teaching kernels after the arrangement of Box 10.3, not its code. It asserts each within a derived bound of the host's double precision, and that a key changed on the device moves its own request and no other. It derives each kernel's bill by request from its source. It expects the kernel that reads its padding to be the slower, and reports the ratio of times beside the ratio of bytes. Of paged against unbroken it expects nothing, the two published measurements differing, and reports the ratio with the pages scattered and in order, and with the table read for every token and once a page. Its rehearsal on the host already shows Problem 10.4's failure: with a NaN in the padding the mask *added* gives NaN in every padded request, and the form that selects, and multiplies no value by a weight of nothing, is right to the bit.

**Exhibit 10.12.** *Awaiting the device run.* Lab 10b makes the plan of Box 10.6 on the host and runs it: a kernel launched with a fixed grid, each thread block reading its list of chunks from a buffer at a fixed place and writing an attention state for each; a second kernel joining the states. It asserts the output within the bound whatever the number of thread blocks, and right again at a second step of other lengths with the launch's arguments unchanged and only the buffer rewritten. With the skewed lengths it expects the planned kernel not slower than a block to a request, on the bound of Exhibit 10.10 and no more; with equal lengths it expects nothing. It reports the host's time to make the plan beside the kernel's.

### 10.6 The Bill

> **The Bill — Box 10.9: a decode step of attention**
> *Moves.* For each request, its whole stored context: $b\,(2dL + 2d)$ bytes a head, at about $2/b$ operations per byte, against a ridge point of about 20; a batch does not raise it. *Handed.* For what passes through the layers, one array end to end and $n + 1$ offsets; for what stays, pages, a block table and the lengths. *The table.* Four bytes for each page and head and pass. *Padding.* Held always; moved where a kernel reads it; computed on in every linear layer where the tokens are padded. *Unequal lengths.* No bytes; balance, mended by dealing chunks of context to the thread blocks from a plan made on the host.

Do not make the data fit the kernel; tell the kernel the shape of the data. A decode step reads, for every request, all that the request has stored, at one operation for every byte; no batch lifts that, because attention has nothing to share. What passes through the layers is laid flat, with offsets. What stays is paged, and the kernel is handed the table and the lengths. Sorting the requests by length saves nothing that is not padded; what unequal lengths cost is balance, and the work is dealt out to mend it, by a plan the host writes into memory so that the launch never changes.

**The register.** *Debts paid*: the stored context put back into the decode step (Chapter 2); sequences of unequal length, a block and not a thread to each (Chapter 3); the gather's price at every token (Chapter 5, with a correction to its figure of thirteen megabytes); attention at decode, one query (Chapter 8); the K V cache as what inference keeps (Chapter 9, and its closing question). *Debts issued*: a weight stored in eight bits, and what a kernel does with a format its hardware has no arithmetic for (Chapter 11's question). *The audio chapter*: 4,600 spoken words. *The Bench*: labs 10a (padded against paged) and 10b (the work dealt out) are device labs, authored and unverified — Exhibits 10.11 and 10.12 await them; labs 10c (three things handed) and 10d (the plan on paper) are pencil labs, run.

### 10.7 Problems

#### Tier I

> **Problem 10.1 (Offsets).** Five requests bring 3, 1, 1, 7 and 2 tokens to a step. (a) Write the array of offsets that is handed over with the tokens laid flat. (b) How many rows has the flat array, and how many would a rectangle have? (c) Which requests are decoding?

> **Problem 10.2 (Two forms of one table).** Four requests have contexts of 40, 16, 17 and 100 tokens, in pages of 16. (a) How many pages has each, and how full is its last? (b) Write the two arrays `indptr` and `last_page_len`. (c) How many entries has the table as a rectangle, and how many of them are used? (d) How many integers in all does the compressed form hand over?

> **Problem 10.3 (The bill).** A head of 128 numbers in half precision; a context of 2,048 tokens. (a) How many bytes of keys and values does one head read in one decode step? (b) How many operations, by Proposition 10.1? (c) With 32 heads and 32 layers, how many bytes does the request read at each token it generates?

#### Tier II

> **Problem 10.4 (Sabotage: the mask added).** A padded store's unused tail holds whatever was last written there. Take the form of Box 10.1, which *adds* minus infinity to a masked score. (a) The tail holds finite numbers. Is the output right? (b) The tail of the keys holds a NaN. What does the masked score become, and what becomes of the row's maximum and sum? (c) Give a form of the mask that is right in both cases. (d) The kernel of Box 10.4 masks twice, once for the scores and once for the values. Why is the second needed, when the masked weights are already zero?

> **Problem 10.5 (Warps and blocks).** In the kernel of Box 10.4 a context has 6 blocks of 16 tokens. (a) Which blocks does each of the four warps take? (b) How many integers are read from the table in the whole of this thread block's work? (c) How many bytes is the strip of shared memory, and what does that imply for a context of 100,000 tokens?

> **Problem 10.6 (Grouping, where padding is read).** Eight sequences of lengths 10, 10, 20, 20, 90, 90, 100, 100 are trained on in two batches of four, each padded to its longest. (a) How many padded tokens pass through the linear layers if the batches are $\{10, 20, 90, 100\}$ twice? (b) If they are grouped by length? (c) Attention's work goes as the square of the padded length times the batch: what is the ratio there? (d) Why does the same grouping save nothing in a decode step handed the lengths?

#### Tier III

> **Problem 10.7 (A fair share ($\ast$)).** Three requests have contexts of 90, 20 and 10 tokens, and there are four thread blocks. (a) With a block to a request, what is the busiest block's work, and how many blocks stand idle? (b) By Box 10.6, with the cost of a chunk its length: what is the maximum chunk, what are the chunks, and what does each block receive? (c) What is the busiest block's work now, and what is the least it could possibly be? (d) Which requests need a join, of how many states?

> **Problem 10.8 (The state in the kernel's clothes ($\ast$)).** A kernel carries, for a set $I$, the triple $(m, \ell, u)$: $m = \max_{i \in I} s_i$, $\ell = \sum_{i \in I} e^{s_i - m}$ and $u = \sum_{i \in I} e^{s_i - m} v_i$. (a) Express $\mathrm{LSE}(I)$ and $O(I)$ in these. (b) Write the join of $(m_1, \ell_1, u_1)$ and $(m_2, \ell_2, u_2)$. (c) Why carry $m$ at all, when Proposition 10.8's proof needs only two sums?

### 10.8 Hints

> **Hint (Problem 10.1).** The exclusive scan of the lengths, with the total appended.

> **Hint (Problem 10.2).** Box 10.5: a last page holds between 1 and 16.

> **Hint (Problem 10.3).** Keys and values: $2 \times L \times d$ numbers a head.

> **Hint (Problem 10.4).** Addition and multiplication with a NaN give a NaN; a selection does no arithmetic on what it rejects. And zero times a NaN is a NaN.

> **Hint (Problem 10.5).** Warp $w$ takes blocks $w$, $w + 4$, and so on; the table is read once a block in each of two passes; the strip is four bytes a token.

> **Hint (Problem 10.6).** Count batch size times longest. For (d), Proposition 10.6.

> **Hint (Problem 10.7).** The maximum chunk is the total over the number of blocks; longest first, to the least loaded.

> **Hint (Problem 10.8).** $Z = e^{m} \ell$. Single precision holds nothing above about $3.4 \times 10^{38}$.

### 10.9 Solutions

> **Solution (Problem 10.1).** (a) $[0, 3, 4, 5, 12, 14]$. (b) 14 rows; a rectangle would have $5 \times 7 = 35$. (c) The second and third, which bring one token each.

> **Solution (Problem 10.2).** (a) 3, 1, 2 and 7 pages; last pages of 8, 16, 1 and 4 tokens. (b) `indptr` $= [0, 3, 4, 6, 13]$; `last_page_len` $= [8, 16, 1, 4]$. (c) $4 \times 7 = 28$ entries, of which 13 are used. (d) $5 + 13 + 4 = 22$.

> **Solution (Problem 10.3).** (a) $2 \times 2048 \times 128 \times 2 = 1{,}048{,}576$ bytes. (b) $4dL + 3L = 1{,}048{,}576 + 6{,}144 = 1{,}054{,}720$ operations: one for every byte, very nearly. (c) $32 \times 32 \times 1{,}048{,}576 = 1{,}073{,}741{,}824$ bytes: a gibibyte a token.

> **Solution (Problem 10.4).** (a) Yes: a finite score plus minus infinity is minus infinity, whose exponential is zero. (b) A score computed from a NaN key is a NaN; a NaN plus minus infinity is a NaN; the sum of a row containing a NaN is a NaN, and so is every weight of the row, real tokens included (the maximum may or may not be, according to the function that takes it). (c) Select and do not add: where the mask is zero put minus the largest number in place of the score, whatever the score was. (d) A masked weight of zero multiplied by a value that is a NaN is a NaN, and the sum takes it. So the values past the length are replaced by zero before they are used: the source's "we should explicitly zero out the values since they may contain NaNs". Lab 10a's rehearsal shows the added form wrong and the selecting form right with a NaN in the padding.

> **Solution (Problem 10.5).** (a) Warp 0: blocks 0 and 4. Warp 1: blocks 1 and 5. Warp 2: block 2. Warp 3: block 3. This is the documentation's own example. (b) Six in the pass over the keys and six in the pass over the values: 12. (c) $96 \times 4 = 384$ bytes. For 100,000 tokens the strip would be 400,000 bytes, more than a thread block's shared memory holds: the limit NVIDIA names ("shared memory size proportional to sequence length"), and one reason for cutting a long context among several blocks.

> **Solution (Problem 10.6).** (a) Each batch is padded to 100: $2 \times 4 \times 100 = 800$ tokens, of which 440 are real. (b) $\{10, 10, 20, 20\}$ padded to 20 and $\{90, 90, 100, 100\}$ to 100: $80 + 400 = 480$. (c) $2 \times 4 \times 100^2 = 80{,}000$ against $4 \times 20^2 + 4 \times 100^2 = 41{,}600$: nearly half. (d) There the bytes are the weights once a step and the sum of the contexts, and the sum is the same however it is dealt (Proposition 10.6): nothing was padded, so there was nothing for the grouping to remove.

> **Solution (Problem 10.7).** (a) 90; one block of the four has no request. The mean share is 30. (b) The total is 120, the maximum chunk 30. The request of 90 is cut into three chunks of 30; the others are one chunk each, 20 and 10. Longest first to the least loaded: the three chunks of 30 go to three blocks, the chunk of 20 to the fourth, and the chunk of 10 to the fourth again, which then has 30. (c) 30 for every block, which is the mean and so the least possible. (d) Only the first request: three states. The other two were not cut; in the paper they write their outputs directly.

> **Solution (Problem 10.8).** (a) $\mathrm{LSE}(I) = m + \log \ell$ and $O(I) = u / \ell$. (b) Let $m = \max(m_1, m_2)$. Then $\ell = e^{m_1 - m} \ell_1 + e^{m_2 - m} \ell_2$ and $u = e^{m_1 - m} u_1 + e^{m_2 - m} u_2$: each side rescaled to the larger maximum, as Chapter 6's pair and Chapter 8's carried output were. (c) Because $Z = \sum e^{s_i}$ itself overflows: a single score of 90 has an exponential above $10^{39}$, past what single precision holds. Relative to the maximum every term is at most one. The two sums of the proof are the mathematics; the maximum is what lets a machine hold them.

### 10.10 The Reading

Each entry was read at the page; the entry says in what.

- W. Kwon and eight others, ["Efficient Memory Management for Large Language Model Serving with PagedAttention"](https://arxiv.org/abs/2309.06180), 2023 (arXiv 2309.06180, version 1). Pages 1 to 14, in the PDF; the values of its Figure 18a from the drawing.
- vLLM: the documentation page ["Paged Attention"](https://docs.vllm.ai/en/latest/design/paged_attention.html), marked by its authors as history; the kernel's source at tag v0.4.0; the pages on attention backends and on chunked prefill; and, at tag v0.25.1, excerpts of `flash_attn.py` and of `flashinfer.py`. Through the relay, code whole.
- Z. Ye and ten others, ["FlashInfer: Efficient and Customizable Attention Engine for LLM Inference Serving"](https://arxiv.org/abs/2501.01005), 2025 (arXiv 2501.01005, version 2). Pages 1 to 11 and 18 to 21, in the PDF. FlashInfer's documentation (version 0.7.6) on the layout of the store and on its decode wrapper, and the project's account of February 2024, through the relay.
- G.-I. Yu, J. S. Jeong, G.-W. Kim, S. Kim and B.-G. Chun, ["Orca: A Distributed Serving System for Transformer-Based Generative Models"](https://www.usenix.org/conference/osdi22/presentation/yu), OSDI 2022. Pages 521 to 526, 529, 530, 532 and 533, in the PDF.
- FlashAttention, `flash_attn_interface.py` at tag v2.8.3: two docstrings, whole.
- PyTorch, version 2.15: the pages of its function for scaled dot-product attention, of padding a list of sequences (`pad_sequence`), of `torch.nested` and of `nn.MultiheadAttention`. Hugging Face Transformers, version 5.24.1: the glossary, "Text generation", and the docstrings of the trainer's sampling strategy and of the padding collator.
- NVIDIA, TensorRT-LLM at tag v0.21.0, `gpt-attention.md`: the sections on padded and packed tensors, the generation phase, in-flight batching, chunked context and the two stores.

## Chapter 11. Sixteen, Eight, Four

*Companion to Chapter Eleven. The formats in which a number is stored and in which it is multiplied: single and half precision, bfloat16, the eight-bit floats and the four-bit ones, each with what it gives up. Mixed precision in training: the master copy, the loss scale and the accumulator, each with the loss it remedies; the scale that finds its own level, and its kernel of one thread. Quantization at inference, and what an engine does with a format for which it has no kernel. Seven formats are set side by side, and one multiplication is done in each.*

In quotations from papers their citations and their cross-references to their own sections are omitted without mark. Listings are excerpts at the tag or version named: every line printed is the source's, and lines are left out without mark except where a box says what. Documentation pages were read through a tool that relays a page in exact fragments. *FP16* in the sources is half precision, *FP32* single, *BF16* bfloat16.

### 11.1 Part One — What a Format Gives Up

> **Definition 11.1 (A binary floating format).** A sign bit $S$, an exponent field $E$ of $e$ bits with a *bias*, and a fraction (the *mantissa*) $M$ of $m$ bits. "if $E > 0$, then $v = (-1)^S \times 2^{E - \mathrm{bias}} \times (1 + 2^{-m} \times M)$. This is a normal number." "if $E = 0$, then $v = (-1)^S \times 2^{1 - \mathrm{bias}} \times (0 + 2^{-m} \times M)$. This is a subnormal number" (the Open Compute Project's microscaling specification, of its own formats). The exponent's bits buy range; the fraction's buy precision. The *gap* above 1 is $2^{-m}$.

Half precision, as its maker of tensor cores states it: "IEEE 754 standard defines the following 16-bit half-precision floating point format: 1 sign bit, 5 exponent bits, and 10 fractional bits. Exponent is encoded with 15 as the bias, resulting in $[-14, 15]$ exponent range (two exponent values, 0 and 31, are reserved for special values)." Maximum normalized, 65,504; minimum normalized, $2^{-14}$; minimum denormal, $2^{-24}$; "Half precision dynamic range, including denormals, is 40 powers of 2" (NVIDIA, "Train With Mixed Precision"). bfloat16, in PyTorch's table of types: "16-bit floating point, sometimes referred to as Brain floating point, S-E-M 1-8-7"; in the study by Intel's and Facebook's authors, "truncated full precision floating point values with 8 bits of mantissa and the dynamic range comparable to FP32" (its eight counts the implied leading bit; seven are stored), a format "first introduced as part of distributed training frameworks […] as a low precision storage format used to reduce communication volumes of weights and activations shared between compute nodes during distributed parallel training". The eight-bit pair, by its proposers: "E5M2 format follows the IEEE 754 conventions for exponent and special values and can be viewed as IEEE half precision with fewer mantissa bits (similar to how bfloat16 and TF32 can be viewed as IEEE single precision with fewer bits)"; "the dynamic range of E4M3 is extended by reclaiming most of the bit patterns used for special values" (Micikevicius and others, 2022).

| Format | Sign, exponent, fraction | Largest finite | Smallest normal | Smallest of all | Gap above 1 | Binades |
| --- | --- | --- | --- | --- | --- | --- |
| Single | 1, 8, 23 | $3.4028 \times 10^{38}$ | $2^{-126}$ | $2^{-149}$ | $2^{-23}$ | 277 |
| TF32 (a mode) | 1, 8, 10 | as single | as single | not stated | $2^{-10}$ |  |
| bfloat16 | 1, 8, 7 | $3.3895 \times 10^{38}$ | $2^{-126}$ | see caption | $2^{-7}$ |  |
| Half | 1, 5, 10 | 65,504 | $2^{-14}$ | $2^{-24}$ | $2^{-10}$ | 40 |
| FP8, E5M2 | 1, 5, 2 | 57,344 | $2^{-14}$ | $2^{-16}$ | $2^{-2}$ | 32 |
| FP8, E4M3 | 1, 4, 3 | 448 | $2^{-6}$ | $2^{-9}$ | $2^{-3}$ | 18 |
| FP4, E2M1 | 1, 2, 1 | 6 | 1 | 0.5 | 0.5 | 4 |

**Exhibit 11.1.** Seven formats, each built by lab 11c from its three widths and its bias and checked there against every value the sources print: half precision's against NVIDIA's guide, the eight-bit pair's against their proposers' Table 1, the four-bit format's against the microscaling specification's Table 5. TF32 is a mode of the tensor cores and not a format of storage (Chapter 7): the row is of its rounding. A binade is one power of two of range, subnormals included. No source read prints a gap; that column is the lab's. The smallest subnormal of bfloat16 is left out: the one table read that has the row marks it not applicable. That table, of Intel's and Facebook's authors, prints bfloat16's largest as $3.38 \times 10^{38}$, which is the figure above cut short and not rounded. The lab also decodes every encoding of the three small formats: E5M2 has 247 distinct finite values, two infinities and six NaNs; E4M3 has 253, no infinity and two NaNs; E2M1 has 15 and neither.

| Format | $a$ rounded | $b$ rounded | Their product | Relative error |
| --- | --- | --- | --- | --- |
| Single | 1.2345001 | 0.6789 | 0.83810209 | $4.6 \times 10^{-8}$ |
| TF32 | 1.234375 | 0.67871094 | 0.83778381 | $3.8 \times 10^{-4}$ |
| bfloat16 | 1.234375 | 0.6796875 | 0.83898926 | $1.1 \times 10^{-3}$ |
| Half | 1.234375 | 0.67871094 | 0.83778381 | $3.8 \times 10^{-4}$ |
| FP8, E5M2 | 1.25 | 0.625 | 0.78125 | $6.8 \times 10^{-2}$ |
| FP8, E4M3 | 1.25 | 0.6875 | 0.859375 | $2.5 \times 10^{-2}$ |
| FP4, E2M1 | 1 | 0.5 | 0.5 | $4.0 \times 10^{-1}$ |

**Exhibit 11.2.** One multiplication in each format (lab 11c): $a = 1.2345$, $b = 0.6789$, true product $0.83810205$; each input rounded to nearest, ties to even; the rounded inputs multiplied exactly, as a multiplier with a wider accumulator would. TF32 and half precision round these inputs alike, each keeping ten bits of fraction. One pair of numbers, an illustration and not a law; the lab does two more, and in one of them the product is past half precision's largest number while bfloat16 holds it.

### 11.2 Part Two — Half Precision in Training

"We introduce the key techniques for training with FP16 while still matching the model accuracy of FP32 training session: single-precision master weights and updates, loss-scaling, and accumulating FP16 products into FP32" (Narang, Micikevicius and others, 2018, §3). The paper's first page lists Narang first and marks the two as equal contributors; later papers cite it with Micikevicius first.

**The update lost at the addition.** "Another explanation is that the ratio of the weight value to the weight update is very large. In this case, even though the weight update is representable in FP16, it could still become zero when addition operation right-shifts it to align the binary point with the weight. This can happen when the magnitude of a normalized weight value is at least 2048 times larger that of the weight update." "Again, this effect can be counteracted by computing the update in FP32." The paper's other reason is the update itself too small to be written. Its evidence is one speech model of 215 million parameters: "we match FP32 training results when updating an FP32 master copy of weights after FP16 forward and backward passes, while updating FP16 weights results in 80% relative accuracy loss."

> **Proposition 11.2 (The update that vanishes).** In a format with $m$ fraction bits and rounding to nearest, ties to even, let $w$ be representable with $1 < w < 2$, or let $w = 1$ and $u > 0$. If $|u| < 2^{-(m+1)}$ then $w + u$ rounds to $w$. In half precision that is every update smaller than $2^{-11}$. Across half precision's normal range: no update is lost while the weight is less than 2,048 times larger; from 4,096 times larger every update is lost; between the two it depends on where the weight stands between its powers of two (lab 11d constructs each case).

*Proof.* The representable numbers in $[1, 2]$ are spaced $2^{-m}$ apart. A sum nearer to $w$ than to either neighbour, that is, with $|u|$ less than half the spacing, rounds to $w$. (Below 1 the spacing is half as wide, which is why $w = 1$ is taken only with $u > 0$.) ∎

| A weight of 1, an update of $10^{-4}$, ten thousand times | Half precision | bfloat16 | Single precision |
| --- | --- | --- | --- |
| The update, as held | $1.000166 \times 10^{-4}$ | $1.001358 \times 10^{-4}$ | $1.000000 \times 10^{-4}$ |
| Half the gap above 1 | $4.883 \times 10^{-4}$ | $3.906 \times 10^{-3}$ | $5.960 \times 10^{-8}$ |
| The weight at the end | 1.000000 | 1.000000 | 2.000166 |
| The smallest update that moves a weight of 1 | $4.8876 \times 10^{-4}$ | $3.9368 \times 10^{-3}$ | $5.9605 \times 10^{-8}$ |

**Exhibit 11.3.** Why a master copy (lab 11d). The true answer is 2. By the lab's enumeration of half precision, with the weight from 1 to 2: of the pairs in which the weight is less than 2,048 times the update, none loses the update; of those at 4,096 times and above, all do; between the two, about half; and at exactly 2,048 the update is lost only where the weight is a power of two. bfloat16, whose spacing near 1 is eight times half precision's, needs the master copy the more.

**The gradient lost to zero.** "FP16 exponent bias centers the range of normalized value exponents to $[-14, 15]$ while gradient values in practice tend to be dominated by small magnitudes (negative exponents). […] Note that much of the FP16 representable range was left unused, while many values were below the minimum representable range and became zeros. Scaling up the gradients will shift them to occupy more of the representable range and preserve values that are otherwise lost to zeros" (the paper, §3.2). PyTorch: "If the forward pass for a particular op has float16 inputs, the backward pass for that op will produce float16 gradients. Gradient values with small magnitudes may not be representable in float16. These values will flush to zero ("underflow"), so the update for the corresponding parameters will be lost."

> **Proposition 11.3 (Where half precision becomes zero).** Rounded to nearest, ties to even, a value of magnitude at most $2^{-25}$ becomes zero in half precision, and a value of magnitude between $2^{-25}$ and $2^{-24}$ becomes $2^{-24}$.

*Proof.* The smallest positive half-precision number is $2^{-24}$; its neighbour below is zero, and the midpoint is $2^{-25}$. At the midpoint the tie goes to the even neighbour, which is zero. ∎

The paper's sentence, "any value whose magnitude is smaller than $2^{-24}$ becomes zero in FP16", is right to within that factor of two.

**The scale.** "One efficient way to shift the gradient values into FP16-representable range is to scale the loss value computed in the forward pass, prior to starting back-propagation. By chain rule back-propagation ensures that all the gradient values are scaled by the same amount. This requires no extra operations during back-propagation and keeps the relevant gradient values from becoming zeros. Weight gradients must be unscaled before weight update to maintain the update magnitudes as in FP32 training." "There is no downside to choosing a large scaling factor as long as it does not cause overflow during back-propagation — overflows will result in infinities and NaNs in the weight gradients which will irreversibly damage the weights after an update."

> **Trace — Box 11.1: a gradient that becomes zero, and is rescued**
> One step of a backward pass as one multiplication, in half precision (lab 11d). A gradient $u = 10^{-5}$ arrives from above and is multiplied by a weight $w = 10^{-3}$; the true product is $10^{-8}$, under the $2^{-25} \approx 2.98 \times 10^{-8}$ of Proposition 11.3.
>
> 1. *Without a scale.* $u$ is held as $1.001358 \times 10^{-5}$, already a subnormal; $w$ as $1.000404 \times 10^{-3}$; their product, $1.001763 \times 10^{-8}$, is stored as zero.
> 1. *A scale of 8.* $8u$ is held as $7.998943 \times 10^{-5}$; times $w$, stored as $5.960464 \times 10^{-8}$, the smallest number there is; divided by 8 in single precision, $7.450581 \times 10^{-9}$. Recovered, and 25 parts in a hundred wrong.
> 1. *A scale of 128.* $9.778887 \times 10^{-9}$: 2.2 parts in a hundred wrong.
> 1. *A scale of 1,024.* $1.001172 \times 10^{-8}$: 0.12.
> 1. *A scale of 65,536.* $1.000444 \times 10^{-8}$: 0.04, which is half precision's own grain.
>
> The other wall: a scaled gradient rounds to infinity from 65,520, the midpoint between 65,504 and $2^{16}$. So a gradient fits under a scale $S$ while it is less than $65{,}520 / S$: under $65{,}536$, less than $0.99976$. From $2^{16}$ the scale must be halved once before a largest gradient of 1 fits, four times for 10, seven for 100, ten for 1,000.

| The paper's networks | Without a loss scale |
| --- | --- |
| Six image classifiers | matched single precision: the scale "was not required" |
| A generative network | "Qualitatively the outputs […] appear comparable"; "did not require loss-scaling" |
| Faster R-CNN; two translation networks | a little worse: 68.6 against 69.7 with it; "a slight degradation" |
| Multibox SSD | "diverges"; a factor of 8 "is sufficient to match the accuracy achieved with FP32 training" |
| bigLSTM | "diverges, compared with the FP32 training, after 300K iterations"; a factor of 128 |

**Exhibit 11.4.** Which networks needed the scale, by the paper (its §4; no transformer is among them; of its two speech models it does not say). "We trained a variety of networks with scaling factors ranging from 8 to 32K (many networks did not require a scaling factor)." The baseline and the mixed-precision runs were on different cards, and the paper reports accuracy and no time of training.

> **Remark 11.4 (Two makers on one fact).** NVIDIA: "FP16 dynamic range is sufficient for training, but gradients may have to be scaled to move them into the range to keep them from becoming zeros in FP16." The authors from Intel and Facebook: "the narrow dynamic range of half-precision floating point is not sufficient to represent error gradients during back propagation", and "The need for loss scaling can be avoided by using BFLOAT16 datatype." Each maker's chips implement the format it speaks for. PyTorch's pages tie its scaler to float16 and do not say, of a graphics processor, that bfloat16 needs none.

**The sum.** "To maintain model accuracy, we found that some networks require that FP16 vector dot-product accumulates the partial products into an FP32 value, which is converted to FP16 before writing to memory." "Large reductions (sums across elements of a vector) should be carried out in FP32. Such reductions mostly come up in batch-normalization layers when accumulating statistics and softmax layers. Both of the layer types in our implementations still read and write FP16 tensors from memory, performing the arithmetic in FP32. This did not slow down the training process since these layers are memory-bandwidth limited and not sensitive to arithmetic speed." The wider arithmetic is free there because the bytes moved are still two a number. In the tensor cores' own interface half precision may accumulate in half or in single, and bfloat16 only in single (Chapter 7).

### 11.3 Part Three — The Scale That Finds Itself

The paper's scales were constants; "automating loss-scaling factor selection" is its future work.

> **Model — Box 11.2: the scale that finds itself, as NVIDIA's guide prints it**
> From "Train With Mixed Precision", §2.3.2 (a page last updated in 2023).
>
> 1. "Maintain a primary copy of weights in FP32."
> 1. "Initialize S to a large value."
> 1. "For each iteration:" "Make an FP16 copy of the weights." "Forward propagation (FP16 weights and activations)." "Multiply the resulting loss with the scaling factor S." "Backward propagation (FP16 weights, activations, and their gradients)." "If there is an Inf or NaN in weight gradients: Reduce S. Skip the weight update and move to the next iteration." "Multiply the weight gradient with 1/S." "Complete the weight update (including gradient clipping, etc.)." "If there hasn't been an Inf or NaN in the last N iterations, increase S."
>
> "We successfully trained networks with N = 2000, increasing scaling factor by 2, decreasing scaling factor by 0.5 many other settings are valid as well." PyTorch's scaler has the same three as its defaults (`growth_interval=2000`, `growth_factor=2.0`, `backoff_factor=0.5`) and begins at `init_scale=2.**16`; its documentation: "The scale factor often causes infs/NaNs to appear in gradients for the first few iterations as its value calibrates."

> **Kernel — Box 11.3: the scale's own kernel**
> PyTorch, `aten/src/ATen/native/cuda/AmpKernels.cu` at tag v2.15.0: the kernel that updates the scale, whole, and its launch.
>
> ```cuda
> // amp_update_scale_cuda_kernel is launched with a single thread to compute the new scale.
> // The scale factor is maintained and updated on the GPU to avoid synchronization.
> __global__ void amp_update_scale_cuda_kernel(float* current_scale,
>                                              int* growth_tracker,
>                                              const float* found_inf,
>                                              double growth_factor,
>                                              double backoff_factor,
>                                              int growth_interval)
> {
>   if (*found_inf) {
>     *current_scale = (*current_scale)*backoff_factor;
>     *growth_tracker = 0;
>   } else {
>     // Entering this branch means we just carried out a successful step,
>     // so growth_tracker is incremented before comparing to growth_interval.
>     auto successful = (*growth_tracker) + 1;
>     if (successful == growth_interval) {
>       auto new_scale = static_cast<float>((*current_scale)*growth_factor);
>       // Do not grow the scale past fp32 bounds to inf.
>       if (isfinite_ensure_cuda_math(new_scale)) {
>           *current_scale = new_scale;
>       }
>       *growth_tracker = 0;
>     } else {
>       *growth_tracker = successful;
>     }
>   }
> }
> ```
>
> Its launch, in the same file, the first line of the call:
>
> ```cuda
>   amp_update_scale_cuda_kernel<<<1, 1, 0, at::cuda::getCurrentCUDAStream()>>>(
> ```
>
> a grid of one block of one thread, on the current stream. The examining of the gradients is another kernel of the same file, elementwise over every gradient (the body of its function, in part):
>
> ```cuda
> if (!isfinite_ensure_cuda_math(val)) {
>   *found_inf_ptr = 1.f;
> }
> // Every thread accesses inv_scale, but it will hit in cache.
> const auto inv_scale_val = *inv_scale_ptr;
> return static_cast<opmath_t>(inv_scale_val == 1.f ? val : val * inv_scale_val);
> ```
>
> The update of the scale does not ask the host (Chapter 4): the scale stays on the device. The flag is another matter. On the scaler's ordinary path it is brought to the host once a step (`.item()`, in the scaler's Python), to decide whether the optimizer's step is taken; a fused optimizer may be handed it as a tensor instead, and by a comment in the same source may "unscale gradients before updating parameters in the fused kernel". The examining is one read and one write of four bytes for every gradient: eight bytes a weight added to the step's bill (Chapter 9), by this volume's count, where the optimizer does not do it in its own kernel. By request there are four more: every thread asks for the one reciprocal of the scale, which the kernel's own comment expects a cache to serve and a count by request cannot know (Exhibit 11.13 meets the same thing).

| The scaler as a state machine, PyTorch's defaults | What the run shows |
| --- | --- |
| The start | $2^{16}$ |
| Steps 0 and 1, at a largest gradient of 3 | overflow, skipped: $2^{15}$, then $2^{14}$ |
| Steps 50 and 1,051, a spike in each | skipped: $2^{13}$, then $2^{12}$ |
| From steps 3,052 and 5,052, after 2,000 clean steps each | doubled: $2^{13}$, then $2^{14}$ |
| Four more spikes, to step 8,648 | skipped, each: down to $2^{10}$ |
| In all, of 10,000 steps | 8 skipped |
| Gradients lost to zero, of the lab's distribution | a third with no scale; a quarter with a constant 8; none to 7 parts in a hundred with the scale as it stood |

**Exhibit 11.5.** The scale's history on a stream of gradients of the lab's own making (lab 11d, which transcribes the kernel of Box 11.3 twice and compares). The stream is a largest gradient drifting between about 1 and 8, with a spike of 64 times that once in some 1,500 steps. The scale finds the upper wall by overflowing; a run of 1,999 clean steps leaves it where it was and one of 2,000 doubles it; and it can fall below one, as PyTorch's page warns ("our GradScaler does NOT make this guarantee"): fed a largest gradient of a million at every step it settles, after twenty skipped steps, at $2^{-4}$. A skipped step's forward and backward passes were done and thrown away.

| Under autocast, on CUDA | Operations, as PyTorch's page lists them (in part) |
| --- | --- |
| Run in float16 | `matmul`, `mm`, `bmm`, `linear`, `conv1d`, `conv2d`, `conv3d`, the recurrent cells, and others |
| Run in float32 | `softmax`, `log_softmax`, `layer_norm`, `group_norm`, `cross_entropy`, `exp`, `log`, `pow`, `sum`, `prod`, `cumsum`, `norm`, and others |

**Exhibit 11.6.** Which operation runs in which format (PyTorch 2.15, "Automatic Mixed Precision package"; two of the page's three lists, abridged; the third is of operations that take the widest type among their inputs). "Ops not listed below do not go through autocasting. They run in the type defined by their inputs." "You should not call `half()` or `bfloat16()` on your model(s) or inputs when using autocasting." And in the scaler's source, of a parameter whose gradient is float16: `raise ValueError("Attempting to unscale FP16 gradients.")`.

> **Remark 11.5 (Chapter 9 corrected: what is two bytes and what is four).** Chapter 9 said that under mixed precision "the kept activations are two bytes a number, and everything that stands is four". The second half is now firm: the model is not converted, and the scaler refuses a half-precision parameter gradient, so weights, their gradients and the optimizer's state are single precision. The first half is too wide: it is the outputs of the operations of Exhibit 11.6's first row that are two bytes, and of any unlisted operation fed by them; those of a softmax or a layer normalization run as an operation of its own are four (a fused attention kernel, which keeps neither scores nor weights, is on neither list, and the page does not say in what it runs). No page says either; both are this volume's reading. The paper's own scheme differs from PyTorch's: there a half-precision copy of the weights is made each step and the weights' gradients are half precision (PyTorch's autocast has a "weight cache", by a parameter of that name; what it holds, and for how long, was not read), so that the weights take "50%" more memory than in single-precision training, while "the overall memory consumption for training deep neural networks is roughly halved" because "memory consumption is dominated by activations". Where the optimizer's state dominates (Chapter 9), nothing of it is halved.

| Chapter 9's layer and model | Single precision | Mixed, as PyTorch documents it |
| --- | --- | --- |
| The layer's kept input (4,096 wide, 65,536 tokens) | 1,024 MiB | 512 MiB |
| The layer's weights | 64 MiB | 64 MiB |
| A billion weights under Adam: weights and two moments, standing | 12 GB | 12 GB |
| The same, at the optimizer's step, with the gradients | 16 GB | 16 GB |
| The step's traffic in the optimizer, a weight | 28 bytes | 36 bytes |

**Exhibit 11.7.** What mixed precision halves and what it does not (lab 11d): the kept activations of the multiplications, and nothing that stands. The last row is Adam's 28 bytes (Chapter 9) and the 8 of the scaler's examining where that is a pass of its own, which the lab counts by walking the kernel's own lines of Box 11.3 over a memory that counts. In the paper's scheme, with its half-precision copy of the weights and half-precision gradients, 14 GB stand and 16 are wanted at the step.

**Exhibit 11.8.** *Awaiting the device run.* Lab 11a puts mixed precision to PyTorch as its pages document it. A stack of four linear layers is trained to match a teacher, its loss multiplied by a constant that the lab does not type but chooses from a measurement: one pass in single precision reads the gradient arriving at each linear layer's output, and the constant is the largest power of two that puts the largest of them at or below $2^{-26}$. The same seeded training is then run four ways by one loop: in single precision; under autocast to half precision with the scaler disabled; with the scaler at its defaults; under autocast to bfloat16 with no scaler. It asserts that the reference is what it is called (its output is single precision); that the scaled run's parameters stand within a twentieth of the distance the reference travelled, and that the comparison bites (the scale put into the loss and never taken out stands outside it, or is not a number); that every parameter's gradient is single precision under autocast; and, in a run with one loss made enormous at a known step, that the step is skipped, every parameter unchanged in every bit, and the scale exactly halved. It expects, each derived: the types of Exhibit 11.6; that the run without the scale has every gradient exactly zero and does not learn at all, which is no divergence; that bfloat16 loses fewer to zero than that run, its share reported beside single precision's; and neither a halving nor a doubling of the scale in the main run, which is shorter than the growth interval. It reports peak memory, single against mixed, to set beside Exhibit 11.7. What it uses of PyTorch beyond the pages read here is marked unverified in its docstring.

### 11.4 Part Four — Eight Bits

|  | E4M3 | E5M2 |
| --- | --- | --- |
| Exponent bias | 7 | 15 |
| Infinities | none | yes |
| Largest normal | $1.75 \times 2^{8} = 448$ | $1.75 \times 2^{15} = 57{,}344$ |
| Smallest normal | $2^{-6}$ | $2^{-14}$ |
| Smallest subnormal | $2^{-9}$ | $2^{-16}$ |
| Recommended for | weights and activations | gradients |

**Exhibit 11.9.** The eight-bit floats, after Table 1 of Micikevicius and others, "FP8 Formats for Deep Learning" (2022; authors of NVIDIA, Arm and Intel), who propose "an 8-bit floating point (FP8) binary interchange format consisting of two encodings". The paper credits earlier eight-bit floats to others; what it proposes is the pair of encodings agreed among three makers.

**The scaling factor, and saturation.** "It is expected that mathematical operations on FP8 inputs will produce outputs in higher precision". "Higher precision values need to be multiplied with a scaling factor prior to their casting to FP8 in order to move them into a range that better overlaps with the representable range of a corresponding FP8 format. This is very similar to the purpose loss-scaling serves in mixed-precision training with FP16". "Values that overflow are then saturated to the maximum representable value." "For matrix multiplications, unscaling is applied once per dot-product, thus amortized by many multiply-accumulates with FP8 inputs."

**The arrangement of its results.** For inference the paper reports quantization after training: on a model for answering questions, in its Table 5, the score in sixteen bits was 88.19, in its own eight-bit integers 76.89, and in E4M3 88.09. "Training experiments were carried out with simulated FP8 — tensor values were clipped to only those that could be represented in FP8 (including the scaling factor application and saturation). […] Arithmetic was carried out using the wider representation". No card is named in the paper and no speed reported. That Hopper's tensor cores multiply in the format is NVIDIA's own statement elsewhere: "FP8 halves data storage requirements and doubles throughput compared to FP16 or BF16."

> **Model — Box 11.4: an eight-bit integer with a scale**
> NVIDIA, TensorRT-LLM at tag v0.21.0, "Numerical Precision". "Given a floating-point number `x` and a floating-point scaling factor `s`, TensorRT-LLM implements INT8 quantization as:" the first line below. "Given an INT8 number `q` and a floating-point scaling factor `s`, TensorRT-LLM implements INT8 dequantization to the floating-point (FP) type as:" the second.
>
> ```cuda
> q = int8.satfinite(x * s)
> x = static_cast<FP>(q) * s
> ```
>
> The page uses one letter for both scales; one is the reciprocal of the other. A scale may be per tensor, per token or per channel. "INT4 and INT8 Weight-Only (W4A16 and W8A16)": "The INT4 and INT8 Weight-Only techniques consist in quantizing the weights of a model and dequantizing those weights on-the-fly in linear layers (Matmuls). The activations are encoded using floating-point values (FP16 or BF16)." The same page has "INT8 SmoothQuant (W8A8)", "a method to run inference using INT8 for both activations and weights".

**Chapter 8's two techniques.** "With FP8 (e4m3) format, one only uses 3 bits to store the mantissa and 4 bits for the exponent. This results in higher numerical error than FP16/BF16. Moreover, large models typically have outlier values that are much larger in magnitude than most other values, making quantization difficult." "Block quantization: we keep one scalar per block, so that for each of Q, K, V we split the tensor into blocks […] and quantize them separately." "Incoherent processing: to even out outliers, we multiply Q and K with a random orthogonal matrix M before quantizing to FP8. Since M is orthogonal, $MM^{\top} = I$ and so $(QM)(KM)^{\top} = QK^{\top}$, i.e., multiplying both Q and K with M does not change the attention output. This serves to "spread out" the outliers since each entry of QM or KM is a random sum of entries of Q or K, thus reducing quantization error" (Shah and others, FlashAttention-3).

| Attention's output, root-mean-square error |  |
| --- | --- |
| A baseline in sixteen bits | $3.2 \times 10^{-4}$ |
| FlashAttention-3 in sixteen bits | $1.9 \times 10^{-4}$ |
| A baseline in eight bits | $2.4 \times 10^{-2}$ |
| FlashAttention-3 in eight bits, both techniques | $9.1 \times 10^{-3}$ |
| Without block quantization | $9.3 \times 10^{-3}$ |
| Without incoherent processing | $2.4 \times 10^{-2}$ |

**Exhibit 11.10.** Shah and others, Table 3, "Numerical error comparisons in FP16 and FP8 (e4m3)": entries drawn as $N(0, 1) + N(0, 100) \cdot \mathrm{Bernoulli}(0.001)$, synthetic numbers with planted outliers and not a model. By the table nearly all of the gain is incoherent processing; and with both techniques the eight-bit error is 48 times the sixteen-bit kernel's, by this volume's division.

### 11.5 Part Five — Stored In, Multiplied In

> **Definition 11.6 (Native).** No source read defines a *native kernel* for a format. This volume's: a kernel is native to a format when its multiplications take the numbers as they are stored and apply any scale once to a sum, not once to each number; and it is native to the hardware also when the multiplier units accept that format.

| Maker | What its page or source says of a format without a kernel |
| --- | --- |
| TensorRT-LLM, weights | "dequantizing those weights on-the-fly in linear layers (Matmuls). The activations are encoded using floating-point values (FP16 or BF16)." |
| TensorRT-LLM, the cache | the decode kernel "performs dequantization and quantization"; compute type "FP16 / BF16", cache "FP16 / BF16 / FP8 / INT8" |
| TensorRT, version 10 (archived) | "TensorRT will still choose a higher-precision kernel if it results in a lower runtime or if no low-precision implementation exists." |
| vLLM's old kernel | each vector converted on read; into bfloat16 by way of half and single: "there is no direct convert function from fp8 to bf16" |
| vLLM now | "When using the Flash Attention 3 backend with FP8 KV cache, attention operations are also performed in the quantized (FP8) domain." |
| FlashInfer | "the query and output remain in fp16, while the KV-Cache is stored in fp8" |
| bitsandbytes, four bits | "# 1. Dequantize # 2. MatmulnN"; a kernel of its own only for a single vector |
| PyTorch | eight- and four-bit floats are "shell" types: multiplication "only on a case by case basis, depending on maturity and presence of hardware accelerated kernels and established use cases" |

**Exhibit 11.11.** What happens without a native kernel, maker by maker. TensorRT's sentence is from documentation its maker has archived and was read in selected sentences; it mentions no warning, while of a request made layer by layer the same page says "it issues a warning and uses the fastest available implementation". The present documentation says "Weak typing was removed in 11.0", and what the present builder does instead was not read. The common answer is this volume's: the format is a way of holding and moving numbers, and the arithmetic is done in the nearest format that has a kernel, after a conversion.

> **Proposition 11.7 (The bill of a stored format).** Let weights be stored at $s$ bytes and multiplied at $c > s$ bytes a number, there being no kernel for the stored format. Converted inside the kernel, on the way to the multiplier, each weight moves $s$ bytes from global memory and is multiplied at the rate of the wider format. Converted first to a full copy, each weight moves $s + 2c$ bytes: it is read, the copy is written, and the copy is read.

> **Remark 11.8 (What the proposition counts).** The proposition counts the weights' own bytes, at one use of them. A kernel asks memory for more than its weights (Exhibit 11.13), and a copy is written once however often it is read. Read $B$ times, the copy costs $(s + c)/B + c$ bytes a weight a use: the two-step way draws level with weights kept in the wider format as $B$ grows, and never passes them. What it cannot recover is the room: the copy stands in memory beside the weights it was made from.

| Eight billion weights, read once a token | Bytes | H100, tokens a second at most | H200 |
| --- | --- | --- | --- |
| Single precision, 32 bits | 32 GB | 105 | 150 |
| Half precision or bfloat16, 16 bits | 16 GB | 209 | 300 |
| Eight bits | 8 GB | 419 | 600 |
| NVFP4 with its scales, 4.5 bits | 4.5 GB | 744 | 1,067 |
| MXFP4 with its scales, 4.25 bits | 4.25 GB | 788 | 1,129 |

**Exhibit 11.12.** Chapter 2's envelope at each size (lab 11c): bytes over the printed bandwidth, a bound and no prediction, and the same whether the smaller format is multiplied natively or converted in the kernel. A step that waits for arithmetic gains nothing from the second: its ceiling is the multiplier's rate in the wider format, where it was. Neither card multiplies in four bits; the last two rows are bytes over two older cards' bandwidth and no more.

**The one measurement read.** Ye and others' Table 8 has one engine with two backends at "a fixed request rate of 16": the median time between tokens with its default backend was 10.42 ms with the cache in bfloat16 and 12.56 ms with it in E4M3; with FlashInfer, 10.63 and 10.92. The model and the card are not stated. The authors' sentence is that FlashInfer reduces the time between tokens by about 13 parts in a hundred with the eight-bit cache, which is against the default backend with the same cache; the table also shows the smaller cache no faster than the larger with either backend. It is a table of latency under a fixed load, of a cache and not of weights, and the authors give no cause but "heavy Python overhead […] at host side".

> **Kernel — Box 11.5: dequantize, then multiply**
> bitsandbytes at tag 0.45.0, `bitsandbytes/autograd/_functions.py`: the forward method for a four-bit weight, and part of the function that chooses.
>
> ```python
>         # 1. Dequantize
>         # 2. MatmulnN
>         output = torch.nn.functional.linear(A, F.dequantize_4bit(B, quant_state).to(A.dtype).t(), bias)
> ```
>
> ```python
>     if A.numel() == A.shape[-1] and A.requires_grad == False:
>         if A.shape[-1] % quant_state.blocksize != 0:
>             warn(
>                 f"Some matrices hidden dimension is not a multiple of {quant_state.blocksize} and efficient inference kernels are not supported for these (slow). Matrix input size found: {A.shape}",
>             )
>             return MatMul4Bit.apply(A, B, out, bias, quant_state)
>         else:
>             out = F.gemv_4bit(A, B.t(), out, state=quant_state)
>             if bias is not None:
>                 out += bias
>             return out
>     else:
>         return MatMul4Bit.apply(A, B, out, bias, quant_state)
> ```
>
> The library's four-bit format is its own and not E2M1. A kernel of the format's own exists for one vector whose length suits it. For one vector whose length does not, the fallback is announced. For more than one vector it is taken without a word. The library's documentation separates the two types itself: "Change the data type from float32 (the default value) to bf16 in BitsAndBytesConfig to speedup computation."

> **Kernel — Box 11.6: stored in eight, multiplied in thirty-two**
> The kernels of lab 11b, their comments abridged. A product $y = Wx$ of $R$ rows by $C$ columns for $B$ vectors, the weights eight-bit integers with one scale a row, held as its reciprocal. One thread block to a row and a vector; its `NT` threads stride the columns, and the row's sum is reduced through shared memory in the tree of Chapter 6. The first kernel is printed as it is compiled by default; the lab compiles it a second way, with the scale applied to every weight.
>
> ```cuda
> extern "C" __global__
> void matvec_q_on_the_fly(const signed char* Wq, const float* scale_inv, const float* x, float* y, int R, int C)
> {
>     __shared__ float red[NT];
>     const int t = threadIdx.x, r = blockIdx.x, b = blockIdx.y;
>     const long long row = (long long)r * C, vec = (long long)b * C;
>     float sum = 0.0f;
>     for (int c = t; c < C; c += NT)
>         sum += (float)Wq[row + c] * x[vec + c];     // one byte asked of memory
>
>     red[t] = sum;
>     __syncthreads();
>     for (int s = NT / 2; s > 0; s >>= 1) {
>         if (t < s) red[t] += red[t + s];
>         __syncthreads();
>     }
>
>     if (t == 0) y[(long long)b * R + r] = red[0] * scale_inv[r];   // once a row
> }
> ```
>
> The weight is converted in a register and written nowhere. The careless way is two kernels: this one, which writes a whole copy in single precision, one thread block to a row, and then the ordinary product on the copy.
>
> ```cuda
> extern "C" __global__
> void dequantize(const signed char* Wq, const float* scale_inv, float* W_out, int R, int C)
> {
>     const int t = threadIdx.x, r = blockIdx.x;
>     if (r < R) {
>         const long long row = (long long)r * C;
>         const float s = scale_inv[r];
>         for (int c = t; c < C; c += NT)
>             W_out[row + c] = (float)Wq[row + c] * s;    // 1 byte read, 4 written
>     }
> }
> ```
>
> The launches, from the lab's driver (CuPy): a grid, a block, the arguments.
>
> ```python
> kernel[form]((rows, vectors), (threads,), (on['Wq'], on['scale_inv'], on['x'], out, nr, nc))
> kernel[form]((rows,), (threads,), (on['Wq'], on['scale_inv'], out, nr, nc))
> ```

| One product, 4,096 by 4,096 | Vectors | The weights' bytes | Bytes by request | Over the baseline | Operations |
| --- | --- | --- | --- | --- | --- |
| Single precision, the baseline | 1 | 4.00 | 8.00 | 1.00 | 2.00 |
| Eight bits, in the kernel | 1 | 1.00 | 5.00 | 0.63 | 2.00 |
| The same, scale every weight | 1 | 1.00 | 5.13 | 0.64 | 3.00 |
| Eight bits, dequantized first | 1 | 9.00 | 13.13 | 1.64 | 3.00 |
| Single precision, the baseline | 16 | 4.00 | 8.00 | 1.00 | 2.00 |
| Eight bits, in the kernel | 16 | 1.00 | 5.00 | 0.63 | 2.00 |
| The same, scale every weight | 16 | 1.00 | 5.13 | 0.64 | 3.00 |
| Eight bits, dequantized first | 16 | 4.31 | 8.32 | 1.04 | 2.06 |

**Exhibit 11.13.** The bill by request of the kernels of Box 11.6, a weight, a vector, derived by lab 11b from their source as compiled; it needs no device. The weights' bytes are Proposition 11.7's: 4, 1 and $1 + 2 \times 4 = 9$. By request there are four more, for the kernel asks for a number of the vector at every weight. The vector is $C$ numbers, which a cache may serve, and a count by request cannot know: the ratio that time should follow lies between the two columns. The conversion of an integer is not counted among the operations. What stands in memory for this layer, computed: 64 MiB in single precision; 16.02 in eight bits with its scales, at every moment; and for the two-step way 80.02 at the moment of use, more than the baseline holds.

**Exhibit 11.14.** *Awaiting the device run.* Lab 11b runs the product the four ways of Exhibit 11.13, for one vector and for sixteen. The weights are quantized on the host with six rows made on purpose: one of nothing, one with a scale of exactly one, two that saturate, two with a poor scale. It asserts each way within a derived bound of the host's double precision on what the kernel was handed, so that the arithmetic is judged apart from the quantization; that the row of nothing gives exactly nothing; that one weight changed on the device moves its own row out of the bound and no other row in any bit; that nothing is written outside the outputs and the copy; and that every row that did not saturate is within half a step a weight of the product on the original weights. It expects the conversion in the kernel not slower than the baseline, and dequantizing first slower than both; it reports the rest. Then a fallback, found: a dispatcher of the lab's own, after `matmul_4bit` of Box 11.5, takes the kernel of Box 11.6 for one vector whose length 64 divides and otherwise dequantizes first, with a warning in one case and without a word in the other. The lab asserts that the announced one is found by its warning, and the quiet ones by no message but by the memory the pool holds after the call, a whole single-precision copy more, and by the bytes by request of the kernels launched.

### 11.6 Part Six — Four

"FP4 implementations must adhere to the table below, with support for subnormals. No encodings are reserved for Inf or NaN in FP4." Exponent bias 1; largest normal $\pm 6.0$; smallest normal $\pm 1.0$; subnormal $\pm 0.5$ (the microscaling specification, Table 5): the magnitudes are 0, 0.5, 1, 1.5, 2, 3, 4 and 6, as NVIDIA's own account of the format lists them.

"An MX-compliant format is characterized by three components: Scale (X) data type / encoding; Private elements ($P_i$) data type / encoding; Scaling block size ($k$)". "The scale factor X is shared across all $k$ elements." "Therefore, each block of $k$ elements can be encoded in $(w + kd)$ bits."

| Format | Element | Block | Scale | Bits a value |
| --- | --- | --- | --- | --- |
| MXFP8 | FP8 (E5M2 or E4M3) | 32 | E8M0, a power of two | 8.25 |
| MXFP6 | FP6 (E3M2 or E2M3) | 32 | E8M0 | 6.25 |
| MXFP4 | FP4 (E2M1) | 32 | E8M0 | 4.25 |
| NVFP4 | FP4 (E2M1) | 16 | FP8 (E4M3), and one FP32 scale a tensor | 4.5 |

**Exhibit 11.15.** Block-scaled formats: the first three rows from the Open Compute Project's "Microscaling Formats (MX) Specification", version 1.0 (2023), Table 1; the last from NVIDIA's account of its own format (2025): "a fine-grained E4M3 scaling factor to each 16-value micro-block […] while also leveraging a second-level FP32 scalar applied per tensor". The last column is $d + w/k$, this volume's sum. NVIDIA is among the specification's authors and calls MXFP4 the "predecessor" of its own.

**A kernel for a block-scaled format.** "The dot product of two MX-compliant format vectors […] of length $k$ is a scalar number C. The following semantics must be minimally supported:" $C = X^{(A)} X^{(B)} \sum_{i=1}^{k} P_i^{(A)} P_i^{(B)}$. "By factoring out the shared scales, the dot product reduction only computes on the elements." NVIDIA: "NVIDIA Blackwell fifth-generation Tensor Core architecture implements NVFP4 and can automatically handle the microscaled FP4 data including the grouping of elements, dynamic scaling, and 4-bit matrix operations." No rate for one such card and no bandwidth was read: no roofline is drawn here for it.

| A block of four-bit weights with its scale | Error, of the block's largest | Bits a value |
| --- | --- | --- |
| MXFP4, one block of 32, as drawn | 4.0% | 4.25 |
| Two blocks of 16, each with a scale in E4M3 | 3.9% | 4.5 |
| MXFP4, the same 32 with one outlier | 3.3%; 17 of 32 rounded to zero | 4.25 |
| Two blocks of 16, with the outlier | 1.6% | 4.5 |

**Exhibit 11.16.** Four bits with a block scale, on 32 weights of the lab's own invention (lab 11c; root-mean-square error, as a share of the largest weight): the specification's rule for the scale, and a scale in E4M3 chosen by a rule that is the lab's, NVIDIA's account giving none that was read. With the outlier, a value twelve times its neighbours' spread, the sixteen that do not share its block keep their own scale. One draw, an illustration: it shows which way a finer scale and a smaller block push. The lab also forms the dot product of two such vectors from the stored four-bit codes alone, as integers, with the scales applied once, and checks it equal to the dot product of the decoded values.

### 11.7 The Bill

> **The Bill — Box 11.7: a format**
> *Gives up.* Half precision: range, 40 powers of two. bfloat16: three bits of precision. Eight bits: both; a scale goes with every array. Four bits: all but eight magnitudes; a scale goes with every block. *Training.* Kept activations of the multiplications at two bytes; weights, gradients and optimizer state at four; eight bytes a weight a step to examine and unscale. *Inference, without a native kernel.* Held: $s$ bytes where there were $c$. Moved: $s$, if converted in the kernel; $s + 2c$, if converted to a copy first. Computed: at the wider format's rate. *With one.* The scale applied once to a sum.

Stored in is one question; multiplied in is another. A smaller format gives up range or precision or both, and each loss has its remedy: for the update lost at the addition, a master copy; for the gradient lost to zero, a scale on the loss, which finds its own level and lives on the device; for the eight-bit number, a scale with every array; for the four-bit number, a scale with every block. Where an engine has no kernel for a format, the format is storage, and the arithmetic is the wider format's after a conversion: nearly everything to a step that waits for bytes, and nothing to one that waits for arithmetic.

**The register.** *Debts paid*: the formats and what each costs (Chapter 7); the eight-bit format on the tensor cores and its two techniques (Chapter 8); what is two bytes and what is four under mixed precision, with a correction (Chapter 9); the weight stored in eight bits (Chapter 10's question). *Debts issued*: where a step's time went, and who writes kernels now (Chapter 12's question). *The audio chapter*: 5,761 spoken words. *The Bench*: labs 11a (the scale that finds itself; it needs PyTorch) and 11b (stored in eight) are device labs, authored and unverified — Exhibits 11.8 and 11.14 await them; labs 11c (seven formats) and 11d (two ways to lose a gradient) are pencil labs, run.

### 11.8 Problems

#### Tier I

> **Problem 11.1 (Reading a format).** (a) In half precision, what number has sign 0, exponent field 01111 and fraction 1000000000? (b) What is the next number above it? (c) In E4M3, what is the largest finite number, and which bit pattern is the one left for NaN? (d) List every magnitude E2M1 can hold.

> **Problem 11.2 (Bits a value).** A layer of $4096 \times 4096$ weights. How many bytes does it take (a) in half precision; (b) in E4M3 with one scale for the layer; (c) in MXFP4; (d) in NVFP4?

> **Problem 11.3 (The walls).** In half precision, with a loss scale $S$: (a) what is the largest gradient that does not overflow when $S = 65{,}536$? (b) The largest gradient of a step is 10. How many halvings from $65{,}536$ before a step is not skipped? (c) With that scale, what is the smallest true gradient that does not become zero?

#### Tier II

> **Problem 11.4 (Sabotage: the master copy removed).** Mixed precision is set up with the update applied to the half-precision weights themselves. A weight stands at 1; its updates are each $10^{-4}$, all of one sign. (a) What is the weight after ten thousand steps? (b) What is the smallest update that would have moved it? (c) The same weight stands at 0.001. Does the update of $10^{-4}$ move it now, and what does that say about which weights the sabotage harms? (d) Would bfloat16 have fared better or worse at (a)?

> **Problem 11.5 (Two bytes or four).** Under autocast, by Exhibit 11.6: say which format each of these is kept in for the backward pass. (a) The output of a linear layer. (b) The output of a layer normalization. (c) The output of a softmax. (d) The weights of the linear layer. (e) The gradient of those weights. (f) Adam's two moments for them.

> **Problem 11.6 (Dequantize first).** Weights are stored in four bits and multiplied in bfloat16, by a library that writes a full copy before it multiplies (Box 11.5). (a) How many bytes a weight are moved, by Proposition 11.7? (b) How many if the weights had been stored in bfloat16? (c) What did the four-bit format save, and what did it cost?

#### Tier III

> **Problem 11.7 (The rotation ($\ast$)).** (a) Show that $(QM)(KM)^{\top} = QK^{\top}$ when $M$ is orthogonal. (b) A row of $d = 64$ numbers has one entry equal to 64 and the rest zero. $M$ is a Hadamard matrix scaled to be orthogonal, every entry $\pm 1/8$. What are the entries of the row after multiplying by $M$? (c) The row is to be quantized with one scale to an integer of 127 steps a side. Compare the step, relative to a typical entry, before and after. (d) Why must the same $M$ be used for the queries and the keys?

> **Problem 11.8 (A scale for a block ($\ast$)).** Sixteen weights are to be stored in E2M1 with one scale. Fifteen lie between $-0.01$ and $0.01$; one is 0.6. (a) With the scale chosen to put 0.6 on the largest magnitude, 6, what do the fifteen become? (b) With the same sixteen in two blocks of eight, the large one in the first, what happens in the second? (c) What does this say for small blocks, and what do small blocks cost?

### 11.9 Hints

> **Hint (Problem 11.1).** Definition 11.1; half precision's bias is 15. Exhibit 11.9.

> **Hint (Problem 11.2).** Exhibit 11.15's last column.

> **Hint (Problem 11.3).** The largest half-precision number is 65,504; Proposition 11.3.

> **Hint (Problem 11.4).** Proposition 11.2; the spacing is in proportion to the weight.

> **Hint (Problem 11.5).** An operation's output is in the format the operation ran in; the model is not converted.

> **Hint (Problem 11.6).** $s = 1/2$ and $c = 2$.

> **Hint (Problem 11.7).** $M M^{\top} = I$. Each new entry is a sum of the old entries with signs, over 8.

> **Hint (Problem 11.8).** The scale is 0.1; E2M1's smallest magnitude above zero is 0.5.

### 11.10 Solutions

> **Solution (Problem 11.1).** (a) The exponent field is 15, so the exponent is $15 - 15 = 0$; the fraction is $512/1024$: the number is $1.5$. (b) $1.5 + 2^{-10} = 1.5009765625$. (c) $1.75 \times 2^{8} = 448$. The one pattern kept for NaN is exponent 1111 with fraction 111; in a format built to IEEE's convention every pattern with that exponent would have been an infinity or a NaN, and E4M3 gives the other seven to numbers. (d) 0, 0.5, 1, 1.5, 2, 3, 4, 6.

> **Solution (Problem 11.2).** There are $16{,}777{,}216$ weights. (a) $33{,}554{,}432$ bytes. (b) $16{,}777{,}216$, and a scale. (c) At 4.25 bits: $8{,}912{,}896$ bytes. (d) At 4.5 bits: $9{,}437{,}184$ bytes, and one scale for the tensor.

> **Solution (Problem 11.3).** (a) A scaled gradient rounds to infinity from $65{,}520$, the midpoint between $65{,}504$ and $2^{16}$ (the tie goes to the even neighbour, which is infinity). So the wall is $65{,}520 / 65{,}536 = 0.99976$: a gradient of magnitude one overflows the starting scale. (b) The scale must satisfy $10\,S < 65{,}520$, so $S \le 6{,}551$: the largest power of two is 4,096, which is four halvings. (c) A scaled gradient must exceed $2^{-25}$: a true gradient above $2^{-25}/4096 = 2^{-37}$, about $7 \times 10^{-12}$.

> **Solution (Problem 11.4).** (a) Still 1: each update is below half the spacing at 1, which is $2^{-11} \approx 4.9 \times 10^{-4}$, and is lost at the addition (lab 11d shows it). (b) An update above $2^{-11}$; one exactly at it goes to the even neighbour, which is 1. (c) Yes. Near 0.001 the spacing is about a thousand times finer, and $10^{-4}$ is many steps. The sabotage harms large weights with small updates; the paper's speech model, trained so, ended with "80% relative accuracy loss". (d) Worse: its spacing at 1 is $2^{-7}$, and an update must exceed $2^{-8} \approx 3.9 \times 10^{-3}$ to move the weight.

> **Solution (Problem 11.5).** (a) Half precision. (b) Single. (c) Single. (d) Single: the model is not converted; the conversion to half precision is done at the operation (what autocast's "weight cache" keeps of it was not read). (e) Single: the scaler refuses any other. (f) Single. Only (a) is two bytes a number.

> **Solution (Problem 11.6).** (a) $s + 2c = 0.5 + 4 = 4.5$ bytes a weight. (b) 2. (c) It saved three quarters of the bytes held, and cost more than twice the bytes moved at every use, with a conversion besides. Converted inside the kernel it would have moved half a byte.

> **Solution (Problem 11.7).** (a) $(QM)(KM)^{\top} = Q M M^{\top} K^{\top} = Q K^{\top}$. (b) Every entry is $\pm 64/8 = \pm 8$: the one large value is spread over all 64. (c) Before: the scale must reach 64, so a step is $64/127 \approx 0.5$, and the other entries, had they been of size one, would have had two steps apiece. After: the scale need reach only 8 (and those typical entries, mixed likewise, stay of size about one), a step of $0.06$. (d) Because $M M^{\top} = I$ is what cancels: with different matrices $M$ and $N$ the product is $Q M N^{\top} K^{\top}$, which is not $Q K^{\top}$.

> **Solution (Problem 11.8).** (a) The scale is 0.1. Each of the fifteen, divided by it, lies between $-0.1$ and $0.1$, and rounds to zero: E2M1 has nothing between 0 and 0.5. Fifteen weights are lost to one. (b) The second block chooses its own scale, about $0.01/6$, and its eight weights are spread over the format's magnitudes; only the seven that share a block with the large one are lost. (c) The smaller the block, the fewer weights one outlier ruins; and each block's scale is $w/k$ bits a value more: 4.25 at blocks of 32, 4.5 at blocks of 16, 5 at blocks of eight.

### 11.11 The Reading

Each entry was read at the page; the entry says in what.

- S. Narang, P. Micikevicius and nine others, ["Mixed Precision Training"](https://arxiv.org/abs/1710.03740), ICLR 2018 (arXiv 1710.03740, version 3). All twelve pages, in the PDF.
- P. Micikevicius and fourteen others, ["FP8 Formats for Deep Learning"](https://arxiv.org/abs/2209.05433), 2022 (arXiv 2209.05433, version 2). All nine pages, in the PDF.
- NVIDIA, "Train With Mixed Precision" (a page last updated in 2023): its sections on the format and on the loss scale, through the relay; two of its figures do not sum and one of its formulas has a slip, and neither is used.
- PyTorch, version 2.15: its page on automatic mixed precision; its table of types; and the scaler's two source files at tag v2.15.0, the Python and the kernels. Through the relay, code whole.
- D. Kalamkar and eighteen others, ["A Study of BFLOAT16 for Deep Learning Training"](https://arxiv.org/abs/1905.12322), 2019. Pages 1 to 4 and the conclusion, in the PDF.
- The Open Compute Project, ["OCP Microscaling Formats (MX) Specification"](https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf), version 1.0, 2023. All sixteen pages, in the PDF.
- NVIDIA: "Introducing NVFP4 for Efficient and Accurate Low-Precision Inference" (2025), as far as the end of its description of the format; TensorRT-LLM at tag v0.21.0, "Numerical Precision", whole; TensorRT's pages on precision, the archived and the present, in named sentences.
- vLLM, "Quantized KV Cache", whole, and the conversions of its old kernel at tag v0.4.0. bitsandbytes at tag 0.45.0, its source in excerpts, and its two documentation pages.
- From earlier chapters' reading, and quoted here: Shah and others, FlashAttention-3 (Chapter 8); Ye and others, FlashInfer (Chapter 10); NVIDIA's account of the Hopper architecture (Chapter 7).
