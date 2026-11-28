# Chapter Nine -- The Step Run Backwards

*Warp and Weft -- An Audio Course in GPU Programming*

## What the Forward Pass Owes

Good day, sir.

I left you with a question. Attention declined to keep its largest intermediate, and computed it twice. But a training step keeps a great deal else from its forward pass to its backward. What must the forward pass keep, what does the keeping cost, and when is it cheaper to compute a thing twice than to remember it?

This is the chapter that belongs to training outright, and two debts fall due in it, both of long standing. In our first chapter I asked why training holds so much, and promised to account, byte by byte, for what a training step holds. And in our second I billed the optimizer's update, the line of the loop that looks cheapest, at one sixth of an operation per byte, in its plainest form, and promised to price it properly when we took the step apart.

So let us take the step apart. It does, as PyTorch's own tutorial writes it, four things. Run the model forward on a batch. Compute the loss and run it backward. Take the optimizer's step. Clear the gradients. I shall go through them in that order, and ask of each the two questions this course always asks: how many bytes move, and how many are held.

And since this course keeps its two workloads level, I shall stop on the way to say what inference does *not* keep; for the difference between the two is precisely the subject.

## Part One -- What Must Be Kept

Begin with why anything is kept at all.

The backward pass computes, for every weight, how the loss would change if that weight changed. It does this by the chain rule, working from the loss back toward the input, one operation at a time, in the reverse of the order in which the forward pass performed them. PyTorch's machinery for this is called **autograd**, and its documentation describes it as a reverse automatic differentiation system; the older literature says the **reverse mode** of automatic differentiation. While the forward pass runs, autograd writes down each operation performed, and the backward pass walks what was written, from the end to the beginning. The documentation calls the thing written a *graph*; it is no relation of the CUDA graph of our fourth chapter, and I shall not lean on the word.

Now here is the difficulty. To pass a gradient back through an operation, you generally need to know something about what that operation did on the way forward. The documentation says so in a sentence: "Some operations need intermediary results to be saved during the forward pass in order to execute the backward pass." And it gives two examples, which between them are the whole pattern. To go backward through a squaring you need the number that was squared: so the squaring saves its *input*. To go backward through an exponential you need the exponential itself: so that operation saves its *output*. PyTorch's name for the things so held is **saved tensors**. The field's commoner name, when the things are the intermediate results of a network's layers, is **activations**.

So each operation keeps what its own backward will need: its input, or its output, as the case may be. Not everything; but, as we shall see, most of what is large.

Take the operation that matters most, the linear layer of our second chapter: the activations of some tokens, multiplied by a matrix of weights. What does its backward pass consist of? NVIDIA's guide to such layers answers in a sentence I could not improve: "Forward propagation, activation gradient computation, and weight gradient computation are directly expressed as matrix-matrix multiplications."

Three multiplications, then, and let me give each its operands. Forward: the layer's input, times the weights, gives the layer's output. Backward, the first: the gradient arriving from above, times the weights, gives the gradient to pass further down. Backward, the second: the layer's *input*, times the gradient arriving from above, gives the gradient of the weights. That last is the one the optimizer wants. And look at its first operand. The layer's input. A thing the forward pass had finished with long ago.

So the input of every linear layer must be kept, from the moment the forward pass uses it until the moment the backward pass returns to that layer. And the layers nearest the input wait longest.

How large is the thing kept? Take the layer of our second chapter. Four thousand wide; a batch of thirty-two sequences of some two thousand tokens, which is sixty-five thousand tokens at once. The weights, in half precision, are thirty-two megabytes. The layer's input is sixty-five thousand tokens, each four thousand numbers: about half a gigabyte. Sixteen times the weights. And the ratio is no accident: it is the number of tokens divided by the width of the layer. When the tokens in the batch equal the layer's width, the thing kept is as large as the weights. With sixteen times as many, sixteen times as large.

That is one layer. A model is a stack of them, and each keeps its own. The authors of the Reformer paper, of two thousand and twenty, set down the consequence for a transformer in a sentence: "Memory in a model with N layers is N-times larger than in a single-layer model due to the fact that activations need to be stored for back-propagation."

