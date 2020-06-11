The business use case, The programming language (python, Java, Julia...), other AI capabilities 

# NLP 

## The Problem to solve 
Where the opportunities will be for NLP practionners 
According to [Wipedia - NLP](https://en.wikipedia.org/wiki/Natural_language_processing#Speech), Challenges in natural language processing frequently involve speech recognition, natural language understanding, and natural language generation. 

### 1. speech recognition

There are already many [speech recognition software](https://en.wikipedia.org/wiki/List_of_speech_recognition_software). 

systems like GPT-2 could be used to create [Better speech recognition systems](https://openai.com/blog/better-language-models/)

[Speech Recognition != Natural Language Understanding](https://blogs.aspect.com/dont-confuse-speech-recognition-with-natural-language-understanding/)
...speech recognition (really: transcription); knowing the words that were uttered, but not knowing yet what they mean, semantically and pragmatically, i.e. what we want the computer to do with the command/utterance/response heard.
Understanding and interpreting what one heard

So, we’re missing a huge step to enable a computer to engage in meaningful dialog with us: the act of understanding what the user is saying. Once we’re in the text domain, we then need the computer to understand. That phase is referred to as natural language understanding. The output of this step is what’s called a semantic representation, or semantic interpretation. 



### 2. natural language understanding

This [Medium Article](https://medium.com/@lola.com/nlp-vs-nlu-whats-the-difference-d91c06780992) gives
"A good rule of thumb is to use the term NLU if you’re just talking about a machine’s ability to understand what we say"

### 3. natural language generation.

According to [Blog about NLG](https://narrativescience.com/resource/blog/what-is-natural-language-generation/)
Gartner’s recent Hype Cycle for BI and Analytics sums up the difference between NLG and NLP (Natural Language Processing) well:  “Whereas NLP is focused on deriving analytic insights from textual data, NLG is used to synthesize textual content by combining analytic output with contextualized narratives.”


## List of NLP libraries
Here is a [list of NLP libraries](https://kleiber.me/blog/2018/02/25/top-10-python-nlp-libraries-2018/)

Following are NLP libraires not listed in the above blog article: 

AllenNLP, Intel NLP Architect,PyTorch-NLP, SciKit-Learn,SPark NLP, Textacy and numerous more non-English NLP libraries

Java script based Libraries: NLP.js. Retext,Compromise,Natural

Java based Libraries : Apache OpenNLP,StanfordNLP,CogCompNLP

Platform: AWS Deep Learning AMIs,IBM Watson, Google Cloud Natural Language, Azure Cognitive Services, Oracle OCI data science/Digital Assistant

Here is a list of nlp market players from another research: 
7.ai, Inc., 3M, Abe AI Inc., Amazon Web Services, Inc., Apple Inc., Aylien Ltd., Cortical.io, DigitalGenius, Dolbey, Expert System S.p.A., Explosion AI (spaCy), Flamingo.ai, Google , Hewlett Packard Enterprise Development LP, HK SMARTMV LIMITED, IBM , Lexalytics, Microsoft ,MonkeyLearn Inc., NetBase Solutions, Inc., SAS Institute, Inc., SoundHound Inc., TextRazor Ltd., and Verint





# Data Lake

## How to put the NLP applications into production ? 
snowflake,  [Upsolver](https://idk.dev/how-ironsource-built-a-multi-purpose-data-lake-with-upsolver-amazon-s3-and-amazon-athena/)
NLP data (Video, Audio, Text) needs to be store some where.    

In a recent [podcast about upsolver](https://www.dataengineeringpodcast.com/upsolver-data-lake-database-administrator-episode-135/)  what do you have planned for your roadmap.....portability. So today we're really AWS focused, but we don't want to be exclusively for AWS customers, we want like kind of anyone who has a data lake or wants a data lake to be able to do it if they're on prem, if they're in Asia, or wherever it is. So I think that's a big thing is is just making sure that that that really everyone can have access. 



# FLOW.....

##  MLflow is a Databricks project and Kubeflow is widely backed by Google. 

MLflow is a python package that covers some key steps in model management. Kubeflow is a combination of open-source libraries that depends on a Kubernetes cluster to provide a computing environment for ML model development and production tools

# Streaming

##  Pulsar vs Kafka

According to [this blog](https://dzone.com/articles/life-beyond-kafka-with-apache-pulsar)

"..due to the design of Kafka, all of my projects using Kafka have been suffering similar problems:

    High latency.
    Poor scalability.
    Difficulty supporting a global architecture.
    High OpEx."

According to [infoworld](https://www.infoworld.com/article/3379120/apache-kafka-vs-apache-pulsar-how-to-choose.html) 
....if you’re going to be building a messaging system that has to be multi-tenant or geo-replicated from the start, or that has large data storage needs, plus the need to easily query and process all that data no matter how long ago in the past, then I suggest kicking the tires of Apache Pulsar. It definitely fits some use cases that Apache Kafka can struggle with, while also working well in terms of the core features you need from a distributed log platform. And if you don’t mind being on the cutting edge in terms of documentation and Stack Overflow questions answered, so much the better!