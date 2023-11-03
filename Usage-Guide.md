# Usage Guide

Welcome to the `trackmania_rl` project usage guide. Here, we'll walk you through the essential steps to generate "virtual checkpoints" for your map and initiate training on it.

## Generating "Virtual Checkpoints" for Your Map

"Virtual checkpoints" are crucial for the reinforcement learning process in this project. These checkpoints guide the training process by setting intermediate goals on the map.

**Steps to Generate Checkpoints:**

1. **Navigate to the Script Directory**: Ensure you're in the project's root directory where the scripts reside.

2. **Generate Checkpoints**:
   
   Run the script designed to observe your manual run and extract "virtual checkpoints" you can do this by running the following command:
`python ./scripts/observe_manual_run_to_extract_checkpoints.py`


3. **Play Through the Map**: 

Now, play the map in Trackmania Nations Forever, ensuring you remain close to the road's centerline. As you do so, the script will record the coordinates of the virtual checkpoints, approximately 10 meters apart from each other.

4. **Check the Output**:

Upon completing the run, you'll find a file named `map.npy` saved in the `./maps/` directory. This file contains the coordinates of the virtual checkpoints you've just generated.

## Starting the Training Process

Training the AI on the Trackmania map requires the checkpoints generated above. Let's start the training:

1. **Update the Training Script**:

Before starting training, you need to tell the training script where to find the generated checkpoints. Open `./scripts/train.py` in your preferred text editor or IDE. 

Locate the line where `zone_centers` is defined. It should look something like this:
`python zone_centers = np.load(...)`
Replace the placeholder inside np.load(...) with the path to your map.npy file, for example:
`zone_centers = np.load('./maps/map.npy')`

2. **Set Up Trackmania Interface**:

Launch Trackmania Interface and load the map you wish to train your model on. For compatibility with our scripts, set the game resolution to 640x480.

3. **Run the Training Script**:

With everything set up, initiate the training process by running:
`python ./scripts/train.py`

4. **Monitoring Training**:

As your AI trains, you can monitor its performance using the TensorBoard interface. This gives you insights into various metrics and helps you understand the learning progress.

5. **Patience is Key**:

Training AI models, especially in complex environments like Trackmania, can be time-consuming. Depending on your hardware and the specifics of the map, training may take hours or even longer. Ensure you're patient and allow the model to converge for best results.

##

By following these steps, you'll successfully set up, train, and monitor an AI agent for Trackmania using the trackmania_rl project. If you have further questions or run into issues, don't hesitate to [raise an issue](https://github.com/pb4git/trackmania_rl_public/issues) on our GitHub repository.

