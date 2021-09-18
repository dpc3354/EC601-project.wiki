# Self-supervision for graph data construes

## 1. What is self-supervised learning 
> Self-supervised learning is a method for training machine with unlabeled data. It is a subset of unsupervised learning where outputs or goals are derived by machines that label, categorize, and analyze information on their own then draw conclusions based on connections and correlations. 

> Self-supervised learning can also be an autonomous form of supervised learning because it does not require human input in the form of data labeling. In contrast to unsupervised learning, self-supervised learning does not focus on clustering and grouping that is commonly associated with unsupervised learning. 

## 2. the advantage of self-supervised learning
> The concept of self-supervised learning aims to address challenges in supervised learning when it comes to collecting, handling, cleaning, labeling, and analyzing data. Developers who want to create an image classification algorithm, therefore, create supervised learning-capable systems to collect comprehensive data to get a representative sample. Supervised learning requires a lot of labeled data. Getting labeled data with high quality is timing consuming, especially for many complex tasks like object detection. On the other hand, the unlabeled data is readily available in abundance. The motivation behind Self-supervised learning is to learn useful representations of the data from unlabeled pool of data using self-supervision first and then fine-tune the representations with few labels for the supervised downstream task. The downstream task could be as simple as image classification or complex task such as semantic segmentation, object detection, etc.
In short, self-supervised learning allows AI systems to break down complex tasks into simple ones to arrive at a desired output despite the lack of labeled datasets.

## 3. Why self-supervised learning is important
> self-supervised learning (SSL) is one of the most promising ways to build such background knowledge and approximate a form of common sense in AI systems. Self-supervised learning enables AI systems to learn from orders of magnitude more data, which is important to recognize and understand patterns of more subtle, less common representations of the world. Self-supervised learning has long had great success in advancing the field of natural language processing (NLP), including the Collobert-Weston 2008 model, Word2Vec, GloVE, fastText, and, more recently, BERT, RoBERTa, XLM-R, and others. Systems pretrained this way yield considerably higher performance than when solely trained in a supervised manner.

## 4. What are applications of self-supervision 
> ### Self-supervised visual representation learning
>> Self-supervised learning techniques define pretext tasks that can be formulated using unlabeled dataset but do require high-level semantic understanding in order to be solved. Therefore, models trained for these pretext tasks learn representations that can be used for solving other downstream tasks such as picture recognition.

>> In computer vision community, multiple self-supervised models have been introduced. 
>> *  Learning representation methods are able to linearly separated between 1000 ImageNet categories.
>> *  Diverse self-supervised methods are used for predicting spatial context, colorization, equivariance to transformations alongside unsupervised techniques such as clustering, generative modeling, and exemplar learning. 

>> Recent research about self-supervised learning of image representations from videos:
>> *  Methods were used to analyze the temporal context of frame in video data.
>> *  Temporal coherence was exploited in a co-training setting by early work on learning convolutional neural networks(CNNs) for visual object detection and face detection.
>> *  Self-supervised models are performing well on tasks such as surface normal estimation, detection, and navigation.

> ### Instance Discrimination Methods
>> Instance Discrimination applies the concept of contrastive learning to whole image instance. Instance Discrimination method constraints that two augmented versions of the same image(positive pair) should have similar representations and two augmented versions of the different image(negative pair) should have different representations.
>> Two papers MoCo and SimCLR worked on the idea of instance discrimination around the same time. Their main objective is, under a certain kind of image augmentations, the learnt representations should be invariant. These certain image augmentations include horizontal flip, a random crop of a certain size, color channel distortion, gaussian blur, etc. Intuitively, these augmentations although change the input image, but does not change the class of the input image and hence their representations should also not change.

## 5. Google-research simSLR framework (https://ai.googleblog.com/2020/04/advancing-self-supervised-and-semi.html)
> SimCLR first learns generic representations of images on an unlabeled dataset, and then it can be fine-tuned with a small amount of labeled images to achieve good performance for a given classification task. The generic representations are learned by simultaneously maximizing agreement between differently transformed views of the same image and minimizing agreement between transformed views of different images, following a method called contrastive learning. Updating the parameters of a neural network using this contrastive objective causes representations of corresponding views to “attract” each other, while representations of non-corresponding views “repel” each other.

> To begin, SimCLR randomly draws examples from the original dataset, transforming each example twice using a combination of simple augmentations (random cropping, random color distortion, and Gaussian blur), creating two sets of corresponding views. The rationale behind these simple transformations of individual images is (1) we want to encourage "consistent" representation of the same image under transformations, (2) since the pretraining data lacks labels, we can’t know a priori which image contains which object class, and 3) we found that these simple transformations are suffice for the neural net to learn good representations, though more sophisticated transformation policy can also be incorporated.

> SimCLR then computes the image representation using a convolutional neural network variant based on the ResNet architecture. Afterwards, SimCLR computes a non-linear projection of the image representation using a fully-connected network (i.e., MLP), which amplifies the invariant features and maximizes the ability of the network to identify different transformations of the same image. We use stochastic gradient descent to update both CNN and MLP in order to minimize the loss function of the contrastive objective. After pre-training on the unlabeled images, we can either directly use the output of the CNN as the representation of an image, or we can fine-tune it with labeled images to achieve good performance for downstream tasks.

