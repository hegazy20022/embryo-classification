ABOUT THE DATASET:
the dataset comes from the embryo prediction challenge (2023) on kaggle, which aims to classify day-3 and day-5 embryo images for quality prediction. linking images with the csv files showed 560 day-3 samples and 280 day-5 samples, with strong imbalance: class 0 contained d3:538 and d5:178, while class 1 contained only d3:22 and d5:102.
WHY THE TASK IS DIFFICULT:
the task is challenging because day-3 embryos have weak texture, low contrast, and significant noise, making feature extraction difficult. the dataset also suffers from two types of imbalance: class imbalance and cross-day imbalance, where day 3 dominates class 0 and day 5 dominates class 1. this causes models to confuse developmental-day features with quality features. additional variation in lighting and background increases uncertainty, especially in borderline day-3 cases.
PREPROCESSING:
preprocessing included center-cropping, applying a soft mask to darken the background, reducing noise, enhancing contrast using lab+clahe, resizing to 256×256, and removing corrupted images. day-3 images required stronger enhancement due to their lower clarity.
DATA SPLITTING:
a controlled validation split was created instead of train_test_split to avoid unrealistic distributions caused by imbalance. validation samples were selected randomly but with enforced proportions: 10 from class-1 day 3, 28 from class-1 day 5, and 100 from class 0, totaling 138 images. after removing these, 665 samples remained for training.
OFFLINE AUGMENTATION:
augmentation was applied only to the training set and only to class 1 due to its small size. for each original class-1 sample, five new images were generated using horizontal flips and slight brightness/contrast changes, with stronger adjustments for day-3 images. class 0 (day 3) was downsampled by removing 50 samples. the final balanced distribution became: class 0 = 504 and class 1 = 472.
MODEL SETUP:
the setup included light online augmentation (10° rotation), full fine-tuning with all layers unfrozen, focal loss for class imbalance, and evaluation using confusion matrix, auc, and grad-cam.
MODEL RESULTS:
resnet18 achieved f1 = 94, auc = 95, and 97% accuracy. densenet121 achieved f1 = 94, auc = 97, and 97% accuracy, showing the most stable performance and the cleanest attention maps. efficientnet-b0 produced similar accuracy but lower auc, while alexnet was the weakest.
TEST-SET EVALUATION:
all models struggled with day-3 images and tended to predict class 0 with low confidence. resnet18 had the highest number of uncertain cases, while densenet121 showed the best stability and lowest uncertainty. alexnet and efficientnet-b0 showed overconfidence. overall, densenet121 was the most reliable model on unseen data.
