# Chapter Two -- The Roof

*Warp and Weft -- An Audio Course in GPU Programming*

## A Number on a Box

Good day, sir.

The maker of a graphics card prints a number on its specification sheet, and the number is very large. For the card called the H one hundred, in the row for half-precision arithmetic on its tensor cores, NVIDIA prints one thousand nine hundred and seventy-nine teraflops. The unit is flops, floating-point operations per second, and a teraflops, which the trade shortens to a **teraflop**, is a trillion of them. So the sheet promises, near enough, two thousand trillion multiplications and additions every second.

There is a footnote, to which I shall return. But let me first tell you where this chapter ends. Last time we wrote the smallest of kernels, saxpy, which multiplies each element of an array by a number and adds another array to it. By the end of today you will be able to show, on the back of an envelope, that on this very card that kernel is permitted about half of one teraflop. Not half of the two thousand, sir. Half of *one*.

The complaint is an old one. John McCalpin, who has kept a benchmark of memory speed since the nineteen nineties, observed in its pages that several of the grandest machines of the day ran simple arithmetic over large arrays at four or five percent of their rated peak. The rest of the time, he wrote, they were idle, "waiting for cache misses to be satisfied." The ratings have grown beyond recognition since, and the complaint has not changed in the least.

What has changed is that we now have an instrument for it: one small drawing that says, for any machine and any kernel, which of two limits the kernel will strike. It is called the roofline, and it is the instrument we shall carry through every chapter that follows. Today we build it, and then we stand four pieces of work beneath it.

## Part One -- Two Numbers Describe a Machine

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

## Part Two -- One Number Describes a Kernel

A machine is two numbers. A kernel, for this instrument, is one.

At the end of the last chapter we billed saxpy: two operations performed, twelve bytes moved. I said the ratio of those had a name. Here it is. The ratio of the operations a kernel performs to the bytes it moves through memory is its **operational intensity**. The definition, in the words of the paper that introduced it, is "operations per byte of DRAM traffic" -- DRAM being the main memory -- and traffic, the authors are careful to say, means the bytes that actually travel to and from that memory, not bytes that were found waiting in a cache, or in any nearer store. On our device, that means bytes travelling to and from the device's memory.

You will also hear it called **arithmetic intensity**, sir, and you should know both names, because NVIDIA's guide and most engineers say arithmetic intensity, and the paper says operational. The authors chose their word on purpose, for two reasons: they wished to count the traffic at the memory itself, and they expected the idea to serve for operations that are not arithmetic at all. This course is partly about operations that are not arithmetic, so I shall keep the paper's word.

Saxpy, then: two operations for twelve bytes. Its operational intensity is one sixth of an operation per byte.

Now put the kernel on the machine. There are exactly two ways for it to be slow, and it must suffer whichever is worse.

It cannot finish its arithmetic faster than the arithmetic units can do it. That is one limit.

And it cannot finish before its bytes have been moved, and the bytes move no faster than the bandwidth allows. That is the other.

Take the second limit and turn it into a rate of arithmetic, because that is the form in which it pinches. The memory delivers three point three five trillion bytes a second. The kernel does one sixth of an operation with each byte. So the memory can feed the kernel enough bytes for only about half a trillion operations a second. Three point three five, divided by six: a little over half a teraflop.

There it is, sir. The card, on my reading of its sheet, can perform a thousand teraflops. Saxpy, on this card, can be fed fast enough for half of one. And even against the sixty-seven of plain single precision, which is all that so plain a kernel could use, that is under one part in a hundred. The rest of the arithmetic is not slow. It is not *used*. The arithmetic units stand idle, exactly as McCalpin's machines did, waiting for bytes.

The field has words for the two conditions, and you need them. A kernel whose rate is set by the memory is **memory bound**. A kernel whose rate is set by the arithmetic is **compute bound**. NVIDIA's guide says memory limited and math limited, and means the same. And the test is a single comparison: is the kernel's operational intensity below the machine's ridge point, or above it? One sixth is below three hundred by a factor of some eighteen hundred. Saxpy is memory bound, and it is not close.

## Part Three -- The Drawing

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

## Part Four -- Work Beneath the Roof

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

Why does a larger batch eventually stop paying? Because the batch is the intensity, and the intensity moves the column to the right. When the batch reaches the ridge -- about three hundred requests on the one card, about two hundred on the other, on my reading of the sheets -- the column touches the flat part. From there, each further request costs its full share of arithmetic, the step grows longer in proportion, and the gift is over.

And why do prefill and decode, the same model on the same card, behave like two different programs? Because they are under different parts of the roof. One is waiting for arithmetic, the other for bytes, and what helps the one does nothing for the other.

Let me be honest about what I have left out. I counted only the weights. At decode each request must also read its own stored context, and that traffic, unlike the weights, is not shared: every request brings its own. A batch does not lift it as it lifts the weights, so a batched column stands further to the left than I have drawn it. That stored context, and what it costs to reach, belongs to the chapters on memory and on decoding. And I have drawn every kernel as though it touched the roof, which real kernels do not: the roof is where they would be if nothing else went wrong.

One debt, issued now. Attention, the operation that makes a transformer a transformer, is in its plain form a heavy mover of bytes, and it sits well down the slope. I undertake that before this course is done we shall bring it under the flat part of the roof.

## The Bill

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

*-- End of Chapter Two.*
