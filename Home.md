# Quick Start
## Before start

before start please make sure the SECRET_KEY should be same in Vue project: fountain-web and Spring Boot projects.

In vue the SECRET KEY is configured here:
![图片](https://github.com/user-attachments/assets/45320347-79e6-4268-8d41-824745723952)

And in spring boot the SECRET KEY is configured here in the nacos->local namespace->common.yaml:

![图片](https://github.com/user-attachments/assets/6c44186a-fc10-4829-918d-28e1f3e65e2f)
![图片](https://github.com/user-attachments/assets/56e36971-adee-42b7-b248-d66bdd284545)

**Please make sure the SECRET KEY must be in 16 words length and mixed with Alpha & Number, because we use the PBEWithAES to encrypt and decrypt.**

## How to start the code in your Dev Environment
### Start the spring boot backend
Assume you are using the intellij:  
![](https://github.com/mkyuangithub/fountain-rag/blob/main/img/wiki/1.jpg)
![图片](https://github.com/user-attachments/assets/41f715ed-e86c-4b95-9912-3ab72b2b6da8)

**The start command is as following shows:  **
`-Xms512m -Xmx512m -Dspring.cloud.bootstrap.location=D:/fountain-space/fountain/fountainbase/conf/bootstrap-local.yml`

You should start the both of 2 projects:
* fountaingateway
* fountainbase
![图片](https://github.com/user-attachments/assets/d5e3d27c-9063-4fe3-9a95-3f28edc47b9e)

### Start the vue3 frontend  
![图片](https://github.com/user-attachments/assets/794e5c4b-697d-4ead-9d05-74eb221936ed)  
it run at http://localhost:8200.  

###Start the python flask service  
* Start the FountainBGE.py  
* Start the FountainOcr.py  
![图片](https://github.com/user-attachments/assets/a435f7cb-cf5c-4406-9160-5c465162a462)  

The flask service will use the apiKey in the Http Header to communicate with FountainBase by HTTP method.  
So you should also:  

* Config the api key as a OS environment: X_API_KEY, and make sure both python and nacos use the same X_API_KEY.
![图片](https://github.com/user-attachments/assets/fd301306-b660-405c-88ce-b991d7c0fc4b)  

You can set the X_API_KEY as any value like: password123

# Login into Fountain  
Open a web and input: http://localhost:8200, you will get the login page as following figure shows:  
![图片](https://github.com/user-attachments/assets/a07ad5f9-708f-42c4-82cd-efeeb70f66b4)  

I've implemented the multi-language function both in frontend and backend, and have translated some page into multi-language(currently support Eng & CHN), and will finished the translation later.

I you've successfully import the fountain-rag/fountain/install/mongo-script/*.txt into your mongodb(4.2.1), and you can use "**admin/111111**" to login into the system.

![图片](https://github.com/user-attachments/assets/d62193bf-5ccb-4470-896e-55aaed50f25a)  

# How to use the system
**Major process**  
- Config your AI model, you can indicate the Master AI Model and the Slaver AI Model
- Create the Knowledge Repository
- Upload the resource into Repository(will use the AI model to execute the AI split and AI summarized functional
- User the User Management->User Chat Configuration to config a User Chat Sesstion
- Use the AI Application->Chat, then you can "talk" with your knowledge resources which has been uploaded

## How to config the AI Model
![图片](https://github.com/user-attachments/assets/9601b085-723a-407c-921e-913dc9e1c736)
In AI Configuration, we support multiple Enterprise Level AI Model settings(cluade and gemini will be support later).  
For GPT series, we support the Azure Open AI Gpt Series, not the OpenAI GPT。  
We support the ollama local model like: phi4, deepseek, qwen, etc.
You can add the AI Model.  
You can create a Master<->Slave model group like following figures shows:  
![图片](https://github.com/user-attachments/assets/e11eecf9-a639-4bc3-9e33-0b5300fb1931) 
![图片](https://github.com/user-attachments/assets/71cb41ee-2708-4487-9b2d-3409e09af9f4) 

In AI Configuration->AI Function Settings.  
![图片](https://github.com/user-attachments/assets/99b22c09-0136-4b12-9ac5-85768ae18824)
We support some pre-configured AI functionals and DIFY workflow integration settings.  
- The AI Functionals those will pre-configured into the system, normally it will never changed, and will be explained in detail in future "customized your code course".
- The DIFY workflow settings, is support 2 kind of DIFY flow, the Rewrite flow and the Chat flow, you can set your own DIFY flow. For different AI Agent, each AI Agent will have a rewrite and a chat flow, e.g. The Smart Retail AI Agent has 2 DIFY flow, one is rewrite, and the other one is the chat flow as following figure shows:  
![图片](https://github.com/user-attachments/assets/7f1c7628-afbf-4819-be25-65a9f5c4a625)

**To add a DIFY workflow**  

![图片](https://github.com/user-attachments/assets/ce314fc4-f06b-4dfc-ad7f-cc55473bc663)

## How to create your own knowledgebase and upload your knowledge items  

![图片](https://github.com/user-attachments/assets/760c9d07-75d4-4a8f-84de-3c0d29d7cdc0)
Once you add a knowledgebase, it will create following items in the system:  
* One index in elastic search(your must install the elastic search, the elastic search is used for multi-retrieve).
* One collection in mongodb
* One collection in Qdrant
For examge we create a knowledgebase name's Test as following figure shows:  
![图片](https://github.com/user-attachments/assets/b7280f2e-14a1-4fbb-ad0e-849ae1ae01a9)

After we click the "submit" Button
![图片](https://github.com/user-attachments/assets/3ac2e3a0-3e21-4446-924b-2a80056ee4ea)

It will also create the index in elastic search:   

![图片](https://github.com/user-attachments/assets/d34a9305-28c1-4e93-81e0-df46595477d4)

And will create the mongodb collection  

![图片](https://github.com/user-attachments/assets/f2402195-fa89-4b29-90b7-298eaf693b4e)

And it also will create the collection in the Qdrant  
![图片](https://github.com/user-attachments/assets/15e7751d-7616-4b6b-a77e-f97b5842efc2)

### How to upload your resource into the knowledgebase you just created

![图片](https://github.com/user-attachments/assets/daefa798-aec0-4c6d-9bf7-0ec2d47ec0c0)

System support read one document for each time, support the .txt, csv, xls, xlsx, doc, docx, pdf formatter.

The default chunk method is 400 words for each chunk.

But you can expand the advanced chunk settings to use the AI chunk functional.

For example, you have a txt like following items:

![图片](https://github.com/user-attachments/assets/000261c8-7cea-479b-95d7-b43e57054142)

It descripes 2 things in one sentence, if we directly embedding this item into our RAG, the data quality will not be good.  
So normally we have to split such sentence into 2 sentence, one for Blue Mountain Coffee, and the other one for Hot Dog. But assume if we have thousands of such items, how many human efforts we have to pay?  
In Fountain Rag, you can use AI do such things for us:

* keep the chunk method as Default.
* Choose the AI Split(each upload your need choose the AI Split or Not by manual as following settings

![图片](https://github.com/user-attachments/assets/745fca3e-a07d-49cb-bb96-f74bfb7c47c0)

Click upload button to upload this documents. Each time it will popup a dialogue, click "submit"

![图片](https://github.com/user-attachments/assets/79ff2bf7-30ab-4cca-9a3f-8a5f6c83bf65)

Then you can see the AI split process status

![图片](https://github.com/user-attachments/assets/fd9ebb61-a636-430d-9b9c-ffda8f2f843e)

In a very short time, the AI will finish the split process and embedding process.

Now you can click the "view detail" button as following figure shows:

![图片](https://github.com/user-attachments/assets/62b3434c-ad68-401d-ace1-d197a8a7e902)

And then you will find your document has been accurately segmented to 2 items:

* one for Blue Mountain Coffee
* one for Hot Dog

![图片](https://github.com/user-attachments/assets/36725e26-ec9b-4824-865f-c86ec184c878)  

Also, the detail knowledge items will be stored:  
* as index items to the elastic search  
* as detail itmes to the Qdrant items  
* as detail itmes to the mongodb  
![图片](https://github.com/user-attachments/assets/fde47561-a426-4968-946b-5ed8afdb6b80)  
![图片](https://github.com/user-attachments/assets/f96abc2a-2d7c-43b0-9554-51e73ace3de4)  
![图片](https://github.com/user-attachments/assets/2e59d614-7d8e-4aae-9ca5-2afe08f9dbef)  

**Noticed: **
In mongodb there are 3 collection to store the knowledgebase and knowledge items relationships, they are: UserKnowledgeMain, UserKnowledgeFile, UserKnowledgeDetail.

Above Default chunk + AI Split use the AI Function: 20003, this is a pre-configured function.

![图片](https://github.com/user-attachments/assets/213ed0b9-5a94-439a-9029-0f81ad245e1e)

In AI split process, the master AI model will be used at the first, once the master AI model failure, it will use the slave AI model call again, to keep the data consistent.

### How to keep a long text consisten between each chunk

For example, we have thousands of words in a docx file, we want to split it into 200 paragraphs, but each paragraph we want to keep the context consisten and logically.

Now we can use such combination:  

![图片](https://github.com/user-attachments/assets/b3718d9e-a8c9-4f2f-a476-cecebf31e45a)  

### How to keep a book consisten between each chunk  

Please ref following combination:   
![图片](https://github.com/user-attachments/assets/7898ca7c-08b2-43d4-b034-4aacf736a812)


### How to embedding a picture into Rag

For example we have several products in the excel(**current system only support following excel formatter to transfer the picture into RAG**）.  

![图片](https://github.com/user-attachments/assets/cf81fae8-a32a-42ca-ad85-be9f857c4fc5)

Once we upload such file, we can use following combination:

![图片](https://github.com/user-attachments/assets/7681791a-8b99-4dc1-9837-21ba39af28c9)

After use above combination, the popup dialogue will be different.

![图片](https://github.com/user-attachments/assets/548c9d15-c5b6-4082-adb7-fb706e07e801)

Make sure you select the "need Multimodel Embedding" option, then the picture in the excel will be stored into a additional collection in the Qdrant:  

![图片](https://github.com/user-attachments/assets/2fb5f496-e75f-4310-a519-432342e82f43)

It use the XXXX_VL as the postfix.

Then you can directly use the picture as your "prompt" during the process "Chat with your knowledgeBase".

# How to configure a "Chat"

## Create the user those can use the "Chat"

![图片](https://github.com/user-attachments/assets/dda5ad1b-f2ed-47e4-83dc-949ae7d5645b)

## Configure the "Chat"

![图片](https://github.com/user-attachments/assets/42578661-6700-4237-8c92-cecae5af4bd6)

## create a chat configuration  

![图片](https://github.com/user-attachments/assets/1b37af77-1aba-423d-b823-f7e941e1592c)

## indicate the users those who can use such chat

![图片](https://github.com/user-attachments/assets/e3df6437-8b67-467f-af68-43510ee890c8)

## indicate the knowledgebase which can be used for the chat
![图片](https://github.com/user-attachments/assets/2a924ff5-3552-4a78-8649-4422669c67cf)

## configure the Rewrite Prompt DIFY process
![图片](https://github.com/user-attachments/assets/7b1c643d-3678-4c10-9a6c-d5de54b7a189)

## configure the chat flow DIFY process
![图片](https://github.com/user-attachments/assets/d7da7888-8478-490f-9d36-d1aa84ce7a35)

# How to use the chat

![图片](https://github.com/user-attachments/assets/ee4f94cb-bb6d-4678-bd04-5319309e388f)

The Rewrite->Retrieve->Read process is very fast and in a high performace and good RAG retrieve quality.  

If one time's retrieved result is more than 10 items, we also support the AI pagination functional.

![图片](https://github.com/user-attachments/assets/51479c4d-bc49-407d-b4d5-60f094192556)

We also put a complete AI Agent sample, the SmartPurchase under:

![图片](https://github.com/user-attachments/assets/966e39e4-f779-4cd1-ac15-00b305ce640b)

It support the :

* multi-model chat, user can directly use a picture as "prompt"; 
* and can disply the introduced products' picture;
![050db0cfd68148409cb70b8d177854a9](https://github.com/user-attachments/assets/dfa613e8-13af-4d0f-886d-cad0cb00260b)
![1cf6a792f5f14d528b131cf822cdb7b7](https://github.com/user-attachments/assets/497df7e2-2620-464e-9875-12c9c8fbc6ed)
![图片](https://github.com/user-attachments/assets/7f74e2fe-a4a0-46b6-80c7-4abfd46b2241)





