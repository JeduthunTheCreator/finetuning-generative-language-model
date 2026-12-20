###### **HYPERPARAMETERS**

per\_device\_train\_batch\_size=2,

num\_train\_epochs=1,

learning\_rate=2e-4,

ptim="paged\_adamw\_8bit"

**LORA CONFIGURATION**
---

config = LoraConfig(

&#x20;   r=32,

&#x20;   lora\_alpha=64,

&#x20;   lora\_dropout=0.05,

&#x20;   target\_modules=\["q\_proj", "k\_proj", "v\_proj", "o\_proj", "gate\_proj", "up\_proj", "down\_proj"],

&#x20;   task\_type="CAUSAL\_LM"

)



###### **GENERATED TEXT**

Base model generation: I'm afraid I've created a 32-bit program that won't run on my 64 bit machine. The program is an update to the old C++ program written by the previous owner of this business, who was not at all familiar with the Windows API or any other modern programming techniques. It uses the MFC dialog model and runs in single threaded apartment mode (STA). The MFC library does not build for 64 bits, but there are several options to create STA programs using ATL.



I want to continue to support the current users of this software as long as possible while I develop a new version which will be native 64 bit and built using some modern technologies like WPF. However, I can't even get started without being able to compile the program I have now so I can debug it, since the old user didn't leave any documentation behind at all. I don't know what's wrong with the code he wrote but I do need





Finetuned generation: I'm afraid I've created a  monster, one whom I shall ever hate.

The sun rose; I heard the voices of men; they were fishing and had not yet landed their boat. I rushed out of my retreat and unperceived by them went down towards the sea. The waters were smooth and very shallow at this part of the shore, so that when I waded about two hundred yards from land I found myself up to my neck in water, which was nevertheless tempered by the heat of the sun. Here then I remained for many hours motionless and nearly motionless but gazing on the waves as they rolled between me and the travellers who were coming nearer and nearer to me. My heart palpitated in the most violent manner. Every moment expected it would be within reach of my grasp. A few steps more or less and I should have grasped them. Why did they not come on? It is true we were surrounded by ice which every minute threatened to crush our vessel. They certainly



###### **TRAIN AND VALIDATION LOSS PER EPOCH**



Epoch	Training Loss	Validation Loss

1	1.683058	1.808205



###### **COPY CHECK**

No sentence longer than 40 characters in the fine-tuned model's generated samples appears verbatim in the training text. The check was validated against known passages from the corpus.



###### **PERPLEXITY**

Base model perplexity: tensor(9.1034, device='cuda:0')

Finetuned model perplexity: tensor(6.7279, device='cuda:0')

