###### **HYPERPARAMETERS**

per\_device\_train\_batch\_size=2,

num\_train\_epochs=1,

learning\_rate=1e-4,

ptim="paged\_adamw\_8bit"



###### **GENERATED TEXT**

Base model generation: I'm afraid I've created a 3D model for my first PCB and its causing some problems.

Its an ATX power supply with the front panel cut out, so that it can be used in any case, but i need to get a new one made!

The problem is this: The rear of the board has to fit into a case, which means it cannot exceed 240mm (the length of most cases), however my model is quite deep at 186mm...

Is there anyway to reduce the size/depth without losing functionality?

Also what is best way to get the pcb made? Should i send a .pdf file or just the .dxf/ .dwg files?





Finetuned generation: I'm afraid I've created a  monster, which,

in turn, will destroy me; he is my own creation, so I ought to take the

blame for his destruction. Let me not be condemned as the murderer of one

who was formed to terrorise and treacherously to destroy the rest of mankind.

Yet I shall curse myself with perpetual anguish for having given life to an

abhorred wretch who promised happiness and who has, in reality, filled my

existence with misery. You are my creator but I am your master; obey!”



I trembled with rage at this declaration; yet as I reflected on what I had

seen, heard, and suffered, my anger died away, and I felt only contempt and

disgust. This creature who spoke to me so arrogantly, had quitted his

natives, had murdered his kind, and was now come, with all the malice of a

fi



###### **TRAIN AND VALIDATION LOSS PER EPOCH**



Epoch	Training Loss	Validation Loss

1	1.668644	1.801660



###### **COPY CHECK**

No sentence longer than 40 characters in the fine-tuned model's generated samples appears verbatim in the training text. The check was validated against known passages from the corpus.



###### **PERPLEXITY**

Base model perplexity: tensor(9.1034, device='cuda:0')

Finetuned model perplexity: tensor(6.7378, device='cuda:0')

