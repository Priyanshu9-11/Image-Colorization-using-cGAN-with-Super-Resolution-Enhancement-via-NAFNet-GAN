1.	Dataset Preparation

-	Directory: Ensure images are placed inside the folder.

-	Processing:

-	Convert each image to both:

-	Grayscale (input)

-	RGB (target)

-	Resize all to 120x120

-	Normalize pixel values to [0,1] img_size = 120
dataset_split = 1053



2.	Create Train/Test Dataset

-	Create two lists x (grayscale) and y (RGB)

-	Use train_test_split to separate training and testing (90% train, 10% test)



3.	Build Models

-	Generator: U-Net architecture

-	Discriminator: CNN with grayscale condition concatenated to RGB
 
generator = get_generator_model_unet() discriminator = get_discriminator_model_cgan()


4.	Define Loss Functions & Optimizers

-	Discriminator Loss: Binary Cross-Entropy with label smoothing

-	Generator Loss: Mean Squared Error (MSE)

-	Optimizers: Adam with learning rate 0.0005



5.	Training Loop

-	Run for 100 epochs

-	For each batch:

-	Generate RGB image from grayscale

-	Calculate generator and discriminator losses

-	Apply gradients using tf.GradientTape for e in range(num_epochs):
for (x, y) in dataset: train_step_cgan(x, y)


6.	Visualize Training Loss

-	Plot the losses of generator and discriminator after training plot_loss(losses)


7.	Evaluate on Test Set

-	Use the trained generator to colorize test grayscale images

-	Compare against ground truth using:

-	MSE (Mean Squared Error)

-	PSNR (Peak Signal-to-Noise Ratio)
 
-	SSIM (Structural Similarity)



8.	Save the Trained Models

-	Save both generator and discriminator models in .keras and weights in .h5 generator.save("generator_model_cgan.keras")


9.	Inference with UI (CLI-based)

-	Allow user to choose:

-	Pretrained model version

-	Category (airplane, cat, etc.)

-	Loss version (v1 or v2)

-	Load model and colorize a sample grayscale image
