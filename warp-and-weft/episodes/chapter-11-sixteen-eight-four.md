# Chapter Eleven -- Sixteen, Eight, Four

*Warp and Weft -- An Audio Course in GPU Programming*

## A Weight in Eight Bits

Good day, sir.

I left you with a question. A decode step waits for bytes, so the plainest way to hasten it is to make every number smaller. Suppose a weight is stored in eight bits, in a format for which the engine has no kernel of its own. What happens then?

To answer it I must first pay a debt that is four chapters old. From the second chapter onward I have said *half precision* and *single precision* as though they were sizes of box, two bytes and four, and no more. They are more. Each is a bargain about which numbers can be written down at all; and when the box is made smaller, something is given up, and somebody must decide what.

Training and inference make that decision differently, and this chapter gives a part to each. Training goes first, because its difficulty is the plainer to see.

## Part One -- What a Format Gives Up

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

## Part Two -- Half Precision in Training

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

## Part Three -- The Scale That Finds Itself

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

## Part Four -- Eight Bits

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

## Part Five -- Stored In, Multiplied In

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

## Part Six -- Four

Last, four bits; and briefly, because everything in it you now have.

Eight magnitudes, you recall. Zero, a half, one, one and a half, two, three, four, six. Nothing can be done with that alone. So four bits is never used alone. It is used with a scale; and one scale for a whole array, which was already a strain at eight bits, will not do at all at four.

The remedy is block quantization, carried to its end. Cut every array into small blocks, and give each block a scale of its own, stored beside it. The standard that several makers have agreed calls this **microscaling**: blocks of thirty-two values, each with a scale that is a bare power of two. NVIDIA's own four-bit format is for Blackwell, the generation after Hopper, and it writes it N V F P four. That format uses blocks of sixteen. Each block's scale is itself an eight-bit float, the E four M three of Part Four. And there is one further scale for the whole array. So the price is not four bits a weight. It is four and a half, by my count: four for the weight, and its share of the block's eight-bit scale, which is half a bit.

And here is what a native kernel means for such a format, in the standard's own words: "By factoring out the shared scales, the dot product reduction only computes on the elements." That is the standard. In my words: multiply and add the bare four-bit numbers, a whole block of them, and apply the scales once to the block's sum. That is the scale applied once to a sum, done in hardware: NVIDIA says Blackwell's tensor cores do the grouping and the scaling themselves. Of any earlier card I have read no such statement; there, as far as I know, a four-bit weight is storage, and what happens to it is Part Five.

I can give you no roofline for Blackwell. I have read their maker's rates only for a board of eight together, and no bandwidth at all; and this course does not divide what it has not read.

## The Bill

A format is a bargain between range and precision, and a smaller format gives up one or both.

What each gives up. Half precision gives up range: it has forty powers of two, and three decimal figures. B F sixteen gives up precision, and keeps single precision's range. The eight-bit floats give up nearly everything, and they want a scale. The four-bit float keeps eight magnitudes, and wants a scale for every small block.

What training does about it. Mixed precision: the multiplications in half, and three remedies. A master copy in single precision, for updates lost at the addition. A loss scale, for gradients lost to zero; it finds its own level by overflowing and halving, and it lives on the device, in a kernel of one thread, so that to keep the scale the host need not wait. An accumulator in single precision, for the sums. And the bill: the kept activations of the multiplications at two bytes; all that stands still at four; eight bytes a weight more at every step, to examine the gradients, unless a fused optimizer does that itself.

What inference does about it. Quantization: a scale with every array, or every block. And then the question of this chapter. Stored in is one question; multiplied in is another. Without a native kernel, a smaller format saves bytes held, and bytes moved if the conversion is done in the kernel, and no arithmetic. That is nearly everything to a step that is memory bound, and nothing to a step that is compute bound. And where a format is asked for and has no kernel, there is a fallback, which may or may not be announced.

And the debts. The seventh chapter's, the formats and what each costs. The eighth's, the two techniques. The ninth's, what is two bytes and what is four, with a correction. The tenth's, the weight in eight bits. Paid.

The reading. Narang, Micikevicius and others, "Mixed Precision Training": short, and the three techniques are its third section. NVIDIA's guide, "Train With Mixed Precision", for the format and the scale. PyTorch's page on automatic mixed precision, for the two lists of operations. The three makers' proposal, "F P Eight Formats for Deep Learning", remembering that its results are simulated. And the Open Compute Project's specification of microscaling formats, which is sixteen pages and exact.

At the desk you will find the formats side by side; one multiplication done in each, with its error; a gradient that becomes zero, and is rescued; the scale's kernel as its source prints it; and what each engine does with a format it cannot multiply in. At the bench there are two labs for the device and two for the pencil. One trains a small model in half precision with the scale and without it. One stores a layer's weights in eight bits and multiplies three ways, and looks for a fallback that nobody announced. The pencil labs build every format from its bits, and lose a gradient two ways.

That is sixteen, eight and four. Next time we ask who writes these kernels now. Every kernel in this course so far was written by hand, by somebody who knew the machine. Here is the question to take away. A training step is slower than it should be, and it launches some thousands of kernels. Before you write or rewrite a single one, how do you find out which of them the time went to?

Mind where the bytes are, sir.

*-- End of Chapter Eleven.*
