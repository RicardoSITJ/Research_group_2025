You're right in noting that in machine learning (ML) and deep learning, the use of a validation set and a test set has slightly different roles, and it's helpful to understand why certain sets are needed for each approach. Let’s break it down:

### 1. **In Machine Learning (ML):**
   - **Training Set**: This is used to train the model, and the model learns patterns from this data.
   - **Validation Set**: The validation set is primarily used to tune hyperparameters, select models, and prevent overfitting during training. Cross-validation is often used to evaluate the model's performance on multiple different training/validation splits and can give a better estimate of how the model will generalize. 
   - **Test Set**: The test set is used to evaluate the model after the training process is complete. It is data that the model has never seen before and should not influence the training or validation process. 

#### Why **validation** is necessary in ML:
   - In ML, especially in traditional algorithms like XGBoost, SVMs, and decision trees, the validation set allows us to monitor performance during training, making it easier to tune hyperparameters and prevent overfitting (when a model becomes too complex and performs well on the training data but poorly on new, unseen data). 
   - **Cross-validation** is a technique to further ensure that the model generalizes well. It splits the training set into multiple folds, trains on several combinations of them, and evaluates on the left-out fold to ensure a stable performance estimate.

   In ML, the **test set** is still important, but it is generally used for final evaluation. We do not tune the model based on the test set.

### 2. **In Deep Learning (DL):**
   - **Training Set**: Like in ML, it is used to train the model.
   - **Validation Set**: In deep learning, the validation set plays a critical role similar to ML, but it also serves a more vital purpose because deep learning models are typically more complex and prone to overfitting. Since DL models have many parameters and require longer training times, the validation set helps in choosing the best model by evaluating its performance after each epoch.
   - **Test Set**: The test set is used in deep learning just like in ML, to evaluate the final model.

#### Why **validation** is more crucial in DL:
   - In deep learning, the models often contain millions of parameters, making them more prone to overfitting. The **validation set** is used to monitor performance during training (e.g., to prevent overfitting). If the model’s performance stops improving or starts to degrade on the validation set while improving on the training set, it indicates overfitting.
   - **Early stopping** (based on validation performance) is often used to prevent the model from continuing to learn irrelevant patterns in the training data after it has learned everything useful. This is why **validation** is especially important in DL: it guides the training process and helps decide when to stop training.

### 3. **Difference in the Roles of the Sets:**
   - **In ML**, you might train and validate using a training/validation split or via cross-validation, but you don’t always need a separate validation set if you're using **k-fold cross-validation**. Cross-validation uses different splits of the training data to both train and validate the model multiple times, ensuring a robust estimate of model performance.
   - **In DL**, because of the complexity and risk of overfitting, **validation** is usually required to adjust hyperparameters, monitor performance, and implement early stopping. This validation set is essential to evaluate the model during training and avoid overfitting.

### Summary:
- **In ML**: Cross-validation can substitute for a validation set, but you still need a test set to evaluate final performance.
- **In DL**: Validation sets are crucial during training to monitor model performance and prevent overfitting, especially given the complexity of neural networks. Early stopping based on validation performance is a common practice.
  
In short, both **validation** and **test sets** are necessary in both domains, but the necessity for a validation set is even more prominent in **deep learning** due to the risk of overfitting. **Cross-validation** in traditional ML can sometimes reduce the need for a separate validation set, but for most tasks, having a distinct validation set is good practice.