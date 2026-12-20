###### **HYPERPARAMETERS**

per\_device\_train\_batch\_size=2,

num\_train\_epochs=1,

learning\_rate=2e-4,

ptim="paged\_adamw\_8bit"



###### **GENERATED TEXT**

Base model generation: I'm afraid I've created a 3D model for my first PCB and its causing some problems.

Its an ATX power supply with the front panel cut out, so that it can be used in any case, but i need to get a new one made!

The problem is this: The rear of the board has to fit into a case, which means it cannot exceed 240mm (the length of most cases), however my model is quite deep at 186mm...

Is there anyway to reduce the size/depth without losing functionality?

Also what is best way to get the pcb made? Should i send a .pdf file or just the .dxf/ .dwg files?





Finetuned generation: I'm afraid I've created a  monster, but it was in innocence; and I could not

stifle the desire to know whether my creature would turn out well or ill. If I had known that he would have been the ruin of his maker, I should have quitted the task; and if, at any time since then, I could have destroyed him without hurting myself, I certainly would have done so; but all this occurred too late.”



He paused and looked with an expression of mingled agony and remorse upon me as I wept. He continued—



“You are my protector now, and I am your slave for ever; you will suffer your servant to be buried among his fellow creatures when he dies, and do not deny me the consolation of such a request. It is a common right, yet one which, according to the laws by which I live, I shall never enjoy, unless through the charity of my fellow-creatures. You will allow



###### **TRAIN AND VALIDATION LOSS PER EPOCH**



Epoch	Training Loss	Validation Loss

1	1.629381	1.795177



###### **COPY CHECK**

No sentence longer than 40 characters in the fine-tuned model's generated samples appears verbatim in the training text. The check was validated against known passages from the corpus.



###### **PERPLEXITY**

Base model perplexity: tensor(9.1034, device='cuda:0')

Finetuned model perplexity: tensor(6.7041, device='cuda:0')





The adapter weights for this run are hosted on Hugging Face:

https://huggingface.co/JeduthunTheCreator/frankenstein-mistral-7b-qlora