And notice what the kept activations depend on, and what they do not. They grow with the batch: twice the tokens, twice the bytes. The weights do not grow with the batch at all. So as the batch is raised, one of these quantities stays where it is and the other climbs, until the device is full. That is why, in training, memory sets the size of the batch, and arithmetic does not. I have looked for a maker's own measurement of the proportions for a transformer -- so much activations, so much weights -- and found none. What I have given you is the arithmetic, which is mine, and the authors' sentence.

Now the arithmetic's other half, briefly, because our second chapter did it. The backward pass of the layer is two multiplications of the same shape as the forward one. So it is twice the operations; the authors of a paper I shall come to count it as so many operations forward and twice as many backward. And each of the three has the intensity our second chapter found: about two thousand operations per byte, well past the ridge point, under the flat. The heavy part of a training step waits for arithmetic, forward and backward alike. Its trouble is not the bytes that move. It is the bytes that are held.

One more thing about the holding, and it is a matter of timing. When is the memory at its greatest? Not at the end of the step. Through the forward pass each layer adds what it keeps, and the total climbs. The backward pass then walks down again, and as it finishes with each layer it lets that layer's kept things go. PyTorch's own account of a memory trace describes the shape: "When looking at the peaks, it is easy to see the rise of memory in the forward pass and the fall during the backward pass as the gradients are computed." So the peak, I conclude, is at what I shall call *the turn*: the instant the forward pass ends and the backward begins. A step that runs out of memory for what it keeps runs out there.

## Part Two -- What Inference Does Not Keep

Now set inference beside that, and the difference is one sentence long. Inference has no backward pass. So nothing need be kept for one.

A layer's input, in inference, is finished with as soon as the layer's output exists. Its memory can be handed straight to the next layer's output. However deep a plain stack of layers, the forward pass needs room, by my count, for about two activations at a time: the one being read and the one being written. Chen and three others, in a paper of two thousand and sixteen to which I shall return, put the two cases side by side in the language of the trade. For prediction, they say, reusing memory in this way can usually bring the cost from one that grows with the number of layers down to nearly a constant. For training, the same reuse helps only by a constant factor. There is the first chapter's debt in its barest form. For its backward pass, training holds in proportion to the depth. Inference, having none, does not.

One thing inference in decoding does keep at every layer, and it must not be confused with any of this: the K V cache of our fifth chapter. That grows with the depth too. But it is kept for the next token, not for a backward pass, and it is our next chapter's business.

But the framework must be told, and here there are three switches, of which the third is commonly taken for the first.

The first is the one that matters. By default PyTorch assumes that a backward pass may follow, and keeps. Its tuning guide: "PyTorch saves intermediate buffers from all operations which involve tensors that require gradients." And then: "Typically gradients aren't needed for validation or inference." To say so, one wraps the forward pass in what the documentation calls **no-grad mode**. Nothing is then recorded, nothing is saved, and the documentation says in so many words that memory consumption is reduced.

The second is **inference mode**, which the documentation calls the extreme version of the first. It does all that no-grad mode does and skips some further bookkeeping besides. What it claims for that is speed, and it names a drawback: what is computed in inference mode cannot afterwards be used in anything autograd is to write down. The claim about memory belongs to the first switch.

The third is not a switch of this kind at all, and its name misleads everybody. A model has an **evaluation mode**, which is what one sets before validating. The documentation is blunt: "Evaluation mode is not a mechanism to locally disable gradient computation." And it adds, with some weariness: "It is included here anyway because it is sometimes confused to be such a mechanism." What evaluation mode does, the same page says, is change how certain layers behave, such as dropout. It disables no keeping. A model in evaluation mode, run without the first switch, saves all that a training step would save, for a backward pass that will never come. And the converse holds: the page on inference mode warns that it does not set evaluation mode for you. You want both. Evaluation mode for right answers; no-grad mode for the memory.

