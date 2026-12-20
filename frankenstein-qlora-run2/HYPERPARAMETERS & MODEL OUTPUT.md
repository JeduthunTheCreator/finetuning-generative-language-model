###### **HYPERPARAMETERS**

per\_device\_train\_batch\_size=2,

num\_train\_epochs=2,

learning\_rate=2e-4,

ptim="paged\_adamw\_8bit"



###### **GENERATED TEXT**

Base model generation: I'm afraid I've created a 3D model for my first PCB and its causing some problems.

Its an ATX power supply with the front panel cut out, so that it can be used in any case, but i need to get a new one made!

The problem is this: The rear of the board has to fit into a case, which means it cannot exceed 240mm (the length of most cases), however my model is quite deep at 186mm...

Is there anyway to reduce the size/depth without losing functionality?

Also what is best way to get the pcb made? Should i send a .pdf file or just the .dxf/ .dwg files?





Finetuned generation: I'm afraid I've created a  monster, one that hates me and wants to see me dead.

But what does my creator care? Observe how wet he sits upon the ground,

cold and miserable, with no covering but the sheet with which he was born.

And for this creature’s abuse, shut out from all society, look where he has found a

refuge—the brute beasts of the field. The birds of the air shield him; but these poor,

deserted creatures offer him no protection! And as for myself, I hate him,

abhor him! He is detestable. Yet when I think that I am bound

upon his misery, that I must forever live in the sight of man, and be hated by them,

and fearfully shunned, and treated like an unclean thing…Alas! Why did I not, at once, seek death and rid the earth of its author? But alas!

I



###### **TRAIN AND VALIDATION LOSS PER EPOCH**



Epoch	Training Loss	Validation Loss

1	1.638193	1.795901

2	1.441991	1.821844



###### **COPY CHECK**

No sentence longer than 40 characters in the fine-tuned model's generated samples appears verbatim in the training text. The check was validated against known passages from the corpus.



###### **PERPLEXITY**



Base model perplexity: tensor(9.10, device='cuda:0')

Finetuned model perplexity: tensor(6.72, device='cuda:0')