And one case stands between training and inference, and is worth a sentence because it catches people. Suppose most of a model's weights are frozen, and only a few small added matrices are trained: the arrangement called LoRA, for low-rank adaptation. The frozen weights need no gradients, no optimizer state. Has the memory of training gone? NVIDIA's guide to its training framework, NeMo, says not: it describes that arrangement as one which has frozen parameters but, in its words, "significant activation memory demands". The reason, as I read it, is plain enough. The gradient must still travel down through the frozen layers to reach what is being trained, and so the activations must still be kept. Freezing a weight spares you its gradient and its optimizer state. It spares you the activations only where no gradient has to pass.

## Part Three -- Compute It Twice

So the activations are large, they grow with the batch and with the depth, and the peak is at the turn. What can be done?

Our last chapter met the answer in one particular case, and gave you its name: recomputation. Attention declined to keep its square matrix, kept one number a row, and computed the matrix again. The general form of that is older than any of this, and PyTorch's documentation states it in a sentence: "Activation checkpointing is a technique that trades compute for memory." The name in PyTorch is **activation checkpointing**; our last chapter gave you the older name, gradient checkpointing; they are one idea.

Chen and his colleagues, who gave it as a general method for deep networks -- it had been used, they say themselves, in particular cases before -- state it thus: "In order to further reduce the memory, we propose to drop some of the intermediate results, and recover them from an extra forward computation when needed."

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

## Part Four -- Gradients, Kept and Added

The backward pass has run. What has it left behind?

For every weight, one number: its gradient. So there is now, standing in memory beside the weights, an array exactly as large as the weights. PyTorch's list of ways to run out of memory puts it in a parenthesis: you will need at least twice the size of the weights, since you also need to store the gradients.

And the gradient has a property that surprises newcomers and is the basis of a useful trick. The backward pass does not *set* the gradient. It *adds* to it. PyTorch's tutorial again: "Gradients by default add up; to prevent double-counting, we explicitly zero them at each iteration." Run two backward passes without clearing between them, and the array holds the sum of both.

That is the fourth thing in the loop explained: clear the gradients, the line PyTorch writes as zero grad. And it is the trick. Suppose the batch you want is too large for the device, because of the activations it would keep. Take it as four smaller batches, one after another. After each, run backward, and do not clear. The gradients of the four add up in place. Then take one optimizer step, and clear. The name is **gradient accumulation**.

Bill it. The activations held at any moment are those of the small batch, a quarter of what the large one would have kept. The array of gradients is the same size whatever the batch: one number a weight. And the optimizer's step is paid once in four passes and not four times. So the memory is that of the small batch, and the gradient is that of the large one; provided each of the four losses is first divided by four, as PyTorch's own example divides it, so that the four sum to the mean. None of PyTorch's pages that I read says this in words; it follows from the construction, and I give it as mine.

Now the clearing itself, which has a small history. To clear an array of gradients, the obvious thing is to write zeros over it: one number a weight, written, at every step. PyTorch's tuning guide advises against that, and recommends that the array be discarded instead. The reasons it gives are ours. To discard writes nothing. And at the next backward pass the framework finds no array to add to. So it *assigns* the new gradient: one write, where there would have been a read of the old gradient, an addition, and a write of the sum. That, the guide says, reduces the number of memory operations. Discarding is now the default, so that the guide's advice has outlived its occasion; and the documentation of the default says: "This will in general have lower memory footprint, and can modestly improve performance."

A modest thing. But notice its kind. A line of the loop that does no arithmetic worth the name was costing a pass over every weight, and the remedy was to move fewer bytes.

## Part Five -- The Cheapest-Looking Line

Which leaves the line I promised to price: the optimizer's step.

In our second chapter I took it in its plainest form. Each weight has its gradient multiplied by a small number and subtracted. Two numbers read, one written, at four bytes apiece: twelve bytes. One multiplication and one subtraction. Two operations for twelve bytes: one sixth. That is plain gradient descent -- stochastic gradient descent, S G D in PyTorch's list of optimizers -- and it is saxpy to the letter. Give it momentum, which keeps one further number for each weight, and by the same count it is twenty bytes and one fifth.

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

## The Bill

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

*-- End of Chapter Nine.*
